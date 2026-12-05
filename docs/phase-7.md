# Phase 7 — a Modbus RTU slave on the FreeRTOS image

**Tag:** [`phase-7`](https://github.com/hafeezmhd/cortex-m33-bare-metal-mcxn236/tree/phase-7) (de94afc) ·
**Log:** `learning_log.md`, blocks "Phase 7/8 re-plan + 7.0 issued" … "Phase 7 closed" (sessions 28–30, 24–27 Nov 2026)

The Phase 6 FreeRTOS image became a Modbus RTU slave: a PC master (Python, pymodbus) reads and
writes eight holding registers over the board's USB serial port (LPUART4 → MCU-Link VCOM, COM3).
The receive side is interrupt-driven and hands whole frames to a task through a queue; the end of
a frame is found by the UART's own idle-line detector, not by a software timer. Every number below
was composed on paper first, then measured.

## 1. Decisions before any code (7.0)

| # | Decision | Why |
|---|---|---|
| D1 | LPUART4 → MCU-Link VCOM (COM3), TTL levels | the only serial path on the board to the PC; **no RS-485 transceiver** — stated as the gap |
| D2 | 19200 baud, 8E1 (CTRL M 1, PE 1, PT 0) | the Serial Line spec's default (V1.02 p.12) |
| D3 | End of frame = idle-line interrupt: CTRL IDLECFG 010 (4 idle characters), ILT 1 (count after the stop bit), ILIE | hardware measures the silence; no timer, no polling |
| D4 | ISR stores bytes; at IDLE it sends the frame length to a queue (`xQueueSendFromISR` + `portYIELD_FROM_ISR`); `task_modbus` (priority 2) checks address + CRC, executes, replies with polled TX | heavy work in a task, not in the interrupt |
| D5 | Slave address 1; holding registers 0 `g_cnt_a` (RO), 1 red LED (RW), 2/3 tick count low/high (RO), 4–7 scratch (RW) | every register is visible on the board or in GDB |
| D6 | FC 03 / 06 / 16; exceptions 01 / 02 / 03; bad CRC or another address → no reply | App. Protocol V1.1b3 p.15, p.19, p.30, p.48 |
| D7 | All earlier UART prints and the IRQ 39 test pend removed | COM3 carries only Modbus |
| D8 | PC master: `tools/mb_master.py` (pymodbus 3.16.2) with a raw-bytes mode for bad frames | bad CRCs and wrong addresses cannot be sent through pymodbus itself |
| D9 | IRQ 39 priority byte (IPR9 PRI_N3, 0xE000_E427) = **0x20** | a FromISR call needs a priority not more urgent than `configMAX_SYSCALL_INTERRUPT_PRIORITY` (0x20); at 0x00 it trips the assert at port.c 2132 |
| D10 | One 256-byte RX buffer, owned by the task from IDLE until its reply is sent; OR/NF/FE/PF (W1C) mark the frame bad → no reply | no copy, no race: the ISR drops bytes while it does not own the buffer |
| D11 | Broadcast (address 0): FC 06/16 executed, no reply | spec rule |
| D12 | Write to a read-only register → exception 02; FC 03 quantity 1–125 and FC 16 quantity 1–123, else 03 | spec limits |

## 2. Numbers composed on paper (7.0)

| Item | Value | Source |
|---|---|---|
| Bits per 8E1 character | 11 (start, 8 data, parity, stop) | Serial Line V1.02 p.12 |
| Character time at 19200 | 572.92 µs = 27,456 cycles at 48 MHz | |
| t3.5 (end of frame per spec) | 38.5 bit times = 2.005 ms | p.13 |
| IDLECFG 010 (our end of frame) | 4 characters = 44 bit times = 2.2917 ms | RM p.1884, p.1851 |
| BAUD | **0x0F00_009C**: OSR 15 (×16), SBR 156 → 19,230.77 baud, +0.16 % | RM p.1871; spec allows < 1 % TX |
| CTRL | **0x003C_0216**: RIE, ILIE, TE, RE, IDLECFG 010, M 1, ILT 1, PE 1, PT 0 | RM p.1879–1885 |

IDLECFG 010 waits 0.29 ms longer than t3.5. That is fine for a slave (it only delays the reply);
the spec's t1.5 inter-character check is **not** done — a frame with a 1.5–3.5 character gap inside
it is caught only by its CRC.

## 3. The CRC trick

CRC-16/Modbus (init 0xFFFF, LSB first, polynomial 0xA001, Serial Line p.39), low byte sent first.
Run over a whole received frame **including** its two CRC bytes, a good frame gives **0** — so the
task checks one value and needs no byte swapping.

## 4. Measured on hardware (7.1, image de94afc)

Build (IDE GCC 14.2.1): 0 errors / 0 warnings, text 10,279, data 8, bss 3,680; FLASH 10,288 B.
The IDE links the kernel objects first, so `LP_FLEXCOMM4_IRQHandler` landed at 0x1A80 (slot 55 = 0x1A81).

| Test | Request | Reply / effect |
|---|---|---|
| T1 | read regs 0–7 | 0x0152 0x0001 0x9374 0x0002 0 0 0 0 (count 338, tick 168,820 = 338 × 500 ms) |
| T2 / T3 | write reg 1 = 0 / 1 | LED off / on, read back 0 / 1 |
| T4 | FC 16 regs 4–5 | ok, read back 0x1234 0x0000 |
| T5 | read reg 8 | exception 02 (illegal address) |
| T6 | write reg 0 (RO) | exception 02 |
| T7 | `01 03 00 04 00 02` / `01 03 00 08 00 01` | `01 03 04 12 34 00 00 BE 85` / `01 83 02 C0 F1` |
| T8 | bad CRC | no reply |
| T9 | address 2 | no reply |
| T10 | FC 04 | `01 84 01 82 C0` (exception 01) |
| T11 | quantity 0 | `01 83 03 01 31` (exception 03) |
| T12 | broadcast write reg 5 = 0x55 | no reply; reg 5 reads 0x0055 |

At the 14th reply (breakpoint in `mb_send`): 141 bytes received in 17 frames, **158 interrupts =
141 RDRF + 17 IDLE** (one per byte, IDLE separate), ok 9, exceptions 5, CRC bad 1, other address 1,
errors 0, dropped 0, `g_assert_line` 0, BASEPRI 0 in the task.

**Frame end on the stopwatch:** IDLE came **109,820 cycles** after the last byte was read =
2.288 ms (44 bit times × 2,496 cycles = 109,824; predicted 109,824).

## 5. What a breakpoint costs (7.2, no code change)

First reply byte at the PC for `01 03 00 04 00 02`, five requests per setup (median):

| Setup | Median | Meaning |
|---|---|---|
| A standalone, no debugger | **7.8 ms** | request + idle + reply characters + PC/USB |
| B debugger attached, no breakpoints | 8.4 ms | an idle debugger costs nothing (within A's spread) |
| C `break mb_send` + `ignore 100` | **188.0 ms** | every hit still halts the core: ~180 ms per hit |

The 137–192 ms seen in 7.1 was therefore the debugger, not the slave. The slave's own time from
IDLE to the first reply byte is **4,348 cycles = 90.6 µs** (queue, task switch, two CRCs, process).
CYCCNT stops while the core is halted, so cycle stamps stay true even with breakpoints.

## 6. Gaps stated, not hidden

- TTL serial through the VCOM — no RS-485 driver, no half-duplex direction control.
- t1.5 inter-character timeout not detected (IDLE needs 4 characters).
- The PC/USB share of the 7.8 ms is not split (needs a logic analyser on P1_8/P1_9).

## 7. Scores

7.0 paper 3/4 · 7.1 predictions 3¾/8 (hardware: all 12 demo cases as designed) · 7.2 0/3 ·
Phase 7 self-test 1.85/3.

Next: [Phase 8 — CAN with FlexCAN1, from registers](phase-8.md).
