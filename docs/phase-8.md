# Phase 8 — CAN with FlexCAN1, from registers

**Tag:** [`phase-8`](https://github.com/hafeezmhd/cortex-m33-bare-metal-mcxn236/tree/phase-8) (e344d44) ·
**Tag 8.2:** [`phase-8.2`](https://github.com/hafeezmhd/cortex-m33-bare-metal-mcxn236/tree/phase-8.2) (8a1dc69) ·
**Log:** `learning_log.md`, blocks "8.0 issued" … "8.2 locked, measured + graded" (sessions 31–32, 27 Nov – 8 Dec 2026)

FlexCAN1 brought up with no SDK driver: clock gate, reset, clock source and divider, pin mux,
Freeze-mode initialisation, bit timing composed by hand, message buffers, and a polled task that
sends a frame every 500 ms on the same FreeRTOS image that runs the Phase 7 Modbus slave. 8.1 ran
in the controller's **internal loopback** (no second node); 8.2 ran on a **real two-node bus** with
a BeaglePlay (Linux SocketCAN, Bosch M_CAN) — frames both ways, no errors (section 7).

## 1. From clock to connector (8.0)

| Layer | Setting | Source |
|---|---|---|
| Bus clock | AHBCLKCTRL2 bit 15 (SET register 0x5000_0228) | RM p.269 |
| Reset | PRESETCTRL2 bit 15 released (CLR register 0x5000_0148) | RM p.256 |
| FlexCAN clock | FLEXCAN1CLKSEL 011b = FRO_HF 48 MHz, FLEXCAN1CLKDIV DIV 1 → **24 MHz** | RM p.314–316; "1:1 ratio … is not allowed" with the 48 MHz bus clock (p.2006) |
| Pins | P4_16 CAN1_TXD / P4_15 CAN1_RXD, ALT11 (+ input buffer on RX) | RM Table 64 p.112 |
| Registers | CAN1 at the Secure alias 0x500D_8000 | RM p.2018 |
| Transceiver | U11 TJA1057, standby pin pulled low by R185 → always on | schematic sheet 11 |
| Connector | J13: 1 = 5 V, 2 = CAN1_H, 3 = GND, 4 = CAN1_L | UM12041 Table 14 |
| Termination | R184 + R189 = 2 × 62 Ω split → the board end is already terminated | schematic sheet 11 |

## 2. Freeze mode and the init order

FlexCAN accepts its configuration only while frozen. Clearing MDIS puts it straight into Freeze
(FRZ and HALT are 1 from reset, p.2010). `can1_init()` follows RM 52.5.1 (p.2015–2016):

1. clear MDIS → wait LPMACK 0 → wait FRZACK 1;
2. write all 32 message buffers, RXIMR0–31, ERFFEL and the four global masks (p.2016 NOTE:
   initialise all FlexCAN memory — the RAM powers up with random content and parity);
3. MCR: IRMQ 1 (one filter per buffer), MAXMB 1 (buffers 0 and 1 in use);
4. CTRL1 (bit timing), MB0 as an idle TX buffer, MB1 ID then EMPTY, RXIMR1 (Freeze-only register, p.2059);
5. clear HALT → wait FRZACK 0 and NOTRDY 0.

| MCR | Measured | Set bits |
|---|---|---|
| frozen, before HALT 0 | **0x5981_0001** | FRZ 30, HALT 28, NOTRDY 27, FRZACK 24, SUPV 23, IRMQ 16, MAXMB 1 |
| running | **0x4081_0001** | FRZ 30, SUPV 23, IRMQ 16, MAXMB 1 |

**Document error found:** RM Table 414 (p.2012) says an MCR access gives a bus error; MCR was read
and written in both modes with CFSR 0. The memory map (p.2018, RW) is right.

## 3. Bit timing: 500 kbit/s from 24 MHz

One time quantum Tq = (PRESDIV + 1) / 24 MHz. PRESDIV 3 → Tq = 166.67 ns; 500 kbit/s = 2 µs = **12 Tq**:

| Segment | Tq | CTRL1 field (value − 1) |
|---|---|---|
| SYNC | 1 | — |
| PROPSEG | 4 | PROPSEG 3 (bits 2:0) |
| PSEG1 | 5 | PSEG1 4 (bits 21:19) |
| PSEG2 | 2 | PSEG2 1 (bits 18:16) |
| RJW | 2 | RJW 1 (bits 23:22) |

Sample point 10/12 = **83.33 %** — the nearest legal value to the BeaglePlay's 87.5 % inside CTRL1
and the RM's Table 406 ranges (all candidate prescalers checked in 8.0). CTRL1 = **0x0361_0003**,
or 0x0361_1003 with LPB (loopback) set. 96 bus clocks per bit, far above the minimum of 16
(Table 411). At 250 kbit/s only PRESDIV changes: 7 → 0x0761_0003.

## 4. Message buffers

Each buffer is 16 bytes at 0x80 + 0x10·n: control/status (CS), ID, data bytes 0–3, data bytes 4–7.
Data byte 0 is bits 31:24, so the word 0x1122_3344 goes out as `11 22 33 44`.

| Use | Words |
|---|---|
| MB0 transmit | ID 0x123 << 18 = 0x048C_0000; data; **CS last** = 0x0C48_0000 (CODE 1100 send, SRR 1, DLC 8) — the CS write launches the frame (p.1969–1970) |
| MB1 receive | ID first, then CS 0x0400_0000 (EMPTY); RXIMR1 0x1FFC_0000 = compare ID bits 28:18 only |
| Service (p.1973) | poll the **IFLAG** bit (not CODE: a serviced buffer stays FULL); read CS until BUSY 0 (this read locks the buffer, p.1981); read ID + data; clear the IFLAG bit (W1C); read TIMER to unlock |

## 5. Measured on hardware (8.1, internal loopback, image e344d44)

Build (IDE): 0 errors / 0 warnings, text 11,184, data 8, bss 4,832; FLASH 11,192 B.

| Reading | Value | Meaning |
|---|---|---|
| IFLAG1 | 0x3 | MB0 sent, MB1 received |
| MB1 CS | **0x0208_02F7** | FULL, SRR 0, IDE 0, RTR 0, DLC 8, timestamp 0x02F7 |
| MB1 ID / data | 0x048C_0000 / 0x1122_3344, 0 | the frame we sent, sequence 0 |
| MB0 CS after sending | 0x0848_02F7 | back to INACTIVE, SRR still 1, same timestamp |
| ECR | 0 | no errors |
| CS write → IFLAG1 seen | **11,278 cycles** = 117.5 bit times | frame = 115 bits (98 SOF…CRC + 7 stuff + delimiter, ACK, delimiter + 7 EOF) = 11,040 cycles; 238 cycles not split |
| `g_cfsr`, `g_assert_line` | 0, 0 | no fault, no kernel assert |

A received standard frame reads SRR 0 even though the sender wrote 1. Reading **another** buffer's
CS also unlocks a locked buffer (p.1981) — the task's MB0 read would have unlocked MB1 even without
the TIMER read.

## 6. Errors and a node alone

ECR holds TXERRCNT (7:0) and RXERRCNT (15:8); ESR1 FLTCONF (5:4) gives the state — 00 Error Active,
01 Error Passive, 1x Bus Off (p.2043). ESR1's error flags clear when read (p.2037), so the debugger
never reads it. A FlexCAN node alone on a bus gets no acknowledge: TXERRCNT climbs to 128 (Error
Passive) and stops — "The chip never goes into the Bus Off state" (p.2035). A BeaglePlay node tested
alone in July 2026 went Bus Off at TX count 248. On 8 Dec the cause was found: with error reporting
on, every error was `tx-dominant-bit-error` at bit 0 — the controller could not put a single
dominant bit on the bus, because its TX and RX were swapped at the MCP2562 transceiver (the
mikroBUS pin printed "RX" carries MCAN0_TX). Bit errors keep raising the count past 128 → Bus Off.
After swapping the two wires, the lone BeaglePlay saw only ACK errors and stopped at **128, Error
Passive**, retrying for ever — the same rule the RM states for FlexCAN.

## 7. On a real bus with a BeaglePlay (8.2, tag `phase-8.2`)

| Change from 8.1 | Value | Why |
|---|---|---|
| CTRL1 | 0x0361_0003 (LPB 0) | in loopback the TX pin is held recessive and the RX pin ignored (p.2028) |
| MCR SRXDIS | 1 | own frames are not stored (p.2024) |
| IDs | TX 0x123 from MB0, RX 0x321 into MB1 | the two directions are told apart on `candump` |
| Task | launch only after IFLAG1 bit 0 (acknowledged); service MB1 whenever bit 1 is set | a buffer being retried is never rewritten |

**Bench:** J13 is a 2×2 header (1 = 5 V, 2 = CAN_H, 3 = GND, 4 = CAN_L); idle CAN_H/CAN_L read 2.36 V.
J13 pins 2/4/3 → the BeaglePlay's MCP2562 CANH/CANL/GND, 120 Ω at the BeaglePlay end; across the bus
**61.2 Ω** unpowered (120 ∥ 124). Pin 1 is never wired. Build: text 11,216, data 8, bss 4,836 (FLASH 11,224 B).

| Measured (8 Dec 2026) | Value |
|---|---|
| FRDM → BeaglePlay | `can0  123  [8]  11 22 33 44 00 00 01 18`, one frame every 498.8 ms, sequence without gaps (~280 frames) |
| First frame on the FRDM | `g_can_tx_ok` 1, timeout 0, ECR 0, MB0 CS after sending 0x0848_02F7; CS write → IFLAG1 bit 0 = **11,200 cycles** |
| BeaglePlay → FRDM (`cansend can0 321#AABBCCDD`) | MB1 CS 0x0204_586D (FULL, DLC 4), ID 0x0C84_0000, data 0xAABB_CCDD |
| BeaglePlay node timing | 80 MHz, 160 tq of 12.5 ns per bit, sample point 87.5 %, SJW 125 ns — works with the FRDM's 83.33 % |

**A debugger halt freezes FlexCAN on a live bus.** With the FRDM halted at a breakpoint (MCR.FRZ 1,
p.1966), the BeaglePlay's `cansend can0 321#11` got no acknowledge: ERROR-PASSIVE, TX count 128, frame
not delivered. One `continue` later the retried frame arrived (MB1 CS 0x0201_F195, DLC 1, data
0x1100_0000) and the BeaglePlay's count dropped to 127. Practical meaning: halting one node of a
running system stops it acknowledging — the other nodes' error counters climb while you debug.

Open: the 498.8 ms period (vs ≥ 500 ms expected) suggests the FRDM's FRO runs ~0.25 % fast against the
BeaglePlay (inference); `candump` reports "lost arbitration at bit 0" next to each error on a one-node
bus (driver reporting — not studied).

## 8. Scores

8.0 paper 3.75/4 · 8.1 questions 2.3/3, predictions 1.5/8 (hardware: loopback PASS) ·
8.2 questions 1.85/3, predictions 4/8 (hardware: real bus PASS) · Phase 8 self-test 1.55/3.
