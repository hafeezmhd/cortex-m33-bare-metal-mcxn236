# Bare-metal Cortex-M33 from scratch, up to a hand-ported FreeRTOS — NXP FRDM-MCXN236

No SDK startup, no SDK linker script, no CMSIS headers, no C library: one hand-written
linker script, one hand-written vector table + `Reset_Handler`, C that talks to registers
through its own address macros — then a hand-written PendSV context switcher, the FreeRTOS
kernel brought up on that same startup code, and on top of it a Modbus RTU slave and a
FlexCAN CAN node, both driven from registers. Every step was predicted first,
run on the board, and checked against debugger readings. The full record (prediction, raw
result, grade, lesson) is in [`learning_log.md`](learning_log.md).

**Board:** FRDM-MCXN236 (MCXN236, Arm Cortex-M33 r1p0, FPv5-SP, TrustZone-M; runs Secure,
48 MHz FIRC) · **Tools:** MCUXpresso IDE 25.6 (GCC 14.2.1, `-O0`, `-nostdlib`), LinkServer/GDB
via the on-board MCU-Link · **Kernel:** FreeRTOS-Kernel V11.2.0, port `GCC/ARM_CM33_NTZ`
(Secure-only).

## What is proven on hardware

| Phase | Topic | Measured evidence (examples) | Write-up |
|---|---|---|---|
| 1 | Boot from nothing | Own `.ld` + 56-word vector table; boot ROM calls our `Reset_Handler` (BLX); `.data` copy / `.bss` zero; FPU enabled via CPACR before any FP instruction (NOCP fault reproduced when skipped) | [phase-0-1.md](docs/phase-0-1.md) |
| 1 | Register to pin | Red LED (P4_18, active-low) and LPUART4 at 115200 8N1 to the VCOM — clock gates, resets, pin mux, FLEXCOMM mode, BAUD/CTRL all written by our code | [phase-0-1.md](docs/phase-0-1.md) |
| 2 | Exceptions and NVIC | SysTick period = 48,000 cycles (CYCCNT); 3 priority bits (write 0xFF → read 0xE0); preemption vs waiting vs tail-chaining, tail-chain proven by cycle count (23 vs ≥ 32); DSB/ISB placement measured | [phase-2.md](docs/phase-2.md) |
| 3 | Faults on purpose | DIVBYZERO and UNALIGNED traps; stack overflow via MSPLIM (STKOF, SP = limit, no frame); precise BusFault (BFAR 0x500B_4030); MemManage via the MPU (MMFAR 0x2000_8040), and proof the faulting store never wrote memory; handlers trust MMFAR/BFAR only when the VALID bit is set | [phase-3.md](docs/phase-3.md) |
| 4 | Modes, privilege, SVC | Thread mode on PSP (CONTROL 0xC → 0xE + ISB; fault frame 0x2000_B000 → 0x2000_AF98, EXC_RETURN 0xFFFF_FFED); unprivileged Thread under the MPU faults on its first fetch (CFSR 0x11 = IACCVIOL + MSTKERR); `svc 0` handler reads imm8 at the stacked return address − 2 and clears nPRIV (CONTROL_S 0xF → 0x1 on entry → 0x0 → 0xE after return: only nPRIV survives the return) | [phase-4.md](docs/phase-4.md) |
| 5 | Own context switcher | PendSV handler in assembly, two tasks on their own PSP stacks with hand-built initial frames; SysTick pends PendSV every 100 ticks and tail-chains into it (LR 0xFFFF_FFFD); one switch = **70 cycles**; a SysTick forced to preempt PendSV nests on MSP (EXC_RETURN 0xFFFF_FFF1) and the switch still completes | [phase-5.md](docs/phase-5.md) |
| 6 | FreeRTOS port by hand | Kernel V11.2.0 on our startup + `.ld`, static allocation only, own `memset`/`memcpy`; port handlers own vector slots 11/14/15 (installation asserts pass); the start reclaims main's MSP (0x2000_FFB8 → 0x2001_0000); queue A → B: event switch (dt 0 ticks, loop 504) vs tick switch at equal priority (dt 1, loop 503); FreeRTOS switch = **250 / 252 cycles** vs our 70 (−O0 C call + BASEPRI window); stack used A 160 / B 156 / idle 100 B by 0xA5 scan; PSPLIM bits [2:0] read back 0, so the limit rounds down onto the TCB's last word | [phase-6.md](docs/phase-6.md) |
| 7 | Modbus RTU slave | LPUART4 at 19200 8E1 (BAUD 0x0F00_009C) to a pymodbus master on the PC; frame end by the UART's idle-line detector (IDLE **109,820 cycles** after the last byte = 44 bit times); RX interrupt → queue → task; FC 03/06/16, exceptions 01/02/03, bad CRC / other address / broadcast handled — 12 test cases as designed; slave reply latency **90.6 µs**; showed that an ignored GDB breakpoint still costs ~180 ms per hit (7.8 ms standalone vs 188.0 ms) | [phase-7.md](docs/phase-7.md) |
| 8 | CAN with FlexCAN | FlexCAN1 from registers: clocks (FRO_HF / 2 = 24 MHz), pins, Freeze-mode init (MCR 0x5981_0001 → 0x4081_0001), 500 kbit/s bit timing composed by hand (12 Tq, 83.33 %, CTRL1 0x0361_0003), mailboxes + per-buffer filter; internal loopback frame received intact (ID 0x123, 8 bytes, ECR 0) in 11,278 cycles for a 115-bit frame; found an RM table error (MCR "bus error"). **Real two-node bus** with a BeaglePlay (Linux SocketCAN, M_CAN): frames both ways at 500 kbit/s with ECR 0 over ~280 frames; showed that a debugger halt freezes FlexCAN on a live bus (sender waits at TX count 128, frame delivered on resume); traced an old "lone node goes Bus Off" result to TX/RX swapped at the transceiver | [phase-8.md](docs/phase-8.md) |

## Layout

```
source/frdmmcxn236_m33_scratch.c   main, tasks (counter, Modbus, CAN), fault handlers, register macros (header lists every step)
source/startup_m33.S               vector table, Reset_Handler, weak handler aliases
source/FreeRTOSConfig.h            our kernel configuration (every value from the log)
source/freertos/                   FreeRTOS-Kernel V11.2.0, unmodified (tasks.c, queue.c, list.c,
                                   include/, portable/GCC/ARM_CM33_NTZ/non_secure/)
m33_scratch.ld                     FLASH 1 MB @0x0, RAMB 32 KB @0x2000_8000
tools/mb_master.py                 Modbus master for the PC (pymodbus 3.16.2): demo, read, write, raw bytes
docs/phase-*.md                    one write-up per phase: what was built, what was measured, what it showed
docs/interview_drills.md           48 interview questions answered with the measured values (answers folded)
learning_log.md                    every step: prediction, raw result, grade, what was learned
```

## Build and run

Import into MCUXpresso IDE (File → Import → Existing Projects into Workspace), build the
`Debug` configuration (0 errors, 0 warnings; FLASH 11224 B, RAMB 4844 B), debug with the
MCU-Link probe. The VCOM (COM3) now carries only Modbus RTU at 19200 8E1, slave address 1:
from the project folder run `python tools/mb_master.py --port COM3 demo` (needs pymodbus 3.16.2
and pyserial). Holding register 1 switches the red LED; register 0 counts task-A loops (one per
500 ms). FlexCAN1 sends ID 0x123 (8 bytes) every 500 ms on J13 (pin 2 CAN_H, 4 CAN_L, 3 GND;
pin 1 is 5 V) at 500 kbit/s and receives ID 0x321 into MB1; it needs a second CAN node to
acknowledge. Read the `g_can_*` globals in GDB. The internal-loopback version is tag `phase-8`.

Each finished phase is tagged, so an earlier image can be built as it was:

| Tag | Commit | Image |
|---|---|---|
| `phase-4` | 6375ed1 | SVC back to privileged (4.3) |
| `phase-5` | 2a202a9 | own PendSV switcher, SysTick time slicing (5.3a) |
| `phase-6` | 31d7b5a | FreeRTOS, two tasks + a queue (6.2) |
| `phase-7` | de94afc | Modbus RTU slave + pymodbus master (7.1) |
| `phase-8` | e344d44 | FlexCAN1 internal loopback (8.1) |
| `phase-8.2` | 8a1dc69 | FlexCAN1 on a real bus with a BeaglePlay (8.2) — current `main` code |

`git checkout phase-5`, then Project → Clean before building. Phases 0–3 have no tag of
their own (they predate the repository's first commit).

## Method

Explain → compose → predict (values + a source for each) → lock → run on the board →
grade against hardware evidence only → log. References used: Arm DDI0553 (Armv8-M ARM),
Cortex-M33 TRM, NXP MCX N23x Reference Manual, FRDM-MCXN236 user manual and schematics
(not included here; available from Arm and NXP).

## Licence

Own code and documents: MIT, see [`LICENSE`](LICENSE). The FreeRTOS kernel files in
`source/freertos/` are unmodified copies of FreeRTOS-Kernel V11.2.0 (from the NXP SDK 26.06
`freertos-kernel-upstream` folder) under their own MIT licence, see
[`source/freertos/LICENSE.md`](source/freertos/LICENSE.md).
