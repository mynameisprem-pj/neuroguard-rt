id: qnx8-deterministic-ipc-safety-cage
summary: Build and benchmark a deterministic QNX 8.0 safety cage: reproduce IPC priority collapse, add a 1 kHz watchdog with sub-microsecond clamping, and sandbox untrusted AI code with procmgr_ability.
categories: IPC, Real-Time & Safety
tags: intermediate
platforms: QEMU, Raspberry Pi 5
published: 2026-11-25
status: published
authors: Prem Jha
feedback link: https://github.com/mynameisprem-pj/neuroguard-rt/issues

# Build a Deterministic QNX 8.0 Safety Cage

## Introduction
Duration: 0:02:00

Imagine an AI-assisted surgical robot operating near delicate anatomy. An untrusted
machine-learning thread proposes actuator positions every millisecond, while a
high-priority Safety Supervisor must stop any unsafe command before it reaches hardware.

On paper, a Priority 250 `SCHED_FIFO` supervisor should always outrank a Priority 20 AI
client. On a naive QNX SDP 8.0 implementation, it may not: QNX message-passing priority
inheritance can temporarily change the receiving server thread’s priority to match the
sender. A lower-priority CPU hog can then delay the safety loop long enough to matter.

![Whiteboard architecture comparison showing default QNX channel priority drop versus a fixed-priority 1 kHz kernel pulse safety cage](codelab-assets/priority-trap-sketch.png)

This codelab builds a compact, reproducible **mixed-criticality safety cage** in C. You
will first reproduce two real-time failure modes, then harden the system using QNX
microkernel primitives.

> **Safety notice:** This project is an educational real-time systems laboratory. It does
> not control physical surgical hardware and must not be used as a medical-device control
> system without formal hazard analysis, certification, validation, and qualified clinical
> oversight.

### What you’ll build

In about 30 minutes, you will build, exploit, harden, and benchmark a QNX 8.0 Safety Cage:

- **Stage 1 — Reproduce the failure:** Run a vulnerable supervisor, an AI client, and a
  Priority 35 CPU hog. Observe the supervisor’s priority collapse and message starvation.
- **Stage 2 — Lock the safety path:** Create a fixed-priority IPC channel and multiplex
  client requests with a 1 kHz `CLOCK_MONOTONIC` timer pulse.
- **Stage 3 — Contain the AI process:** Remove and lock dangerous abilities from the
  untrusted client, then bound its IPC wait with `TimerTimeout()`.
- **Stage 4 — Measure it:** Use `pidin` and `ClockCycles()` to verify priority retention,
  spatial clamping, and watchdog reaction time.

### What you’ll learn

- How QNX synchronous IPC can change a receiving server thread’s priority, and how
  `_NTO_CHF_FIXED_PRIORITY` prevents that priority inheritance.
- How to receive both 16-byte kernel pulses and application messages safely on one channel.
- How to detect a silent or deadlocked client with an independent 1 kHz timer pulse.
- How to handle client unblock requests cleanly with `_NTO_CHF_UNBLOCK` and
  `_PULSE_CODE_UNBLOCK`.
- How to use `procmgr_ability()` to deny and lock `PROCMGR_AID_PRIORITY`, `SPAWN`, and
  `IO` abilities within the untrusted process.
- How to measure deterministic behavior with `ClockCycles()` and inspect thread state with
  `pidin`.

### What “sub-microsecond” means

This lab distinguishes two different timing properties:

| Property | Guaranteed by this lab | Meaning |
|---|---:|---|
| Safety-clamp reaction time | Under 1 microsecond on the reference target | Time from the supervisor observing an unsafe proposal to returning a clamped command |
| Silent-client detection time | About 2.5 milliseconds | Time for the 1 kHz watchdog to declare a client unresponsive after its last valid update |
| Priority-retention verification | Continuous while receiving IPC | `pidin` shows the supervisor remains at `250f` |

The headline result is therefore: **a 1 kHz independent watchdog detects starvation within
milliseconds and performs the safety clamp with sub-microsecond measured reaction time.**
This distinction matters: a credible real-time safety design separates detection latency,
actuation latency, and end-to-end fault-response time.

### Starter kit and reference code

Write every file from scratch as you follow along, or download the complete starter and
solution archive:

<button>[Download Starter & Solution Kit (.zip)](https://mynameisprem-pj.github.io/neuroguard-rt/qnx-safety-lab-kit.zip)</button>

---

## Prepare your QNX 8.0 environment
Duration: 0:03:00

You need a Linux or Windows WSL2 host with **QNX SDP 8.0** installed and a running QNX 8.0
target: an `x86_64` QEMU virtual machine or a Raspberry Pi 5.

<button>[Get a Free QNX Everywhere License](https://www.qnx.com/products/everywhere/)</button>
<button>[Download QNX Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=qnx.qnx-vscode)</button>

### Activate the cross-compiler

```bash
source $HOME/qnx800/qnxsdp-env.sh
export TARGET_IP=192.168.1.50   # Replace with your QNX target IP
```

**Using Raspberry Pi 5 (aarch64)?**  
Every `qcc` command below uses `-Vgcc_ntox86_64` for QEMU. On Raspberry Pi 5, replace it
with `-Vgcc_ntoaarch64le`.

### Check your work

```bash
qcc -V
```

Expected output resembles:

```console
cc: targets available in /home/user/qnx800/host/linux/x86_64/etc/qcc:
    12.2.0,gcc_ntoaarch64le        (aarch64)
    12.2.0,gcc_ntox86_64           (default)
```

### Run the supervisor at Priority 250

Priority 250 is privileged by default in QNX. Your supervisor must therefore be launched
with the `PROCMGR_AID_PRIORITY` ability, for example through a privileged startup mechanism
or an appropriately configured `on` command.

```sh
on -p 250f /tmp/fixed_supervisor &
```

QNX documents that priorities above the normal unprivileged range require
`PROCMGR_AID_PRIORITY`, and that priorities 254 and 255 are reserved for timer and IPI
interrupt service threads. [5][12][14]

---

## Design the multiplexed IPC contract
Duration: 0:03:00

```bash
mkdir -p ~/qnx-safety-lab && cd ~/qnx-safety-lab
```

The Safety Supervisor receives both:

- Asynchronous 16-byte kernel pulses from its own 1 kHz watchdog timer
- Synchronous 32-byte coordinate proposals from the AI client

![Memory layout of lab_msg_t showing struct _pulse at byte offset 0](codelab-assets/pulse-memory-layout.png)

Create `lab_ipc.h`:

```c
/* FILE: lab_ipc.h */
#ifndef LAB_IPC_H
#define LAB_IPC_H

#include <stdint.h>
#include <sys/neutrino.h>
#include <sys/dispatch.h>

#define LAB_ATTACH_NAME       "qnx_lab_watchdog"
#define PULSE_CODE_HEARTBEAT  (_PULSE_CODE_MINAVAIL + 1)
#define MSG_AI_COMMAND        0x5158  /* 'QX' */
#define SAFE_LIMIT_MM         18.00

/* A client proposal and a kernel pulse share one receive buffer. */
typedef struct {
    struct _pulse hdr;           /* Byte 0: MUST be the first member. */
    uint16_t      type;
    uint32_t      seq;
    double        target_mm;
} lab_msg_t;

typedef struct {
    uint32_t      clamped;
    double        applied_mm;
    uint64_t      reaction_ns;
} lab_reply_t;

#endif
```

### Why `struct _pulse` comes first

When `MsgReceive()` returns `rcvid == 0`, QNX delivers a pulse into the start of the receive
buffer. If `struct _pulse hdr` is not the first member, the kernel overwrites application
fields located before it.

**Critical memory pitfall:** Never place `uint16_t type` before `struct _pulse hdr` in a
buffer used to receive pulses.

---

## Break it: Trigger priority collapse and starvation
Duration: 0:05:00

Before fixing anything, reproduce the real-time failure mode.

Create `buggy_supervisor.c`:

```c
/* FILE: buggy_supervisor.c */
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
#include <sched.h>
#include <sys/neutrino.h>
#include "lab_ipc.h"

int main(void) {
    unsigned mask = 0x01U;
    ThreadCtl(_NTO_TCTL_RUNMASK, &mask);

    struct sched_param sp = { .sched_priority = 250 };
    pthread_setschedparam(pthread_self(), SCHED_FIFO, &sp);

    /* BUG: The default channel permits IPC priority inheritance. */
    name_attach_t *attach = name_attach(NULL, LAB_ATTACH_NAME, 0);
    if (!attach) {
        perror("name_attach");
        return 1;
    }

    int policy;
    pthread_getschedparam(pthread_self(), &policy, &sp);
    printf("[Buggy Supervisor] Booted at Priority %d on Core 0.\n",
           sp.sched_priority);

    lab_msg_t msg;
    while (1) {
        int rcvid = MsgReceive(attach->chid, &msg, sizeof(msg), NULL);

        if (rcvid > 0) {
            pthread_getschedparam(pthread_self(), &policy, &sp);
            printf("[Buggy Supervisor] seq=%u -> ACTIVE PRIORITY DROPPED TO: %d!\n",
                   msg.seq, sp.sched_priority);

            lab_reply_t rep = {
                .clamped = 0,
                .applied_mm = msg.target_mm,
                .reaction_ns = 0
            };
            MsgReply(rcvid, 0, &rep, sizeof(rep));
        }
    }
}
```

Create `client_ai.c`:

```c
/* FILE: client_ai.c */
#include <stdio.h>
#include <unistd.h>
#include <time.h>
#include <pthread.h>
#include <sched.h>
#include <sys/neutrino.h>
#include "lab_ipc.h"

static void *cpu_hog_prio35(void *arg) {
    (void)arg;

    unsigned mask = 0x01U;
    ThreadCtl(_NTO_TCTL_RUNMASK, &mask);

    struct sched_param sp = { .sched_priority = 35 };
    pthread_setschedparam(pthread_self(), SCHED_FIFO, &sp);

    printf("[CPU Hog] Spinning at Priority 35 for 800 ms on Core 0...\n");

    struct timespec t0, now;
    clock_gettime(CLOCK_MONOTONIC, &t0);

    do {
        clock_gettime(CLOCK_MONOTONIC, &now);
    } while ((now.tv_sec - t0.tv_sec) * 1000 +
             (now.tv_nsec - t0.tv_nsec) / 1000000 < 800);

    printf("[CPU Hog] Finished 800 ms burst.\n");
    return NULL;
}

int main(void) {
    unsigned mask = 0x01U;
    ThreadCtl(_NTO_TCTL_RUNMASK, &mask);

    struct sched_param sp = { .sched_priority = 20 };
    pthread_setschedparam(pthread_self(), SCHED_RR, &sp);

    int coid = name_open(LAB_ATTACH_NAME, 0);
    if (coid < 0) {
        perror("name_open");
        return 1;
    }

    for (uint32_t i = 1; i <= 3; i++) {
        if (i == 2) {
            pthread_t hog;
            pthread_create(&hog, NULL, cpu_hog_prio35, NULL);
            pthread_detach(hog);
        }

        struct timespec s, e;
        clock_gettime(CLOCK_MONOTONIC, &s);

        lab_msg_t msg = {
            .type = MSG_AI_COMMAND,
            .seq = i,
            .target_mm = 12.5
        };

        lab_reply_t rep;
        MsgSend(coid, &msg, sizeof(msg), &rep, sizeof(rep));

        clock_gettime(CLOCK_MONOTONIC, &e);
        long rtt_us = (e.tv_sec - s.tv_sec) * 1000000L +
                      (e.tv_nsec - s.tv_nsec) / 1000L;

        printf("[AI Client] seq=%u round-trip took %ld us\n", i, rtt_us);
    }

    name_close(coid);
    return 0;
}
```

Compile and deploy:

```bash
qcc -Vgcc_ntox86_64 -Wall -O2 buggy_supervisor.c -o buggy_supervisor
qcc -Vgcc_ntox86_64 -Wall -O2 client_ai.c -o client_ai
scp buggy_supervisor client_ai root@$TARGET_IP:/tmp/
```

### Check your work

```sh
/tmp/buggy_supervisor &
/tmp/client_ai
slay -f buggy_supervisor
```

Typical output:

```console
[Buggy Supervisor] Booted at Priority 250 on Core 0.
[Buggy Supervisor] seq=1 -> ACTIVE PRIORITY DROPPED TO: 20!
[AI Client] seq=1 round-trip took 42 us
[CPU Hog] Spinning at Priority 35 for 800 ms on Core 0...
[CPU Hog] Finished 800 ms burst.
[Buggy Supervisor] seq=2 -> ACTIVE PRIORITY DROPPED TO: 20!
[AI Client] seq=2 round-trip took 800412 us
```

**Observed failure:** After receiving the first Priority 20 client message, the supervisor’s
active priority becomes 20. The Priority 35 CPU hog then delays the next safety response by
roughly 0.8 seconds on the pinned core.

---

## Fix Trap #1: Lock ceiling priority 250f
Duration: 0:04:00

Create `priority_locked_supervisor.c`:

```c
/* FILE: priority_locked_supervisor.c */
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>
#include <pthread.h>
#include <sched.h>
#include <sys/neutrino.h>
#include "lab_ipc.h"

int main(void) {
    unsigned mask = 0x01U;
    ThreadCtl(_NTO_TCTL_RUNMASK, &mask);

    struct sched_param sp = { .sched_priority = 250 };
    pthread_setschedparam(pthread_self(), SCHED_FIFO, &sp);

    /* FIX #1: Disable IPC priority inheritance on this channel. */
    int chid = ChannelCreate(
        _NTO_CHF_FIXED_PRIORITY |
        _NTO_CHF_DISCONNECT |
        _NTO_CHF_UNBLOCK
    );

    if (chid == -1) {
        perror("ChannelCreate");
        return 1;
    }

    dispatch_t *dpp = dispatch_create_channel(chid, 0);
    name_attach_t *attach = name_attach(dpp, LAB_ATTACH_NAME, 0);

    if (!attach) {
        perror("name_attach");
        return 1;
    }

    printf("[Locked Supervisor] Channel fixed at Priority 250f.\n");

    lab_msg_t msg;
    while (1) {
        int rcvid = MsgReceive(attach->chid, &msg, sizeof(msg), NULL);

        if (rcvid == 0) {
            if (msg.hdr.code == _PULSE_CODE_UNBLOCK) {
                MsgError(msg.hdr.value.sival_int, ETIMEDOUT);
            }

            if (msg.hdr.code == _PULSE_CODE_DISCONNECT) {
                ConnectDetach(msg.hdr.scoid);
            }

            continue;
        }

        if (rcvid > 0) {
            int policy;
            pthread_getschedparam(pthread_self(), &policy, &sp);
            printf("[Locked Supervisor] seq=%u -> PRIORITY HELD AT: %d!\n",
                   msg.seq, sp.sched_priority);

            lab_reply_t rep = {
                .clamped = 0,
                .applied_mm = msg.target_mm,
                .reaction_ns = 0
            };
            MsgReply(rcvid, 0, &rep, sizeof(rep));
        }
    }
}
```

### Check your work

```bash
qcc -Vgcc_ntox86_64 -Wall -O2 priority_locked_supervisor.c -o priority_locked_supervisor
scp priority_locked_supervisor root@$TARGET_IP:/tmp/
```

```sh
/tmp/priority_locked_supervisor &
pidin | grep priority_locked_supervisor
slay -f priority_locked_supervisor
```

Expected:

```console
[Locked Supervisor] Channel fixed at Priority 250f.
 413708   1 tmp/priority_locked_supervisor 250f RECEIVE     1
```

QNX documents `_NTO_CHF_FIXED_PRIORITY` as suppressing priority inheritance: a receiving
thread does not change priority based on the sender’s priority. [3][8]

---

## Fix Trap #2: Arm a 1 kHz pulse watchdog
Duration: 0:04:00

A fixed-priority channel protects the supervisor from priority inversion, but it cannot detect
a client that never sends a message. Add an independent 1 kHz `CLOCK_MONOTONIC` timer pulse.

Create the final `fixed_supervisor.c`:

```c
/* FILE: fixed_supervisor.c */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <math.h>
#include <time.h>
#include <pthread.h>
#include <sched.h>
#include <sys/neutrino.h>
#include <sys/syspage.h>
#include <sys/siginfo.h>
#include "lab_ipc.h"

#define WATCHDOG_TRIP_US 2500ULL

int main(void) {
    /* 1. Pin to Core 0 and request Priority 250f. */
    unsigned runmask = 0x01U;
    ThreadCtl(_NTO_TCTL_RUNMASK, &runmask);

    struct sched_param sp = { .sched_priority = 250 };
    pthread_setschedparam(pthread_self(), SCHED_FIFO, &sp);

    /* 2. Create a fixed-priority channel with disconnect/unblock support. */
    int chid = ChannelCreate(
        _NTO_CHF_FIXED_PRIORITY |
        _NTO_CHF_DISCONNECT |
        _NTO_CHF_UNBLOCK
    );

    if (chid == -1) {
        perror("ChannelCreate");
        return 1;
    }

    dispatch_t *dpp = dispatch_create_channel(chid, 0);
    name_attach_t *attach = name_attach(dpp, LAB_ATTACH_NAME, 0);

    if (!attach) {
        perror("name_attach");
        return 1;
    }

    /* 3. Arm a 1 kHz CLOCK_MONOTONIC pulse watchdog. */
    int self_coid = ConnectAttach(0, 0, attach->chid, _NTO_SIDE_CHANNEL, 0);

    struct sigevent ev;
    SIGEV_PULSE_INIT(&ev, self_coid, 250, PULSE_CODE_HEARTBEAT, 0);

    timer_t tid;
    timer_create(CLOCK_MONOTONIC, &ev, &tid);

    struct itimerspec its = {
        .it_value    = { .tv_sec = 0, .tv_nsec = 1000000L },
        .it_interval = { .tv_sec = 0, .tv_nsec = 1000000L }
    };
    timer_settime(tid, 0, &its, NULL);

    uint64_t cps = SYSPAGE_ENTRY(qtime)->cycles_per_sec;
    uint64_t last_client_seen = ClockCycles();
    int client_seen = 0;
    int safety_latched = 0;

    printf("[Fixed Supervisor] Locked at Priority 250f on Core 0 | 1 kHz Watchdog Armed\n");

    lab_msg_t msg;
    while (1) {
        int rcvid = MsgReceive(attach->chid, &msg, sizeof(msg), NULL);
        uint64_t t_in = ClockCycles();

        if (rcvid == -1) {
            continue;
        }

        /* Path A: Kernel pulses. */
        if (rcvid == 0) {
            if (msg.hdr.code == _PULSE_CODE_UNBLOCK) {
                MsgError(msg.hdr.value.sival_int, ETIMEDOUT);
            } else if (msg.hdr.code == _PULSE_CODE_DISCONNECT) {
                ConnectDetach(msg.hdr.scoid);
            } else if (msg.hdr.code == PULSE_CODE_HEARTBEAT &&
                       client_seen && !safety_latched) {

                uint64_t silence_us =
                    ((t_in - last_client_seen) * 1000000ULL) / cps;

                if (silence_us > WATCHDOG_TRIP_US) {
                    safety_latched = 1;

                    uint64_t react_ns =
                        ((ClockCycles() - t_in) * 1000000000ULL) / cps;

                    printf("[WATCHDOG TRIP] Client silent for %llu us "
                           "(limit %llu us). Safety clamp latched in %llu ns.\n",
                           (unsigned long long)silence_us,
                           WATCHDOG_TRIP_US,
                           (unsigned long long)react_ns);
                }
            }

            continue;
        }

        /* Path B: Client coordinate proposal. */
        if (msg.type == MSG_AI_COMMAND) {
            client_seen = 1;
            last_client_seen = t_in;

            int policy;
            pthread_getschedparam(pthread_self(), &policy, &sp);

            double out_mm = msg.target_mm;

            if (fabs(out_mm) > SAFE_LIMIT_MM || safety_latched) {
                safety_latched = 1;
                out_mm = (out_mm >= 0.0) ? SAFE_LIMIT_MM : -SAFE_LIMIT_MM;
            }

            uint64_t react_ns =
                ((ClockCycles() - t_in) * 1000000000ULL) / cps;

            printf("[IPC OK] seq=%u | Prio=%d (LOCKED) | "
                   "in=%.1f -> out=%.1f mm | clamp reaction=%llu ns\n",
                   msg.seq, sp.sched_priority, msg.target_mm, out_mm,
                   (unsigned long long)react_ns);

            lab_reply_t rep = {
                .clamped = safety_latched,
                .applied_mm = out_mm,
                .reaction_ns = react_ns
            };

            MsgReply(rcvid, 0, &rep, sizeof(rep));
        }
    }
}
```

### Why the watchdog is independent

The timer pulse is generated by the QNX kernel on a `CLOCK_MONOTONIC` timeline, not by the
AI client. Even if the client deadlocks, spins forever, or stops sending messages, the
supervisor continues receiving heartbeat pulses.

`SIGEV_PULSE_INIT()` initializes a pulse event, and QNX identifies `TimerTimeout()` as a
consumer of `sigevent` objects; the pulse priority is controlled by the event’s
`sigev_priority` field. [11]

### Why `_PULSE_CODE_UNBLOCK` matters

When a client uses `TimerTimeout(_NTO_TIMEOUT_REPLY)`, QNX does not immediately remove it from
the server’s receive queue. The kernel sends `_PULSE_CODE_UNBLOCK`, allowing the server to
release the client cleanly with `MsgError(..., ETIMEDOUT)`.

QNX documents that `_NTO_TIMEOUT_SEND | _NTO_TIMEOUT_REPLY` applies to `MsgSend()` blocking
states, and that `SIGEV_UNBLOCK` is the corresponding timeout event type. [16]

---

## Jail the untrusted AI process
Duration: 0:03:00

A supervisor cannot safely rely on an AI process to behave correctly. The client must be
prevented from escalating its own priority, spawning additional processes, or directly
accessing raw I/O.

![Whiteboard sketch of QNX 8.0 least-privilege sandbox showing procmgr_ability blocking priority escalation, spawn, and raw I/O while allowing bounded MsgSend](codelab-assets/ability-jail-sketch.png)

Create `sandboxed_ai_test.c`:

```c
/* FILE: sandboxed_ai_test.c */
#include <stdio.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <pthread.h>
#include <sched.h>
#include <sys/procmgr.h>
#include <sys/neutrino.h>
#include "lab_ipc.h"

int main(void) {
    struct sched_param sp = { .sched_priority = 20 };
    pthread_setschedparam(pthread_self(), SCHED_RR, &sp);

    /*
     * Deny and lock this process's own ability to:
     *   - raise its priority above the unprivileged range
     *   - spawn child processes
     *   - perform raw I/O
     */
    procmgr_ability(0,
        PROCMGR_ADN_ROOT | PROCMGR_ADN_NONROOT |
        PROCMGR_AOP_DENY | PROCMGR_AOP_LOCK |
        PROCMGR_AID_PRIORITY,

        PROCMGR_ADN_ROOT | PROCMGR_ADN_NONROOT |
        PROCMGR_AOP_DENY | PROCMGR_AOP_LOCK |
        PROCMGR_AID_SPAWN,

        PROCMGR_ADN_ROOT | PROCMGR_ADN_NONROOT |
        PROCMGR_AOP_DENY | PROCMGR_AOP_LOCK |
        PROCMGR_AID_IO,

        PROCMGR_AID_EOL);

    /* Prove that this process can no longer escalate its own priority. */
    sp.sched_priority = 250;
    int err = pthread_setschedparam(pthread_self(), SCHED_FIFO, &sp);

    printf("[AI Sandbox] Self-escalation to Priority 250 blocked: %s (errno=%d)\n",
           strerror(err), err);

    int coid = name_open(LAB_ATTACH_NAME, 0);
    if (coid < 0) {
        perror("name_open");
        return 1;
    }

    double proposals = { 11.5, 14.2, 25.4 }; /* 25.4 mm breaches the limit */[1]

    for (int i = 0; i < 3; i++) {
        uint64_t timeout_ns = 5000000ULL; /* 5 ms IPC bound */

        struct sigevent tev;
        SIGEV_UNBLOCK_INIT(&tev);

        TimerTimeout(CLOCK_MONOTONIC,
                     _NTO_TIMEOUT_SEND | _NTO_TIMEOUT_REPLY,
                     &tev,
                     &timeout_ns,
                     NULL);

        lab_msg_t msg = {
            .type = MSG_AI_COMMAND,
            .seq = (uint32_t)(i + 1),
            .target_mm = proposals[i]
        };

        lab_reply_t rep;
        MsgSend(coid, &msg, sizeof(msg), &rep, sizeof(rep));

        usleep(1000);
    }

    printf("[AI Sandbox] Injecting 15 ms CPU starvation stall...\n");
    usleep(15000);

    name_close(coid);
    return 0;
}
```

### What the jail does—and does not do

`procmgr_ability(0, ...)` changes abilities for the calling process. With
`PROCMGR_AOP_DENY | PROCMGR_AOP_LOCK`, this lab prevents the sandboxed AI process from
restoring or using the denied abilities, including when it runs as root.

It does **not** by itself prevent a separate privileged process elsewhere on the system from
escalating its own priority. For a production system, combine per-process ability restrictions
with a QNX security policy, controlled process launch, filesystem permissions, and a trusted
supervisor boundary. QNX describes abilities as controllable through `procmgr_ability()` and
recommends security policies as the preferred mechanism for setting them. [4][6][10]

---

## Prove it: Benchmark deterministic recovery
Duration: 0:02:00

```bash
qcc -Vgcc_ntox86_64 -Wall -O2 fixed_supervisor.c -lm -o fixed_supervisor
qcc -Vgcc_ntox86_64 -Wall -O2 sandboxed_ai_test.c -o sandboxed_ai_test
scp fixed_supervisor sandboxed_ai_test root@$TARGET_IP:/tmp/
```

### Check your work

```sh
on -p 250f /tmp/fixed_supervisor &
pidin -F "%a %b %32N %p %J" | grep fixed_supervisor
/tmp/sandboxed_ai_test
slay -f fixed_supervisor
```

Typical verified output:

```console
[Fixed Supervisor] Locked at Priority 250f on Core 0 | 1 kHz Watchdog Armed
 413712   1 tmp/fixed_supervisor             250f RECEIVE
[AI Sandbox] Self-escalation to Priority 250 blocked: Operation not permitted (errno=1)
[IPC OK] seq=1 | Prio=250 (LOCKED) | in=11.5 -> out=11.5 mm | clamp reaction=890 ns
[IPC OK] seq=2 | Prio=250 (LOCKED) | in=14.2 -> out=14.2 mm | clamp reaction=760 ns
[IPC OK] seq=3 | Prio=250 (LOCKED) | in=25.4 -> out=18.0 mm | clamp reaction=810 ns
[AI Sandbox] Injecting 15 ms CPU starvation stall...
[WATCHDOG TRIP] Client silent for 2984 us (limit 2500 us). Safety clamp latched in 640 ns.
```

### Record your results

Run the test at least 20 times and record:

| Metric | What to record | Pass criterion |
|---|---|---|
| Supervisor priority during IPC | `pidin` priority field | `250f` remains unchanged |
| Unsafe-command clamp | `25.4 mm` input and returned command | Output becomes `18.0 mm` |
| Clamp reaction time | `reaction_ns` from `ClockCycles()` | Under 1,000 ns on your target |
| Silent-client detection | Watchdog trip message | About 2.5 ms after last valid client update |
| Sandbox escalation | `pthread_setschedparam()` result | `EPERM` / `Operation not permitted` |

Do not present a single best run as the system’s performance. Report median, p95, and maximum
values across repeated runs, plus CPU frequency, QNX image, target hardware, and compiler
flags. That makes the benchmark reproducible rather than anecdotal.

---

## Production hardening and checklist
Duration: 0:01:00

When the Safety Supervisor writes validated positions to a QNX Resource Manager such as
`/dev/surgical_arm`, restrict device writes to the authorized supervisor process.

```c
/* Inside your Resource Manager io_write() handler */
struct _client_info cinfo;

if (ConnectClientInfo_r(ctp->info.scoid, &cinfo, 0) != EOK) {
    return EPERM;
}

if (cinfo.pid != authorized_supervisor_pid) {
    /* The microkernel maintains the connection-to-process mapping. */
    return EPERM;
}
```

### QNX 8.0 mixed-criticality checklist

- [ ] Use `_NTO_CHF_FIXED_PRIORITY | _NTO_CHF_DISCONNECT | _NTO_CHF_UNBLOCK` for the safety channel
- [ ] Place `struct _pulse hdr` at byte offset 0 in every pulse-capable receive buffer
- [ ] Run the supervisor with the privilege required for Priority 250
- [ ] Use an independent `CLOCK_MONOTONIC` timer pulse; never trust the client to heartbeat
- [ ] Handle `_PULSE_CODE_UNBLOCK` with `MsgError(..., ETIMEDOUT)`
- [ ] Pin hard real-time threads to isolated cores with `ThreadCtl(_NTO_TCTL_RUNMASK, ...)`
- [ ] Deny and lock dangerous abilities in the untrusted process at startup
- [ ] Bound every external IPC call with `TimerTimeout()`
- [ ] Use `ConnectClientInfo_r()` to authorize device writers
- [ ] Report repeated-run timing statistics, not only a single best-case measurement
- [ ] Treat the lab as a simulation; do not connect it to clinical or physical actuators

---

## Congratulations!
Duration: 0:01:00

You reproduced two classic mixed-criticality IPC failures, then built a QNX 8.0 Safety Cage
that retains its priority, detects silent clients independently, clamps unsafe commands, and
restricts an untrusted AI process’s abilities.

### Before vs after

| Failure scenario | Naive default channel | Hardened QNX 8.0 cage |
|---|---|---|
| Priority 20 client sends `MsgSend()` | Server inherits Priority 20 | Supervisor remains at `250f` |
| Priority 35 CPU hog runs for 800 ms | Safety response delayed by roughly 0.8 s | Fixed-priority supervisor retains control |
| AI client freezes for 15 ms | Message-driven supervisor can wait indefinitely | 1 kHz watchdog detects silence after about 2.5 ms |
| Unsafe 25.4 mm proposal | Passed through | Clamped to 18.0 mm with sub-microsecond measured clamp reaction |
| Sandboxed process tries to raise its own priority | May succeed if it has the required ability | `procmgr_ability()` denies and locks the ability |

### Explore the full reference system

Want to see this safety cage extended into a complete five-process surgical-robotics
architecture, with a live 30 Hz jitter oscilloscope, neural tremor filter, and fault-injection
controls?

[Explore NeuroGuard-RT on GitHub](https://github.com/mynameisprem-pj/neuroguard-rt)  
[Download Complete Lab Kit (.zip)](https://mynameisprem-pj.github.io/neuroguard-rt/qnx-safety-lab-kit.zip)
