# frdmmcxn236_m33_scratch — Learning Log

Series: ARM Cortex-M33 + FreeRTOS from scratch on FRDM-MCXN236.
Theory: "ARM Cortex-M and FreeRTOS: Daily Study Guide" (sections cited as G1.8 etc.)
Priority: Study Checklist → Priority Ranking tab.
Capstone projects (frdmmcxn236_hello_world, _ns, _s) are never opened for editing, built or flashed.

## Rules (step 0.6)
- Allowed: CMSIS device header + core_cm33.h for register names/addresses only; debugger, .map, objdump.
- Not allowed until stated: SDK startup, SDK linker script, system_MCXN236.c, fsl_* drivers, FreeRTOS templates/demo configs.
- SDK versions may be read AFTER ours, for comparison only.
- Every step: explain → cite guide → PREDICT → run → verify on hardware → log. Never silently revise; log original + correction.
- No PASS/FAIL without hardware evidence (registers, memory view, disassembly, serial).

## Phase 0 — Setup and read-only audit (2026-10-13)

### 0.1 Toolchain
| Item | Value |
|---|---|
| IDE | MCUXpresso IDE v25.6.136 |
| SDK | SDK_2.x_FRDM-MCXN236 26.06.00, manifest 3.15.0 (newer than IDE line — observation) |
| GCC | Arm GNU Toolchain 14.2.Rel1, gcc 14.2.1 20241119 (IDE bundled) |
| LinkServer | 26.6.137 (IDE default path); 25.6.131 installed, unused |
| Probe | MCU-LINK FRDM-MCXN236 (r0E7), CMSIS-DAP V3.146, serial P3WFDLNLBQFFN, caps DEBUG/VCOM/SIO |
Decision: probe firmware stays at V3.146 for the whole series (3.160/3.172 installers present, not flashed).
Note: IDE option "Pull ISP on reset (MCU-Link)" is ON — check its effect at step 1a.

### 0.2 Documents
- MCX N23x Reference Manual Rev. 4, 2025-03-05
- Mask Set Errata 0P21K Rev. 2.0, 14 Apr 2025
- UM12041 FRDM-MCXN236 Board User Manual Rev. 3.0, 16 Aug 2024
- FRDM-MCXN236 schematic (latest history entry 24 Jan 2024)
- ARMv8-M Architecture Reference Manual DDI0553 B.z
- Cortex-M33 TRM 100230 Issue 08 (core r1p0)

### 0.3 Memory map (RM 3.4, Table 16, Table 17)
Prediction: flash @0x4000_0000 4 MB; SRAM @0x0 4 MB, several blocks; ROM @0x4000_0000;
alias = EXC_RETURN bit 0; peripherals/odd regions: no clue. Result: 1/6 (several blocks).
| Region | Non-secure | Secure | Size |
|---|---|---|---|
| Flash (2×512 KB) | 0x0000_0000 | 0x1000_0000 | 1 MB |
| Boot ROM | 0x0300_0000 | 0x1300_0000 | 256 KB |
| RAMX | 0x0400_0000 | 0x1400_0000 | 96 KB |
| RAMA–RAME | 0x2000_0000 | 0x3000_0000 | 256 KB (224 usable with default ECC) |
| Peripherals | 0x4000_0000 | 0x5000_0000 | — |
| PPB | 0xE000_0000 | not aliased | — |
Alias rule: address bit 28 = 1 → Secure.
Correction learned: EXC_RETURN bits describe the exception return (G4.5); memory security comes from the address via IDAU+SAU (G4.2).
Findings:
- RM contradiction: 3.4 says 0x0–0x1FFF_FFFF always Non-secure; Table 16 says 0x1000_0000+ Secure. Resolve with TT instruction (Phase 12).
- Each RAM block is a separate AHB port; no access may cross a block boundary (RM 4.4). Stacks/buffers stay inside one block.
- RAMB/RAMX ECC on by default hides RAME2/RAME3 (32 KB) → wizard shows SRAM 0x38000 (224 KB).

### 0.4 Core ID registers — deferred to step 1a (no attach to the capstone image).

### 0.5 Chip-specific unknowns
| Item | Answer given | Manual | Source |
|---|---|---|---|
| __NVIC_PRIO_BITS | 3 | 3 bits, 8 levels ✅ | RM 3.3.1 |
| Clock at reset | 12 MHz | fro_hf 48 MHz default; ROM runs CPU at 48 MHz unless CMPA BOOT_SPEED ❌ | RM 24.1, 12.2.4 |
| Watchdog at reset | running | WWDT MOD resets to 0 → stopped ❌ | RM 37, MOD reg |
| ROM checks | vector table + header | ✅ — see below | RM Table 158 |
Boot ROM reads our vector table: 0x00 SP must be valid RAM, 0x04 PC valid flash, 0x20 image length, 0x24 imageType (0 = plain), 0x28 CRC/ext header, 0x34 exec address (0 = XIP). Our reserved slots = 0.
SWD is disabled while the boot ROM runs.

### 0.7 Project creation
Wizard: FRDM-MCXN236, MCXN236VDF, Empty board files, C project, Copy sources ON,
all components unticked (TFM_NS/osa had to be found and unticked — a "–" box means a child is selected),
Redlib nohost-nf, semihost HardFault handler OFF, FPv5-SP-D16 Hard ABI, TrustZone None, flash link (not RAM).
Memory table: FLASH0 0x0/0x80000, FLASH1 0x80000/0x80000, SRAM 0x2000_0000/0x38000, SRAMX 0x0400_0000/0x18000.
Prediction: hello_world.c/.h. Result: source/frdmmcxn236_m33_scratch.c + 8 stub board files; no startup/device/CMSIS. 0/2.
Disk check (dir /s /b /a): 13 files, matches IDE tree.
Finding: Hard ABI + FPU off at reset → our Reset_Handler must set CPACR CP10/CP11 before any C code (else UsageFault NOCP).
Workspace is a git repo (workspace, main, ↑1 unpushed capstone commit). New files untracked; decision pending (A same repo / B .git/info/exclude).
Correction: log lives at project root (frdmmcxn236_m33_scratch/learning_log.md), not source/ as first planned. Kept — root is not compiled.

## Hardware checks queued for step 1a
CPUID / ID_PFR1 / MVFR0 · SYSCON DEVICE_ID0 (0xFF8) FLASH_SIZE/RAM_SIZE · security state (expect Secure) ·
main clock (expect 48 MHz) · WWDT0/1 MOD (expect WDEN=0) · IPR write 0xFF → read 0xE0 · "Pull ISP on reset" effect.

### Phase 0 self-test (2026-10-13): 2/5
Q1 ½ (rule right, addresses 0x0000_0100 NS / 0x1000_0100 S missing) · Q2 1 · Q3 ½ (CRC vs 0x28 → invalid → no jump, likely ISP; len=0 edge case unknown)
Q4 0 (CPACR CP10/CP11 off → UsageFault NOCP → escalates to HardFault FORCED; fix: set CPACR[23:20], DSB, ISB) · Q5 0 (5<<5 = 0xA0; low 5 bits unimplemented)
Re-test: Q4 in step 1b (on hardware), Q5 in Phase 2.

### 1a.1 Managed linker script OFF
Script the IDE expects: frdmmcxn236_m33_scratch_Debug.ld (project + config name), Script path empty → looked for in Debug/.
IDE default stack: end of SRAM → initial SP 0x2003_8000 (top of RAME1, single block). Heap: post-data.
Prediction: build fails at link (missing linker script). Result: build fails at COMPILE — board.h not found.
Cause: wizard created board/ but did not add it to the include path (-I has only source/). Generated project never builds.
Compile flags noted: -mcpu=cortex-m33 -mthumb -mfpu=fpv5-sp-d16 -mfloat-abi=hard -O0 -g3 -ffunction-sections -fdata-sections -fstack-usage.

### 1a.2 Board stubs removed, main() = for(;;)
Prediction: compile OK; no linking; fails on missing startup; warning for no return.
Result: compile OK; linker DID run; failed: "cannot open linker script file frdmmcxn236_m33_scratch_Debug.ld"; 0 warnings. Score 1/3.
Learned: linking always runs; ld needs the script before anything else; main() falling off = return 0 (C99), no -Wall warning.
Link flags: -nostdlib (no toolchain startup/libs), --gc-sections (unreferenced sections removed → vector table needs KEEP), -Map, -print-memory-usage.

### 1a.3 Hand-written m33_scratch.ld (MEMORY FLASH 1M @0x0, RAMB 32K @0x2000_8000; __stack_top = 0x2001_0000; .isr_vector KEEP + .text)
IDE settings: Linker script = m33_scratch.ld, Script path = .. → ld called with "-T m33_scratch.ld -L ..".
Prediction: succeeds; no warnings (-Werror); FLASH 1 MB; main discarded. Score 2/4.
Result: success, 1 warning "cannot find entry symbol Reset_Handler; not setting start address"; FLASH used 0 B; text/data/bss = 0.
Corrections: no -Werror in the command lines (only -Wall); 1 MB is Region Size, not Used Size.
Learned: --gc-sections keeps only what is reachable from ENTRY + KEEP(). No roots → empty image.
Post-build: objcopy/checksum commented out (LPC-era vector checksum not used on MCXN).

### 1a.3b Map file evidence
Prediction: heading "text"; section ".main"; ~1 KB. Score 0/3.
Result: "Discarded input sections": .text.main 0x8 (8 bytes). Cross-ref: main defined, never referenced → no gc root → discarded. Claim proven.
__stack_top = 0x20010000 ✓. Memory Configuration matches script ✓.
Note: --sort-section=alignment wraps our input patterns in SORT_BY_ALIGNMENT — the effective script differs from our file.

### 1a.4 startup_m33.S: 16-entry vector table (.isr_vector) + Reset_Handler (bl main; b .) + Default_Handler (b .)
Prediction: warning gone (Reset_Handler defined); main discarded (linker treats main as entry); FLASH ?; word1 = 1 (odd). Score 1.5/4.
Result: 0 warnings; FLASH 80 B = 64 (table) + 6 (Reset_Handler) + 2 (Default_Handler) + 8 (main) → main KEPT.
Learned: ld has no special "main". Roots = ENTRY + KEEP(); Reset_Handler's "bl main" makes main reachable. On bare metal main is just the function our reset code calls.
Assembler line: -x assembler-with-cpp (capital .S → C preprocessor runs).

### 1a.4b Static image check (objdump -s / -d)
Prediction: main@0x00, Reset_Handler@0x04, Default_Handler@0x08–0x3C; word1 "8-byte, dump it"; word0 = initial MSP from script; main = bl + b. Score 1/4.
Result: table 0x00–0x3F; main@0x40, Reset_Handler@0x48, Default_Handler@0x4E.
Word0 0x2001_0000 ✓ (__stack_top). Word1 0x0000_0049 = 0x48|1 ✓. Handlers 0x4F = 0x4E|1 ✓. Slots 0x20/24/28/34 = 0 ✓.
main @ -O0: push {r7}; add r7,sp,#0; nop; b.n 44 → 8 B, no epilogue (never returns). First RAM write = push → 0x2000_FFFC (RAMB).
Learned: table slots hold POINTERS; code sits after the table. Entries are 32-bit words. Word value = function address | 1.

### 1a.5a First flash + debug (default "stop at main")
Dialogs: Target mismatch (project MCXN236 vs probe MCXN236VDFT) → Yes (same part, suffix only). Probe FW update offered → declined (keep V3.146). IDE Debug Mode: Non-Stop.
Stopped: pc 0x44 <main+4> (bp after prologue). msp=sp=0x2000_FFFC (0x2001_0000 − 4 from push {r7}) → word0 loaded, first RAMB write OK.
lr 0x4D <Reset_Handler+4> → bl main at 0x48 executed. psp 0, ipsr 0 (Thread), epsr T, xpsr 0x6900_0000 (ROM leftover flags).
Inference (not fact): r0 = 0x49 = our reset vector → ROM loaded word1 and branched. r4 0x3000_F544 / r5 0x5000_0480 = Secure aliases → ROM runs Secure. r8–r11 magic patterns, meaning unknown.
RESULT: boot ROM accepted plain image (slots 0x20/24/28/34 = 0) and executed our Reset_Handler. PASS (hardware evidence above).

Security state (open since 0.3): msp_s = 0x2000_FFFC = active sp; msp_ns = 0 → running SECURE. Prediction from 0.3 CONFIRMED.
control_s = 0 → privileged, MSP, FPCA=0. msplim_s = 0 (no stack limit). primask/basepri/faultmask_s = 0 (nothing masked at handover).
Reason: core resets Secure; SAU off + ALLNS=0 → all Secure; most-secure wins. Does NOT resolve RM 3.4 vs Table 16 (SAU masks IDAU) → still TT in Phase 12.

FPU (queued check): MVFR0 = 0x1011_0021 → SIMDReg 1, FPSP 2 (SP ✓), FPDP 0 (no DP ✓), Div/Sqrt/Round 1. Matches -mfpu=fpv5-sp-d16. (DDI0553 D1.2.178)
FPCCR = 0xC000_0004 → ASPEN=1, LSPEN=1 (lazy stacking on, Phase 5); bit 2 decode deferred. s0–s31 = 0, FPCA = 0.

### 1a.5a (cont.) Resume/Suspend ×3
Prediction: pc 0x46; "PC will not move". Result: pc 0x44 ×3, sp 0x2000_FFFC ×3; DWT CYCCNT +~425M, +~420M cycles → core WAS running.
Learned: unchanged pc ≠ stopped core; CYCCNT is the proof. Always-0x44 = likely halt during branch refill (inference, 3 samples).
CYCCNT cannot give clock freq (wait time unknown) — clock check still queued.
CoreSight ROM table @0xE00F_E000: ITM 0xE000_0000, DWT 0xE000_1000, FPB 0xE000_2000, SCS 0xE000_E000, +0xE004_0000.
PID0 0x21 + PID1[3:0] 0xD → PARTNO 0xD21 = Cortex-M33 (TRM Table 3-5) ✓.

### 1a.5c CPUID (closes deferred 0.4)
Prediction: none given. CPUID @0xE000_ED00 = 0x411F_D210 → Arm, r1p0, PartNo 0xD21 (M33). Matches TRM Issue 08 reset value ✓.
Same row: ICSR 0; VTOR 0x0 (our table) ✓; AIRCR 0xFA05_0000 (PRIGROUP 0, BFHFNMINS 0, PRIS 0, little-endian);
SCR 0; CCR 0x201 (bits 9,0 RES1; DIV_0_TRP=0, UNALIGN_TRP=0 → Phase 3 must set them). Source: DDI0553 D1.2.

### 1a.5b Halt at first instruction (bp on Reset_Handler, Restart = real reset via boot ROM)
Prediction: MSP 0x40; PC 0x48 with bit0 clear; LR not given. Score 1/2.
Result: pc 0x48 <Reset_Handler>, epsr T; msp = msp_s = sp = 0x2001_0000 (word0, nothing pushed yet); r7 0 (reset happened).
lr 0x1302_D94D → inside boot ROM Secure alias (0x1300_0000–0x1303_FFFF), bit0 set → ROM CALLED us (BLX). r0 0x49 again (2nd boot) → ROM likely does BLX r0 with our vector (strong inference).
Correction learned: MSP ← word0 (__stack_top), not a code address. Thumb bit → EPSR.T, PC always even.
Open: CYCCNT advanced only 0xA8 across Restart → does not count through reset/ROM (cause unknown). Never compare CYCCNT across resets.
Flash log: only semihosting/CoreSight console found → replaced by direct flash read-back (1a.6).

## Session 2 (2026-10-14)

### 1a.6 Read-only memory audit (Memory view, halted at Reset_Handler) — first record, superseded by "1a.6 / 1a.6b" below
Prediction: flash = objdump (0x04 = 0x49); 0x50 → error; RAM 1000b 256 KB, FLASH 0110b 1 MB; NS alias returns 0; CUSTOMER_REVISION_ID 1010b.
Result: 0x00–0xBF "????" (wide monitor); 0x50 own monitor 0xFFFFFFFF; 0xC0–0x14F 0xFFFFFFFF (erased).
DEVICE_ID0 S 0x5000_0FF8 = 0x6A, NS 0x4000_0FF8 = 0x6A (no error). DIEID 0xFFC = 0xA0. 0x5000_1000 "??????5B" (reserved slot).
Decode (RM 14.4.1.90): FLASH_SIZE 0110b = 1 MB ✅; RAM_SIZE 1010b = 352 KB ❌ (= 256 RAMA–E + 96 RAMX; inference).
NS alias ❌: Secure transaction to NS alias is legal (G4.2); debugger access, CPU test in Phase 12.
Anomalies: same address 0x50 read two ways (???? vs FF); DIEID [23:8] reads 0 vs RM fixed 0x5209 → Memory view upper bytes untrusted (inference: byte-wise fallback). Flash and [27:24] ungraded → 1a.6b with x/wx.
Reasoning correction: RM says 1010b = NON-secure version; any other value = secure.

### 1a.6 / 1a.6b Read-only memory audit (halted at Reset_Handler)
Prediction (1a.6, locked before run): flash = objdump (0x04 = 0x49); 0x50 → error; RAM 1000b 256 KB, FLASH 0110b 1 MB;
Secure read of NS alias → 0; CUSTOMER_REVISION_ID 1010b. Score 1.5/5.
Memory view result: 0x00–0xBF "????"; 0x50 FF in a 2nd monitor; ID regs showed only low byte (0x6A, 0xA0).
GDB x/wx result (trusted):
  flash 0x00–0x4F = objdump word for word (table, Thumb bits, bl main = F7FF FFFA); 0x50+ = 0xFFFFFFFF (erased) ✅
  → probe programmed exactly 80 B; capstone image erased at least 0x50–0x14F. Closes "flash log not found".
  DEVICE_ID0 S 0x5000_0FF8 = NS 0x4000_0FF8 = 0x0540_006A:
    CUSTOMER_REVISION_ID 0101b → secure version (TrustZone present); ROM_REV_MINOR 4; FLASH 0110b = 1 MB; RAM 1010b = 352 KB
    352 = 256 RAMA–E + 96 RAMX (inference). Wizard's 224 KB = usable SRAM at 0x2000_0000 with ECC on.
  DIEID 0x5000_0FFC = 0x0059_D9A0: chip number 0x059D9, major 0xA, minor 0.
Lessons:
  - Register reads: use GDB x/wx. Memory view lost upper bytes on APB regs and showed stale/failed "????" for flash.
  - An alias is an address; security belongs to the transaction. A Secure access to the NS alias is legal (G4.2). Debugger access only; CPU test in Phase 12.
  - RM: 1010b = NON-secure version; any other value = secure.
RM discrepancy: DIEID reset diagram (RM 14.4.1.91) shows bits 23:8 = 0x5209; silicon reads 0x59D9. Unexplained.
Tutor correction: my "…5209 = 32-bit read OK" check assumed the RM value was right; it isn't for this die.

### 1a.7 Watchdog + clock gate (read-only, GDB x/wx, halted at Reset_Handler)
Prediction: AHBCLKCTRL0 = 0x603 with bit28 = 1; WWDT0 MOD = 0 with WDEN = 1; TV unchanged because core halted. Score 1/3.
Result: AHBCLKCTRL0 0x5000_0200 = 0x7FF (reset 0x603, RM 14.4.1.12) → ROM set bits 2–5 (RAMB–RAME ctrl clocks) + 6–8 (reserved).
  Bit28 WWDT0 = 0, bit29 WWDT1 = 0 → watchdog bus clocks gated.
  WWDT0 MOD 0x5001_6000 = 0 (WDEN 0); TV 0x5001_600C = 0xFF twice (reset value, not counting).
Confirms Phase 0 claim "WWDT stopped at reset" on hardware, after the ROM. No feed needed in 1b.
Caveat: WWDT0 clock gated → RM silent on gated reads; MOD=0 could be bus default. Queued: set bit28, re-read.
Lessons: ROM changes clock gates before handing over → never assume reset values at main(). TV frozen because WDEN=0,
  not because the core is halted. Decode your own predicted value before sending it.
  
### 1b.1 Globals with no .data/.bss rules (build only, NOT flashed)
Code: unsigned int g_init = 0x12345678; unsigned int g_zero; main: g_zero = g_init;
Prediction: builds, 0 warnings; .data/.bss in RAM (copied from flash); FLASH 80→88 B; VMA=LMA=0x60; .bss counts in FLASH
  because zeroes are stored. Score 1.5/5.
Result (clean build): 0 errors, 1 warning "LOAD segment with RWX permissions". FLASH Used 104 B, RAMB 0 B. size: text 96 data 4 bss 4.
Map/objdump -h: orphans → output sections named after input: .data.g_init VMA=LMA 0x60, CONTENTS LOAD DATA;
  .bss.g_zero 0x64, ALLOC only (file off 0x1064 = next section's → 0 bytes in file).
objdump -d: main 0x40–0x57: ldr r3,[pc] / ldr r3,[r3] / ldr r2,[pc] / str r3,[r2] + literals 0x60, 0x64 (+16 B).
  Reset_Handler moved 0x48→0x58, Default_Handler 0x4E→0x5E; bl re-encoded f7ff fff2 (linker fixes all refs).
Learned:
  - Unmatched input sections become orphans: ld places them after similar sections, in the same region (FLASH), silently
    (only --orphan-handling=warn reports them).
  - The store in main targets 0x64 = flash → would fault or be lost. Do not flash. (Optional Phase 3 experiment.)
  - RWX warning: .text (RX) + orphan .data/.bss (RW) contiguous → one ELF LOAD segment needing RWX (binutils ≥2.39 warns).
  - FLASH "Used Size" = address range used, including .bss; bytes actually programmed = 100.
  - .data goes to RAM only if the SCRIPT gives it a RAM VMA (> RAM AT > FLASH) and STARTUP copies it. Neither exists yet.
  
### 1b.2 .data/.bss output-section rules (build only, NOT flashed)
Script: .data : ALIGN(4) { __data_start__ … *(.data*) … __data_end__ } > RAMB AT > FLASH; __data_load__ = LOADADDR(.data);
        .bss : ALIGN(4) { __bss_start__ … *(.bss*) *(COMMON) … __bss_end__ } > RAMB
(Mistake caught before build: block first pasted into startup_m33.S. .S = assembler input, .ld = linker input.)
Prediction: .data VMA=LMA=0x60, .bss 0x64; RWX warning gone; FLASH 104 / RAMB 0. Score 0.5/3.
Result: 0 errors, 0 warnings. FLASH 100 B, RAMB 8 B.
  .data VMA 0x2000_8000 LMA 0x60 (CONTENTS LOAD DATA); .bss VMA 0x2000_8004 (ALLOC only; LMA 0x64 = same VMA−LMA offset, meaningless).
  .isr_vector: 0x2001_0000, 0x59, 0x5F…, reserved 0 → linker re-resolved table after code moved.
Learned: "> REGION" = VMA, "AT > REGION" = LMA. FLASH holds code + .data image; .bss costs RAM only.
  RWX warning gone: RW (RAMB) and RX (FLASH) no longer contiguous → separate segments (inference; objdump -p not run).
  Image still NOT runnable: nothing copies .data or zeroes .bss.
  
### 1b.3 .data copy + .bss zero in Reset_Handler (FLASHED)
Code: ldr =__data_load__/__data_start__/__data_end__ copy loop (ldr/str post-index #4); movs r3,#0 + str loop over
  __bss_start__..__bss_end__; bl main; b .; .ltorg.
Mistake caught before build: nested /* */ comments left "b ." live as first instruction and a stray */ on
  .type Default_Handler → rule: delete old code, don't comment it out; // for single lines.
Prediction: Stop A g_init = 0x12345678; B, C "no clue"; FLASH 116 B. Score so far 0/3, #4 pending.
Result (GDB x/2wx 0x20008000):
  A (Reset_Handler, before loops): 0xC5DB0FF2 0x0000000E (leftover RAM; origin unknown)
  B (main entry):                  0x12345678 0x00000000 → copy ✅ zero ✅
  C (after g_zero = g_init):       0x12345678 0x12345678 → store hits RAM ✅
PASS (hardware evidence above).
Learned: RAM is not zero at reset (g_zero was 0xE) → .bss zeroing is required, not cosmetic. Trace the loops by hand
  before predicting; "no clue" is not a prediction.
  
### 1b.4a FPU used with CPACR off → fault on purpose (Phase 0 Q4 re-test)
Code: main: volatile float f = 1.5f; f = f * 2.0f; (before for(;;)). Breakpoint on Default_Handler.
Prediction: IPSR 3; HFSR 0x40000000 FORCED; CFSR 0x00080000 "BusFault"; stacked PC at +0x18. Score 2/3. Q4: 0 → 2/3.
Result: stop at Default_Handler (pc 0xAC). xPSR 0x69000003 → IPSR 3 HardFault.
  CFSR 0x00080000 = UFSR.NOCP (bit 19; UFSR = CFSR[31:16], not BFSR). HFSR 0x40000000 FORCED.
  SHCSR 0x4 = HARDFAULTACT; USGFAULTENA = 0 → UsageFault disabled → escalated.
  Frame @MSP 0x2000FFD0: R0 B4, R1 20008008, R2 20008004, R3 3FC00000, R12 4, LR 95, PC 54, xPSR 69000000 (8 words, FPCA 0).
  EXC_RETURN 0xFFFFFFF9 (IDE Faults view): ES 1 Secure, SPSEL 0 MSP, Mode 1 Thread, FType 1 std frame, DCRS 1, S 1.
  objdump: 0x4E mov.w r3,#0x3FC00000; 0x52 str (integer, OK); 0x54 vldr s15 = first VFP instr = faulting PC ✅.
Learned: CFSR = MMFSR[7:0] | BFSR[15:8] | UFSR[31:16]. Stacked PC = faulting instruction (not next).
  Float constants can be moved/stored as integers → fault only at first real VFP instruction.
Open: GDB/LinkServer flash reads (x/3i 0x50) failed in HardFault state: "Debug port inaccessible after access at 0x40/0x50/0x4C";
  worked at Reset_Handler (1a.6b). Cause unknown. Test: x/3i 0x50 while halted at main.
Note: EXC_RETURN prediction spoiled by IDE Faults view.

### 1b.4b FPU enable in Reset_Handler (CPACR) — fix for 1b.4a
Code: first in Reset_Handler: ldr r0,=0xE000ED88; ldr r1,[r0]; orr r1,r1,#(0xF<<20); str r1,[r0]; dsb; isb.
  Same main as 1b.4a (volatile float f = 1.5f; f = f*2.0f). Breakpoints: main (stop-at-main), for(;;) line, Default_Handler.
Prediction: CPACR 0x00F00000; Default_Handler hits; FPCA 0 ("not doing anything float"); f not predicted. Score 1/4.
Result:
  main: CPACR 0xE000_ED88 = 0x00F00000 (CP10 = CP11 = 11b full access) ✅
  for(;;) (pc 0x60): xPSR 0x69000000 (IPSR 0), CFSR/HFSR/SHCSR = 0 → no fault; Default_Handler NOT hit.
  f @0x2000_FFF4 = 0x40400000 = 3.0f (1.5f 0x3FC00000, exponent +1).
  CONTROL_S = 0xC → nPRIV 0, SPSEL 0, FPCA 1, SFPA 1.
PASS (hardware evidence above). Closes Phase 0 finding "Hard ABI + FPU off → CPACR before any C".
Learned: Default_Handler runs only on an exception. FPCA set by HW on first FP instruction → future exceptions
  stack an extended (FP) frame, lazily filled (FPCCR.LSPEN=1) → Phase 5. SFPA = FP context is Secure.
  GDB names banked regs: control_s / control_ns (plain "control" invalid on this TrustZone core).
1b.3 #4 (FLASH bytes) never collected → ungraded.

### 1b.4c Debugger flash read retest
x/3i 0x50 at for(;;) (Thread, no fault): works. Failed in 1b.4a (HardFault state) → correlation with fault state
  (1 sample each), cause still unknown. 0x50 = middle of 32-bit mov.w @0x4E → "strh" garbage; disassemble from boundaries.
  No prediction given.

### 1c Thumb bit broken on purpose (BLX to even address)
Code: static void target(void){}; bad = (void(*)(void))((uintptr_t)target & ~1u); bad(); objdump: literal 0xD5 (target|1) →
  bic.w r3,#1 → 0xD4 → blx r3 @0x6A. main now push {r7,lr} (calls a function). Prediction: IPSR 3; CFSR UFSR bit 17 INVSTATE
  (BFSR 0); stacked PC 0xD4, T 0. Score 3/3. CFSR-layout re-test PASSED. Result: xPSR 0x69000003 (HardFault); CFSR 0x00020000
  = UFSR.INVSTATE; HFSR 0x40000000 FORCED. Frame @MSP 0x2000FF88: R0 E8, R1 20008008, R2 20008004, R3 D4, R12 4, LR 6D, PC
  D4, xPSR 68100000 (T=0, bit20=1). Frame size 0x2000FFF0 − 0x2000FF88 = 0x68 = 26 words = EXTENDED FP frame (FPCA=1 since
  1b.4b) vs 8 words in 1b.4a. EXC_RETURN 0xFFFFFFE9 → FType (bit 4) = 0 = extended frame; 1b.4a was 0xFFFFFFF9 (FType 1).
  Only difference. No prediction given. Learned: BLX with bit0=0 clears EPSR.T; fault raised at the target (stacked PC = even
  target), not at the blx. LR in frame = blx return (0x6D) → shows the caller. FPCA=1 → every exception stacks the 26-word
  frame (lazy fill, Phase 5). To verify (Phase 5): stacked xPSR bit 20 = SFPA (DDI0553 RETPSR) — inference, not checked in
  manual. Cleanup: target/bad lines removed from main after the experiment.

### 1d (started) LED path — facts verified, 1d.1 not yet run
RGB LED D13 (UM12041 Table 5 / Fig 7, schematic sheet 10): Red P4_18, Green P4_19, Blue P4_17; common anode → R166 0Ω →
  VDD_BOARD; cathodes via 680/470/470 Ω → MCU → active-low (from schematic; confirm in 1d.2). Using RED P4_18 (shared with
  mikroBUS PWM). Registers (Secure alias): AHBCLKCTRL0 0x5000_0200 bits 17 PORT4 / 23 GPIO4; PRESETCTRL0 0x5000_0100 bits
  17/23 (reset diagram 0; modify via SET/CLR); PORT4 PCR18 0x5011_A0C8; GPIO4 0x5009_E000: PDOR +40, PSOR +44, PCOR +48, PTOR
  +4C, PDIR +50, PDDR +54.

## Session 3 (2026-10-14 / 2026-10-15)

### 1d.0 Pre-checks (session 3, 2026-10-14)
mikroBUS socket: nothing plugged in (user-confirmed) → P4_18 drives only the red LED (D13, 680 Ω cathode resistor). Assumption CLOSED.
.c: 1c lines (target/bad/<stdint.h>) deleted, not commented. Clean build 0 errors / 0 warnings.
  FLASH 200 B (= text 196 + .data image 4), RAMB 8 B. size: text 196 data 4 bss 4.
  
### 1d.1 LED path read-only audit (halted at main, pc 0x46, GDB x/1wx)
Predictions arrived in the SAME message as results (3 h after request) → UNGRADED (rule: predictions locked before run).
  Sent: AHBCLKCTRL0 0x00208000 "written by our code"; PRESETCTRL0 0x00208000 "Port 4 enabled"; PCR18 0; PDDR 0.
Result:
  AHBCLKCTRL0 0x5000_0200 = 0x000007FF (same as 1a.7 at Reset_Handler) → bit17 PORT4 = 0, bit23 GPIO4 = 0 → clocks GATED.
  PRESETCTRL0 0x5000_0100 = 0x00000000 → PORT4/GPIO4 NOT held in reset.
  PORT4 PCR18 0x5011_A0C8 → "Cannot access memory" (gated → access error).
  GPIO4 PDDR 0x5009_E054 = 0x00000000 (gated, NO error → value not trustworthy).
Bit positions re-checked: RM 14.4.1.12 (bit 23 "Enables the clock for GPIO4", bit 17 "…PORT4"). SET/CLR regs: AHBCLKCTRLSET0 0x220, PRESETCTRLSET0 0x120 (RM Table SYSCON map).
Learned:
  - Our code never writes SYSCON; the ROM's 0x7FF reaches main unchanged. Of the 3 gates, only the clock is closed.
  - Gated-read behaviour is per peripheral: PORT4 errors, GPIO4 and WWDT0 read without error → a value from a gated block is not evidence.
  - 0x00208000 = bits 21+15; bits 17+23 = 0x00820000. Decode your own predicted value (repeat of 1a.7 lesson).
  - Clock gate (AHBCLKCTRL, 1 = on) ≠ reset control (PRESETCTRL, 1 = held in reset).
Open (updated): gated-read semantics → per-peripheral; RM chapter searched, no statement found.

### 1d.2a Open PORT4/GPIO4 clock gate from GDB (halted at main, pc 0x46)
Write: set {unsigned int}0x50000220 = 0x00820000  (AHBCLKCTRLSET0, write-1-to-set, RM 14.4.1.16)
Predictions arrived in the SAME message as results → UNGRADED (2nd time). New rule: predictions → tutor replies "locked" → run.
  Sent: 0x00820000|0x7FF = 0x008207FF; PCR18 0, MUX 0000b ALT0 GPIO; PDDR "ROM set no direction bit" (no value).
Result:
  AHBCLKCTRL0 = 0x008207FF (bits 17 PORT4 + 23 GPIO4 now 1; other bits unchanged → SET reg works)
  PORT4 PCR18 0x5011_A0C8 = 0x00000000 (was "Cannot access memory" in 1d.1)
  GPIO4 PDDR  0x5009_E054 = 0x00000000
RM 57.6.1.23: PORT4 PCR18 reset 0000_0000h; MUX[11:8] 0000b = Alternative 0 (GPIO); IBE bit 12 (input buffer) = 0.
Learned:
  - PORT4 gated → access error; clocked → reads. Cause = clock gate (single-variable change, 1 sample).
  - P4_18 is GPIO out of reset (MUX = ALT0) → no pin-mux write needed for the LED.
  - LED off because PDDR bit 18 = 0 (input).
  - GPIO4 gated-read semantics still UNRESOLVED: real PDDR was 0 too, so 1d.1's 0 proves nothing either way.
    Queued test: PDDR bit 18 = 1, clear clock (AHBCLKCTRLCLR0 0x5000_0240), re-read.
Tutor corrections:
  - Proposed 1d.2b "set PCR18 MUX to GPIO" assumed MUX needed changing; reset value is already GPIO. Step dropped.
  - Claimed 1d.2a would test GPIO gated reads; it could not (true value also 0).
  
### 1d.2b P4_18 → output from GDB (halted at main; clocks still on from 1d.2a)
Write: set {unsigned int}0x5009E054 = 0x00040000  (GPIO4 PDDR bit 18)
Predictions arrived in the SAME message as results → UNGRADED (3rd time).
  Sent: PDDR 0x00040000; PDOR 0 (reset, never written); LED ON (PDOR bit18 = 0 → pin low → current flows).
Result: PDDR = 0x00040000; PDOR 0x5009_E040 = 0x00000000; red LED D13 ON, bright red (visual).
PASS (register read-back + visual).
Learned:
  - Setting PDDR makes the pin drive PDOR's current bit at once → direction change alone lit the LED (PDOR reset 0).
  - Path confirmed: VDD_BOARD → R166 0 Ω → D13 red → R167 680 Ω → P4_18 (schematic "RGB LED"; no DNP parts).
    Pin low → LED on (consistent with active-low; 1d.2c drives high to complete the proof).
  - Inference: I ≈ (3.3 − ~1.9) / 680 ≈ 2 mA (typical values, not datasheet-checked).
  - GDB writes go through the debug port; no CPU instruction (str) executes while halted.
  - No external wiring needed: LED is on-board; the mikroBUS question only ruled out a second driver on P4_18.
Order for the 3 LED gates: clock (AHBCLKCTRL0) → reset (already released) → mux (already GPIO) → direction (PDDR).

### 1d.2c Drive P4_18 high with PSOR (GDB, halted at main) — first graded step of session 3
Predictions LOCKED before run (10:54). Score 2/3.
  #1 PSOR reads 0 "write-only" → value ✅, reason ½: RM map lists PSOR RW; diagram R = 0 → "writable, reads 0".
  #2 PDOR 0x00040000 via set-alias, no RMW → ✅
  #3 LED off because pin high → ½: missing ~0 V across D13 + R167 < Vf → no current.
Write: set {unsigned int}0x5009E044 = 0x00040000
Result: PSOR 0x5009_E044 = 0x00000000; PDOR 0x5009_E040 = 0x00040000; LED OFF.
PASS. Active-low PROVEN: 1d.2b pin low → ON; 1d.2c pin high → OFF.
Learned:
  - SET registers: write 1 → bit set in PDOR; writing 0 changes nothing; reads return 0 (RM 55.7.1.10).
  - Register map "RW" + diagram R row all-zero = writable, reads 0. Not "write-only". Quote the source you cite.
  - LED fully dark → VDD_P4 ≈ VDD_BOARD (inference).
RM conflict found (tutor, while checking): 57.3.1 "PCRn[MUX] = 0 → disabled/analog, input buffer off" vs
  57.6.1.23 "0000b = Alternative 0 (GPIO)" + separate IBE bit 12. Output works at MUX 0 (1d.2b/c). Input side → 1d.2d.
Process: predictions → "locked" → run worked. Keep it.

### 1d.2d PDIR with pin driven high, PCR18 = 0 (MUX 0, IBE 0) — read only
Predictions LOCKED (11:08). Score 1/1 (+#2 graded in 1d.2e).
  #1 PDIR 0x00000000: PDIR text "logic zero or not configured for use by a digital function" + IBE = 0 → ✅
  #2 bit 18 = 1 if IBE = 1 → pending (1d.2e)
Result: PDIR 0x5009_E050 = 0x00000000 while PDOR bit18 = 1, PDDR bit18 = 1, LED OFF.
PASS.
Learned:
  - Output and input are separate paths: pin drives high, yet PDIR reads 0 → input buffer off.
  - All GPIO4 PDIR bits 0: every PORT4 PCR resets to 0 → all input buffers off (inference).
  - Can't yet blame MUX 0 (RM 57.3.1) vs IBE 0 (RM 57.6.1.23): both were 0. Change one variable → 1d.2e.
  
  
### 1d.2e Input buffer on: PCR18 = 0x00001000 (IBE = 1, MUX = 0) — GDB, halted at main
Predictions LOCKED (11:18). Score 3/3. Also closes 1d.2d #2 (bit18 = 1 with IBE) ✅ → 1d.2d final 2/2.
  #1 PCR18 0x00001000 ✅  #2 PDIR 0x00040000 (others 0, IBE off) ✅  #3 LED off, IBE input-only ✅
     (wording: pin high = VDD_P4, not VDD_BOARD; equal only by inference from 1d.2c)
Write: set {unsigned int}0x5011A0C8 = 0x00001000
Result: PCR18 = 0x00001000; PDIR = 0x00040000; LED OFF.
PASS. RM CONFLICT RESOLVED (one-variable change: only IBE flipped, MUX stayed 0):
  - IBE (PCR bit 12) gates the digital input buffer; MUX 0000b = Alternative 0 GPIO is a digital mode (RM 57.6.1.23 correct).
  - RM 57.3.1 "PCRn[MUX] = 0 → disabled/analog, input buffer off" does NOT match this silicon.
    Inference: legacy Kinetis text. Not confirmed.
Rule for this chip: to read a GPIO pin, set PCRn.IBE = 1; otherwise PDIR reads 0.
Learned: change one variable at a time; 1d.2d alone could not separate MUX from IBE.

### 1d.2f Toggle with PTOR (GDB, halted at main; PCR18 IBE = 1)
Predictions LOCKED (12:10). Score 3/4.
  #1 PTOR reads 0x00040000 "RW → reads back" → ❌ reads 0 (RM 55.7.1.12 diagram R row all 0; cited 55.7.1.1 = wrong section)
  #2 PDOR 0 (bit18 1 → toggled) ✅  #3 PDIR 0 (IBE on, pin low) ✅  #4 LED ON ✅
Write: set {unsigned int}0x5009E04C = 0x00040000
Result: PTOR 0x5009_E04C = 0x00000000; PDOR = 0x00000000; PDIR = 0x00000000; LED ON (red).
PASS. PTOR flips PDOR bits with one write; PDIR tracks the pin (IBE = 1) → output and input agree.
Learned:
  - Read behaviour comes from the diagram's R row, not the map's RW column. PSOR/PCOR/PTOR = action registers, read 0.
  - Repeat error: same lesson as 1d.2c #1 → re-test in Phase 1 self-test.
State now: AHBCLKCTRL0 0x008207FF, PCR18 0x1000, PDDR 0x40000, PDOR 0, LED ON.

### 1d.2g Gate GPIO4 clock with PDDR = 0x00040000 (GDB, halted at main)
Predictions LOCKED (13:17). Score 2/3.
  #1 AHBCLKCTRL0 0x000207FF → value ✅, reason ½: "bits 16 + 17 set" wrong; 0x00020000 = bit 17 only (3rd decode slip)
  #2 PDDR 0 (gated → bus answers 0) → ✅ value; claim proven only by 1d.2g-b
  #3 LED stays ON → value ✅, reason ½: toggle was 1d.2f not 1d.2e; credited the PORT4 clock (unverified).
     Simpler: GPIO PDDR/PDOR flip-flops hold their state unclocked and drive the pad (inference).
Write: set {unsigned int}0x50000240 = 0x00800000  (AHBCLKCTRLCLR0, W1C, RM 14.4.1.17)
Result: AHBCLKCTRL0 = 0x000207FF; PDDR = 0x00000000 (no error); LED ON.

### 1d.2g-b Re-enable GPIO4 clock
Predictions LOCKED (13:27). Score 1.5/2.
  #1 bits 0–10, 17, 23 (= 0x008207FF; typed value missing a digit) → bits ✅, reason ½: reset is 0x603; ROM set bits 2–8 (1a.7)
  #2 PDDR 0x00040000, register never cleared; LED-on as evidence → ✅
Write: set {unsigned int}0x50000220 = 0x00800000
Result: AHBCLKCTRL0 = 0x008207FF; PDDR = 0x00040000.
PASS. OPEN QUESTION CLOSED (for GPIO4/PORT4, 1 sample each):
  - Gated GPIO4 read → 0, NO error; register contents retained; pin keeps driving.
  - Gated PORT4 access → error (1d.1/1d.2a).
  - → Gated-read behaviour is per peripheral. A missing clock enable on GPIO gives silent zeros, not a fault.
Still unknown: WWDT gated reads (1a.7).

## Session 4 (2026-10-15 / 2026-10-16)

### Log housekeeping (found at session-4 start, not yet done)
- Session 2 blocks appear twice: `###` copy (1a.6–1b.4c) and a flattened copy under "Session 2 (2026-10-14)".
- Session 3 blocks appear twice: `###` copy (1d.0–1d.2g-b) and a flattened copy under "Session 3".
- 1c exists only in the flattened copy → move it into a `###` block first, then delete the flattened copies.

### 1d.3 Light the LED from C code (session 4, 2026-10-15)
Code (main, after float lines): REG32(SYSCON_AHBCLKCTRLSET0 0x50000220) = (1u<<17)|(1u<<23);
  REG32(GPIO4_PDDR 0x5009E054) = 1u<<18; REG32(GPIO4_PCOR 0x5009E048) = 1u<<18;
  REG32(a) = (*(volatile uint32_t *)(a)).
Code check before build (tutor):
  - 0x5000_0220u: C has no '_' digit separator → compile error. Fixed.
  - Bits 10/16 copied from LPC55S16 → wrong chip. MCXN236: PORT4 = 17, GPIO4 = 23 (RM 14.4.1.12, log 1d.2a). Fixed.
  - Generic PDDR/PCOR macros would clobber CMSIS GPIO_Type members in 1e → prefixed GPIO4_/SYSCON_.
  - Comment swapped names (bit 17 = PORT4, 23 = GPIO4) → fixed in 1d.4.
Predictions LOCKED (19:41). Score 2/3 (P4 ungraded).
  P1 FLASH 2000 B, 0 warnings → ½ (0 warnings ✅; 236 B actual; "three registers" isn't a size reason)
  P2 LED off at main → value ✅, reason ½ (cause = PDDR bit18 = 0 after reset; flash reset erased GDB state)
  P3 LED on after PDDR line, pin drives PDOR → ✅ (PDOR value not given → that part ungraded)
  P4 "would not change", no values → UNGRADED (AHBCLKCTRL0 did change 0x7FF → 0x008207FF)
Result: build 0 errors / 0 warnings; FLASH 200 → 236 B; size text 196 → 232, data 4, bss 4.
  main pc 0x46: LED off. Clock line at pc 0x60. LED ON at the PDDR line. PDOR 0x00000000.
  for(;;) pc 0x78: AHBCLKCTRL0 0x008207FF; PDDR 0x00040000; PCOR 0x00000000; AHBCLKCTRLSET0 reads 0.
PASS (register reads + visual).
Learned:
  - Own code now does what GDB did in 1d.2: ROM bits 0–10 + bit 17 PORT4 + bit 23 GPIO4.
  - LED came on at PDDR (PDOR reset 0); PCOR was a no-op on the pin. Good practice: set the level
    (PCOR/PSOR) BEFORE the direction (PDDR) so the pin starts at a known value.
  - +36 B = 3 × (8 B instr: ldr literal + mov.w imm + str) + 3 × 4 B address literals (confirmed by objdump in 1d.4).
  - Take bit positions from THIS chip's RM / our log, never from a sister chip (LPC55 ≠ MCXN SYSCON map).
  - Predict sizes by counting instructions + literals; predictions need values to be graded.
  - Read the address asked for: SET register 0x...220 ≠ AHBCLKCTRL0 0x...200.

### 1d.4 Blink with PTOR + volatile busy-wait (session 4, 2026-10-16)
Code: setup order clock SET → PCOR → PDDR (1d.3 lesson). Loop: PTOR bit18; for (volatile uint32_t i=0; i<1000000u; i++){}.
  g_init/g_zero/float first removed by user, restored on tutor advice (one-variable change).
  Build: FLASH 236 → 272 B; size text 232 → 268, data 4, bss 4. 0 errors / 0 warnings.
objdump main (& $od --disassemble=main works): setup writes 0x60/0x68/0x70 = ldr literal + mov.w imm + str (8 B)
  + 4 B literal → 1d.3 inference CLOSED. PTOR 0x78–0x7E; i=0 0x80–0x84; loop body 0x86–0x92 (7 instr:
  ldr/adds/str i in RAMB, ldr i, ldr limit from flash, cmp, bls); 0x94 b.n 0x78.
  Limit literal 0x000F423F = 999999 (GCC: i < 1000000 → i <= 999999, bls).
Predictions LOCKED (11:40). Score 2.5/5.
  P1 0x86–0x92, 7 instr → ✅
  P2 13 cycles/iter (costs guessed, uncited) → ❌ measured 15
  P3 13,000,020 → ❌ measured 15,000,042 (structure right; 1M iterations right)
  P4a LED OFF during first delay (PTOR 0→1, pin high) → ✅
  P4b 18 ON flashes/10 s at 48 MHz → ½ (method + clock source right; value off from P2)
Result: stop at main pc 0x46, LED OFF. DEMCR 0x011007F0 (TRCENA 1); DWT_CTRL 0x40000001 (NUMCOMP 4, CYCCNTENA 1)
  → debugger had already enabled CYCCNT; set-writes were no-ops.
  Hit 1 @0x78: CYCCNT 0x00000117, LED ON. Hit 2 @0x78: CYCCNT 0x00E4E301, LED OFF.
  Δ = 15,000,042 = 15 × 1,000,000 + 42. Free run: 17 and 16 ON flashes / 10 s.
PASS (CYCCNT + visual).
Learned:
  - Delay iteration = 15 cycles (CPI ≈ 2.1 for 7 instructions). Never guess instruction costs; measure them with CYCCNT.
  - Clock ≈ 48 MHz ± 6% (16 flashes predicted at 48 MHz, 16–17 counted). Rules out 12 MHz (Phase 0) and 96 MHz.
    Not proof → SCG registers in 1e.
  - LED sequence: off at main (PDDR 0) → on after PCOR+PDDR → off after first PTOR. Active-low again.
  - CYCCNT stops while halted → breakpoint-to-breakpoint Δ counts only executed cycles.
Open:
  - Extra 2 cycles/iter: flash wait states on the literal load and/or branch-target fetch? (inference) Test: loop or limit in RAM.
  - DEMCR bits 4–10 = vector catch (DDI0553 layout, tutor from memory, verify) → debugger halts on faults by itself.

## Session 5 (2026-10-16 / 2026-10-17)

### Session-5 intake notes
- UM12041 Rev. 3.0 attached mid-session (missing from the first attachment set).
- learning_log.md: 1d.3 and 1d.4 blocks present, but 3 lines are older than session4_log_blocks.md:
  1d.3 "Comment still swaps names → fix" (fixed in 1d.4); 1d.3 "+36 B … objdump -d not yet run" (confirmed in 1d.4);
  1d.4 "g_init/g_zero/float kept" (session 4: first removed by user, restored on tutor advice).
  → Replace both blocks with the session4_log_blocks.md versions.
- Log housekeeping still pending: session 2/3 blocks appear twice; move 1c into a ### block, delete flattened copies.
- No source files changed in session 5 (.ld, .S, .c identical to end of session 4). All 1e work so far is GDB only.

### 1e.1 VCOM path from the documents (session 5, 2026-10-16) — docs only, no hardware
Predictions LOCKED (17:27 + addendum 17:58). Score 3/5 (P4 ungraded).
  P1 TX = P1_9 → ½ (value ✅; no reason)
  P2 RX = P1_8 → ½ (value ✅; no reason)
  P3 FC4, "pins 11/12" → ½ (FC4 ✅; 11/12 = camera header J9 pin numbers, UM Table 26; answer P1_8 = FC4_P0, P1_9 = FC4_P1)
  P4 "ALT0 for P4_18" + full ALT lists → UNGRADED (no value, wrong pin). Answer ALT2 = MUX 0010b.
  P5 R53→P1_9, R54→P1_8, R55/R56 DNP→P4_2/P4_3 → ✅ (values 0 Ω not predicted → ungraded part)
  P6 JP6 open → ½ (value ✅; no reason)
  Process: user answered "No" to "P4–P6 written after opening the docs?". P4's ALT lists match RM Table 64 text.
Result:
  Schematic sheet 3 (MCU_PORT_0_1_2_3): P1_8 → P1_8/FC4_RXD-MCULINK_VCOM_RX [4,12] + P1_8/SmartDMA_PIO4-CAMERA_D4;
    P1_9 → P1_9/FC4_TXD-MCULINK_VCOM_TX [4,12] + P1_9/SmartDMA_PIO5-CAMERA_D5.
  Sheet 4 (MCU_PORT_4_5_A): MCU_UART_TX [8] — R53 0 — P1_9/FC4_TXD-MCULINK_VCOM_TX
                            MCU_UART_RX [9] — R54 0 — P1_8/FC4_RXD-MCULINK_VCOM_RX
                            R55 0 DNP — P4_2/FC2_UART_TXD-MCULINK_VCOM_TX; R56 0 DNP — P4_3/FC2_UART_RXD-MCULINK_VCOM_RX
  Sheet 9 (MCU_LINK_DEBUG): MCU_UART_TX ↔ MCU_LINK_RX, MCU_UART_RX ↔ MCU_LINK_TX (tutor-read).
  RM 9.2.1 Table 64 (p.105): P1_8 ALT2 FC4_P0, ISP UART_RXD, MED+I2C+I3C; P1_9 ALT2 FC4_P1, ISP UART_TXD, MED+I2C. Default DIS.
  RM 57.6.1.x PCR MUX: 0010b = Alternative 2. → PCR8/PCR9 of PORT1 need MUX = 0010b (+ IBE=1 on RX, from 1d.2e).
  RM 50.2.3 (p.1719): LPUART mode FC_P0 = RXD, FC_P1 = TXD.
  RM 12.2.3 Table 157: boot ROM UART ISP = FC4 on P1_9 (TXD) / P1_8 (RXD).
  UM12041 Table 3: JP6 open (default) = VCOM enabled; shorted pulls LPC_HW_VER_6 low → VCOM disabled. §3.8: MCU-Link LPC55S69
    → P1_8/P1_9 via R54/R53; P1_8/P1_9 are the default UART ISP pins.
  UM12041 Table 26: P1_9 = camera header J9 pin 11, P1_8 = pin 12.
PASS (three documents agree).
Learned:
  - Off-page refs [n] = sheet numbers where the net continues; follow them until you reach the other chip. Ctrl+F the net name.
  - Board-level routing choice = fitted vs DNP 0 Ω resistors (FC4 route fitted, FC2 route DNP).
  - FC pin roles depend on the mode (LPUART: P0 = RXD, P1 = TXD); the ALT number only selects "FC4_Pm".
  - Every prediction needs a reason; missing reasons cost 2 points here.
Closed: camera header J9 empty (user-confirmed) → MCU-Link is the only other device on P1_8/P1_9.
Open: lead for "Pull ISP on reset": ROM UART ISP uses these same pins via MCU-Link VCOM (inference).

### 1e.2a Core clock from SCG / SYSCON (GDB read-only, halted at main pc 0x46) — session 5, 2026-10-17
Predictions LOCKED (10:11). Score 5/5.
  P1 CSR 0x03000000, SCS FIRC ✅   P2 RCCR 0x03000000 = CSR ✅   P3 FIRCCFG 0 → 48 MHz ✅
  P4 AHBCLKDIV 0 → ÷1, UNSTAB 0 ✅   P5 48 MHz, fits 1d.4 ✅
  Reason note: "ROM programs both" unproven — all values = RM reset values (cannot distinguish ROM write vs untouched; cf. 1a.7).
Result: SCG CSR 0x5004_4010 = 0x03000000 (SCS 0011b FIRC, RM 25.7.1.5, p.802); RCCR 0x5004_4014 = 0x03000000;
  FIRCCFG 0x5004_4308 = 0x00000000 (RANGE 0 = 48 MHz, RM 25.7.1.14); SYSCON AHBCLKDIV 0x5000_0380 = 0x00000000 (÷1, stable, RM 14.4.1.27).
  Core clock = 48 MHz. Check vs 1d.4: 15,000,042 / 48e6 = 0.3125 s per toggle → 16.0 ON flashes / 10 s (counted 16–17).
PASS. CLOSES open question "core clock ≈ 48 MHz ± 6% (visual)".
Learned:
  - FIRC = fro_hf (RM Table 204, p.758: "fro_hf: Clock output from FRO_144M. SCG_FIRCCFG[RANGE] controls the frequency").
  - CSR = active source (read-only, write → transfer error); RCCR = requested source. Equal → no switch pending.
  - Register values = configuration, not measured frequency; the blink count is the independent check.
  - Reset value = value at main here, but that alone doesn't show whether the ROM touched the register.

### 1e.2b FC4 functional clock registers (GDB read-only, halted at main pc 0x46) — session 5, 2026-10-17
Predictions LOCKED (11:14). Score 2/4.
  P1 FCCLKSEL4 0x00000007 (no clock) → ❌ read 0x3. (Alternative "0x3 if ROM configured FC4" was right; first value graded.)
  P2 FLEXCOMM4CLKDIV 0x40000000, HALT 1 → ✅
  P3 FROHFDIV 0x40000000, halted → ❌ read 0x0 (running, ÷1). Reason = RM reset value only (weak point: reset vs ROM-handed).
  P4 SEL 3, FROHFDIV.DIV 0, FLEXCOMM4CLKDIV.DIV 0, clear both HALTs → FC4 48 MHz → ✅ (design; verify in 1e.4)
Result: FCCLKSEL4 0x5000_02C0 = 0x00000003 (SEL 011b fro_hf_div; RM 14.4.1.23 p.282, reset SEL 111b = no clock, bits 31:3 'u')
  FLEXCOMM4CLKDIV 0x5000_0860 = 0x40000000 (HALT 1 → divider stopped, DIV 0; = RM 14.4.1.69 p.330 reset)
  FROHFDIV 0x5000_0388 = 0x00000000 (HALT 0 running, DIV 0 ÷1, UNSTAB 0; RM 14.4.1.29 p.287 reset 0x40000000)
  Clock chain (RM 24.3.17 Fig 83, p.768): fro_hf 48 MHz → FROHFDIV ÷1 (running) → FCCLKSEL4 = fro_hf_div → FLEXCOMM4CLKDIV (HALTED) → FC4.
PASS (register reads).
Learned:
  - FCCLKSEL4 and FROHFDIV were changed before main; FLEXCOMM4CLKDIV was not. Inference: boot ROM prepared FC4 (its UART ISP port, RM Table 157)
    — or the debugger connect script; not distinguished.
  - FC4 still has no functional clock: its divider is halted. One closed stage blocks the chain (cf. 1d.1).
  - Our init writes all three registers explicitly; never rely on ROM-left state.
  - Commit to one predicted value; hedged alternatives aren't graded.
Open: who set FCCLKSEL4/FROHFDIV: ROM or debugger? Test: read at Reset_Handler breakpoint after Restart (1a.5b method).

### 1e.3a UART gate audit (GDB read-only, halted at main pc 0x46) — session 5, 2026-10-17
Predictions LOCKED (11:35). Score 4.5/5.
  P1 AHBCLKCTRL0 0x7FF, bit14 0 ✅   P3 PRESETCTRL0 0, bit14 0 ✅   P4 PRESETCTRL1 0, bit15 0 ✅
  P2 AHBCLKCTRL1 0x0, bit15 0 → ½ (bit15 ✅; value 0x20000000; reason = RM reset value → weak point reset vs ROM-handed, 3rd time)
  P5 PCR8/PCR9 "Cannot access memory" (PORT1 gated) ✅
Result: AHBCLKCTRL0 0x5000_0200 = 0x000007FF (bit14 PORT1 = 0, RM 14.4.1.12)
  AHBCLKCTRL1 0x5000_0204 = 0x20000000 (bit15 FC4 = 0; bit29 = 1 but RESERVED, reset 0 — RM 14.4.1.13 p.266)
  PRESETCTRL0 0x5000_0100 = 0 (bit14 PORT1_RST 0); PRESETCTRL1 0x5000_0104 = 0 (bit15 FC4_RST 0, RM 14.4.1.7 p.252)
  PORT1 PCR8 0x5011_70A0 / PCR9 0x5011_70A4 → "Cannot access memory" (PORT1 base S 0x5011_7000; RM map PCR8 A0h, PCR9 A4h, reset 0)
PASS.
Learned:
  - UART path gates at main: PORT1 clock OFF, FC4 clock OFF, both resets released, FC4 functional divider HALTED (1e.2b).
  - Gated PORT access → error: 2 samples (PORT4 1d.1, PORT1 here).
  - Reserved bits can be 1 at main (AHBCLKCTRL1 bit29; cf. AHBCLKCTRL0 bits 6–8). Use SET/CLR registers, never '=' on AHBCLKCTRLn.
Open: AHBCLKCTRL1 bit29 (reserved) set before main — by ROM or debugger? Purpose unknown.

### 1e.3b Open PORT1 + FC4 bus clock gates (GDB writes, halted at main) — session 5, 2026-10-17
Writes: set {unsigned int}0x50000220 = 0x00004000 (AHBCLKCTRLSET0 bit14 PORT1)
        set {unsigned int}0x50000224 = 0x00008000 (AHBCLKCTRLSET1 bit15 FC4)  — RM 14.4.1.16 (SET0 220h, SET1 224h)
Predictions LOCKED (12:58 + addendum 13:04). Score 2/4.
  P1 AHBCLKCTRL0 0x00004000 → ❌ 0x000047FF (= 0x7FF | 0x4000)
  P2 AHBCLKCTRL1 0x00008000 → ❌ 0x20008000 (= 0x20000000 | 0x8000; bit29 reasoning was attached to AHBCLKCTRL0)
  P3 PCR8 0 ✅   P4 PCR9 0 ✅
  Process: first send had two values (P1) and descriptions only (P3/P4); addendum made P3/P4 gradable.
  print/x $pc not pasted; pre-setup state inferred from AHBCLKCTRL0 lacking bits 17/23.
Result: AHBCLKCTRL0 0x000047FF; AHBCLKCTRL1 0x20008000; PORT1 PCR8 0x5011_70A0 = 0; PCR9 0x5011_70A4 = 0 (now readable).
PASS.
Learned:
  - SET register write → target = old | bits. Predict the TARGET register, not the value written (cf. 1d.2a). NEW weak point.
  - Keep bits with their register: bit29 belongs to AHBCLKCTRL1 (1e.3a).
  - PORT1 gated → error; clocked → reads (2nd sample after PORT4).
  - PCR8/PCR9 = 0 at main → P1_8/P1_9 GPIO, IBE off; ROM did not leave them in UART mode (normal boot, inference).
  - Remaining UART gates: pin mux (PCR8/9 → ALT2, IBE on RX), FC4 functional divider HALT.

### Theory interlude (2026-10-17)
User asked for a full overview before 1e.3c. Tutor published "MCXN236 Register to Pin" (https://claude.ai/artifact/72Fy79CYu9xwfbzNWokNfA):
six layers (bus clock gate, reset, functional clock, pin mux, block setup, board), port vs pin vs GPIO/PORT, clock tree with
1e.2 values, register kinds (plain / action SET-CLR / read-only / reserved), UART 8N1 frame, LED vs UART chain table,
boot sequence, troubleshooting order. Linked from the Bench Map references.
Also verified for 1e.4: LPUART baud = baud clock ÷ ((OSR+1) × SBR) (RM 50.5.5.6, p.1871);
LP_FLEXCOMM init order (RM 50.2.4, p.1719): bus clock → functional clock → PSELID[PERSEL] → module config;
PSELID at FC base + 0xFF8, reset 0x0010_3070 (RM 50.2.6.1.1, p.1720). LP_FLEXCOMM4 base NS 0x400B_4000 (S 0x500B_4000).
Candidate: 48 MHz ÷ (16 × 26) = 115,385 baud (+0.16 % vs 115,200) — to be checked against the RM in 1e.4.

Session 5 tutor corrections: none of substance.

## Session 6 (2026-10-21 / 2026-10-22)

### Session-6 intake notes
- learning_log.md: all session 5 blocks (1e.1–1e.3b) present, but TWICE: an older ### copy at the end of the session-4 section
  (no session header; its 1e.1 still lists J9 as open) and the appended "## Session 5" section. Keep the appended section, delete the older copy.
- Housekeeping (1) session 2/3 duplicates + move 1c into a ### block, and (2) 1d.3/1d.4 stale lines: still pending.
- Source files at session start identical to end of session 4 (.ld, .S, .c 1d.4 blink).

### 1e.3c Pin mux P1_8/P1_9 → LP_FLEXCOMM4 ALT2 (GDB writes, halted at main pc 0x46) — session 6, 2026-10-22
Composition (user, tutor-checked): PCR8 = IBE 1 + MUX 0010b → 0x00001200; PCR9 = MUX 0010b → 0x00000200; LK (bit15) = 0
  (LK = lock until next reset). First attempts: bit 12 written as 1000 0000 0000b (= bit 11, inside MUX);
  0x1028/0x1029 = ALT2 in bits 7:4 + pin number in 3:0 → decodes to GPIO + ODE + SRE (+PS). Fixed via 16-bit grid.
Setup: redo 1e.3b SET writes → AHBCLKCTRL0 0x000047FF, AHBCLKCTRL1 0x20008000 ✓; PCR8/PCR9 before = 0 / 0.
Writes: set {unsigned int}0x501170A0 = 0x1200 ; set {unsigned int}0x501170A4 = 0x200
Predictions LOCKED (11:45). Score 2/2.
  P1 PCR8 0x00001200, fields read back (RM 57.6.1.18) ✅   P2 PCR9 0x00000200 (RM 57.6.1.19) ✅
Result: PCR8 0x5011_70A0 = 0x00001200; PCR9 0x5011_70A4 = 0x00000200.
PASS (register read-back).
Learned:
  - Bit n = a 1 followed by n zeros = 2^n (bit 12 = 0x1000). Fill a 16-bit grid; MUX [11:8] = 3rd hex digit from the right.
  - The pin number is chosen by the PCR ADDRESS (A0h = PCR8, A4h = PCR9), never by bits in the value.
  - PCR fields are RW (diagram fields span R and W rows) → read back; reserved bits (31:16, 14, 7) read 0.
  - Chain: Table 64 (NXP silicon: FC4_P0 → P1_8 ALT2, FC4_P1 → P1_9 ALT2) + board (R54/R53 to MCU-Link) +
    our MUX write + FC4 mode (RM 50.2.3: LPUART P0 = RXD, P1 = TXD). FC5 (ALT3) lands as P4/P5 = DSR_b/DTR_b → unusable.
  - Pin P1_8 is a general-purpose pad; MUX picks which internal signal reaches it. FC_P0..P6 are generic lines whose meaning
    depends on the FlexComm mode. Table 64 binds instance+line to package pins; chapter 50 gives the meaning.
  - UART lines cross over: MCU-Link TX → P1_8 (MCU RX); P1_9 (MCU TX) → MCU-Link RX. Net names are from the MCU's view.
  - Hex is notation: one hex digit = 4 bits, so fields line up with digits; GDB x/1wx prints hex.
Open (inference): P1_9 likely undriven until FC4 has a mode (PSELID) and a functional clock.

### 1e.3d FC4 functional clock from GDB (halted at main pc 0x46) — session 6, 2026-10-22
Composition (user, tutor-checked): FROHFDIV 0x5000_0388 = 0 (HALT 0, DIV 0); FCCLKSEL4 0x5000_02C0 = 3 (SEL 011b fro_hf_div);
  FLEXCOMM4CLKDIV 0x5000_0860 = 0 (HALT 0, RESET 0, DIV 0). First attempt FLEXCOMM4CLKDIV = 0x40000000 (HALT 1 = stopped) → fixed.
  Chain first written as FROHFDIV → CLKDIV → CLKSEL; RM 24.3.17 Fig 83 (p.768): fro_hf_div → FCCLKSEL4 mux → FLEXCOMM4CLKDIV → FC4.
  Write order = signal order; divider HALT released LAST so FC4 never sees a half-configured clock.
Setup: 1e.3b SET writes + 1e.3c PCR writes redone (new session); AHBCLKCTRL0 0x47FF, AHBCLKCTRL1 0x20008000, PCR8 0x1200, PCR9 0x200 ✓.
Predictions LOCKED (14:53). Score 3/3.
  P1 FROHFDIV 0 ✅   P2 FCCLKSEL4 3 ✅   P3 FLEXCOMM4CLKDIV 0 ✅ (reasons: RW fields read back, RM 14.4.1.29/.23/.69)
Result: before 0x00000000 / 0x00000003 / 0x40000000 (= 1e.2b); after 0x00000000 / 0x00000003 / 0x00000000.
PASS (register read-back). FC4 functional clock configured = 48 MHz (not measured; baud test in 1e.4).
Learned:
  - A read-back equal to the old value doesn't prove the write happened (FROHFDIV, FCCLKSEL4); only a changed value does (CLKDIV).
  - FROHFDIV has no RESET bit; FLEXCOMMnCLKDIV has HALT 30 / RESET 29 / DIV 7:0; UNSTAB 31 = status.
  - GDB-only UART gates complete: bus clocks, resets, functional clock, pin mux. Remaining: PSELID + LPUART config (1e.4).

### 1e.3e UART gates in C (bus clocks, resets, FC4 clock, pin mux) — session 6, 2026-10-22
Decision: option A (own prefixed macros) for 1e.3e; CMSIS device header revisited at 1e.4.
Code (after LED setup, before for(;;)): SET0 = 1u<<14 (PORT1); SET1 = 1u<<15 (FC4); PRESETCTRLCLR0 = 1u<<14; PRESETCTRLCLR1 = 1u<<15;
  FROHFDIV = 0; FCCLKSEL4 = 3u; FLEXCOMM4CLKDIV = 0; PCR8 = (2u<<8)|(1u<<12); PCR9 = 2u<<8.
  New macros: SYSCON_AHBCLKCTRLSET1 0x50000224, PRESETCTRLCLR0/1 0x50000140/144 (RM 14.4.1.11), FROHFDIV 0x50000388,
  FCCLKSEL4 0x500002C0, FLEXCOMM4CLKDIV 0x50000860, PORT1_PCR8/9 0x501170A0/A4.
Code check before build (tutor): core_cm33.h include (not in project) → removed; header history replaced → restored;
  unprefixed names → compile errors; SET0 bit 15 / SET1 bit 16 → wrong bits (correct 14 / 15, log 1e.3b 0x4000/0x8000);
  CLR registers written with 0 → no-op (write-1-to-clear). All fixed.
Predictions LOCKED (18:08), no reasons, no addendum. Score 3/9.
  P1 0/0, FLASH 300 B → ❌ (368 B)   P2 AHBCLKCTRL0 0x4000 → ❌ (0x008247FF)   P3 AHBCLKCTRL1 0x8000 → ❌ (0x20008000)
  P4 PRESETCTRL0 0 ½   P5 PRESETCTRL1 0 ½   P6 CLKDIV 0 ½   P7 PCR8 0x1200 ½   P8 PCR9 0x200 ½   P9 blinking ½ (count ungraded)
Process: first run halted at pc 0x78 (= first UART write in the new image; stale IDE breakpoint, inference) → reads discarded, rerun.
  First rerun paste read PCR8 twice instead of PCR9 → missing items requested before grading.
Result: build 0 errors / 0 warnings; FLASH 272 → 368 B; size text 364 data 4 bss 4. x/4i 0x78 = new image.
  main pc 0x46. Bp *0xba (PTOR, loop top): LED ON. AHBCLKCTRL0 0x008247FF; AHBCLKCTRL1 0x20008000; PRESETCTRL0 0; PRESETCTRL1 0;
  FLEXCOMM4CLKDIV 0x00000000; PCR8 0x00001200; PCR9 0x00000200. Free run: 16 + 16 ON flashes / 10 s (unchanged from 1d.4).
PASS (register reads + visual). Layers 1–4 of the UART path are now set by firmware and survive reset.
objdump main: 0x40 push; 0x46 first C line; LED writes 0x60/0x68/0x70; UART block 0x78–0xb9 (66 B); PTOR 0xba (loop top);
  i=0 0xc2; loop body 0xc8–0xd4; 0xd6 b.n 0xba; literals 0xd8–0x110 (SET0 literal 0xe0 reused by the UART block).
Learned:
  - SET write → TARGET = old | bits — 2nd miss (1e.3b). ROM-handed value at main — 5th miss. Top of Phase 1 self-test.
    AHBCLKCTRL0 = 0x7FF (ROM) | 0x820000 (LED) | 0x4000 (PORT1) = 0x008247FF; AHBCLKCTRL1 = 0x20000000 | 0x8000.
  - Size: large immediate = ldr+mov.w+str (8 B); value 0–255 = ldr+movs+str (6 B); identical literals are shared; pool alignment pad.
    +96 B = 6×8 + 3×6 + 8×4 − 2 (pad present in 1d.4, gone now).
  - Every prediction needs a reason: 6 correct values scored ½ (−3).
  - PRESETCTRL CLR writes are no-ops today (already 0): their effect can't be seen (cf. 1e.3d).
  - Clear stale IDE breakpoints before a new session (Breakpoints view → Remove All).

### 1e.4a PSELID → UART (paused before composition) — session 6, 2026-10-22
Task issued: user composes the PERSEL value for UART (binary), the full line set {unsigned int}0x500B4FF8 = 0x________,
  and one sentence on read-only fields + LOCK. No prediction or run yet.
Facts (RM 50.2.6.1.3 PSELID, offset FF8h; FC4 S base 0x500B_4000): ID 31:12 RO; I2CPRESENT 6 / SPIPRESENT 5 / UARTPRESENT 4 RO;
  LOCK 3 (locks PERSEL until reset); PERSEL 2:0. RM diagram reset = 0x0010_3070. PERSEL encodings on the next RM page (user to look up).

Session 6 tutor corrections: none of substance. (User's "pad P1_8 wired to MCU-Link TX should be RX" was checked: TX is correct —
  UART crossover, net MCU_UART_RX named from the MCU's view; log 1e.1 sheet 9 "MCU_UART_RX ↔ MCU_LINK_TX".)

## Session 7 (2026-10-23 / 2026-10-25)

### Session-7 intake notes
- learning_log.md: all session 6 blocks present but TWICE: ### copies (1e.3c–1e.3e, no "## Session 6" header) and a flattened
  copy (1e.3c–1e.4a + corrections). 1e.4a + session-6 corrections exist only flattened; flattened copy has extra lines.
  → Housekeeping (5): delete both copies, paste session6_log_blocks.md in their place. (1)–(4) still pending.
- Source files identical to end of session 6 (1e.3e image in flash). No source file changed in session 7 (all 1e.4 work is GDB only).

### 1e.4a PSELID → UART mode (GDB write, halted at bp *0xba) — session 7, 2026-10-23
Composition (user, tutor-checked): PERSEL 001b = UART (RM 50.2.6.1.3 p.1723); LOCK 0 (1 = PERSEL frozen until reset, p.1722,
  cf. PCR LK); ID/I2CPRESENT/SPIPRESENT/UARTPRESENT R-only (empty W row p.1722) → write 0.
  First form 0x00103071 copied the reset diagram into RO fields (works, bad habit) → chose 0x00000001.
  GDB address first written with RM 'h' suffix (0x500B4FF8h → syntax error) → fixed.
Write: set {unsigned int}0x500B4FF8 = 0x00000001
Predictions LOCKED (16:24). Score 1.5/2.
  P1 before 0x00103070 → ½ (value ✅; reason = RM reset value only — weak point, 6th time;
     correct reason: no line of our code writes PSELID, ROM did not leave FC4 in a mode)
  P2 after 0x00103071 → ✅ (PERSEL RW reads back)
Process: first print/x $pc (at main) not pasted; reads accepted (pc 0xba printed before and after).
Result: pc 0xba; AHBCLKCTRL1 0x20008000 (FC4 bus clock on); PSELID 0x500B_4FF8 = 0x00103070 → 0x00103071.
PASS (register read-back, value changed).
Learned:
  - RO fields ignore writes: wrote 0x1, ID 0x00103 and PRESENT 111b unchanged → write only the fields you mean.
  - FC4 supports I2C, SPI and UART (bits 6:4 = 111b). PERSEL 000b at loop top: no mode before our write (ROM changed
    FCCLKSEL4/FROHFDIV but not PSELID; normal boot, inference).
  - RM 'h' suffix is notation; GDB/C need 0x prefix only.
  - Reset value ≠ reason: name what did or didn't touch the register before the halt point.
  - GDB-only for now: redo the PSELID write after every reset until 1e.4e puts it in C.

### 1e.4b LPUART header decision + register map (docs only) — session 7, 2026-10-23
Decision: option A (own prefixed macros, values from the RM) for all LPUART registers in Phase 1; CMSIS revisited in Phase 2.
Register map (RM 50.5.5.1 p.1862–1863; LPUART4 base 400B_4000h = LP_FLEXCOMM4 base, same 4 KB block, PSELID at FF8h):
  LPUART4_BAUD 0x500B4010 reset 0x0F000004 RW | LPUART4_STAT 0x500B4014 reset 0x00C00000 RW
  LPUART4_CTRL 0x500B4018 reset 0x00000000 RW | LPUART4_DATA 0x500B401C reset 0x00001000 RW
  (also: VERID 0h R 0x04040007, PARAM 4h R 0x00000303, GLOBAL 8h, PINCFG Ch, FIFO 28h 0x00C00022, DATARO 30h R)
Check (tutor): STAT address first written as 0x500B4010 (= BAUD) → fixed 0x500B4014.
  Q1: "IDAU sets bit 28" corrected: we pick the alias by address (bit 28 = Secure alias, log 0.3); IDAU attributes the region.
  Q2: RM NOTE p.1862: write to an RO REGISTER / read of a WO register can cause a bus error (not measured).
      ≠ 1e.4a: RO FIELDS inside the RW PSELID ignored writes, no error (measured).
Learned:
  - One peripheral block per 4 KB: LPUART registers from 0h, LP_FLEXCOMM PSELID at FF8h of the same block.
  - Check every address against its own offset (copy slip STAT = BAUD address).
  - Never GDB-write VERID/PARAM/DATARO (RO registers).
Not graded (lookup).

### 1e.4c-1 LPUART4 BAUD = 115200 from 48 MHz (GDB write, halted at bp *0xba) — session 7, 2026-10-23
Composition (user, tutor-checked, 3 rounds): OSR code 01111b (ratio 16, RM 50.5.5.6 p.1868–1869), SBR 26 = 0x1A
  (48e6 / (16 × 115200) = 26.04); baud = 48e6 / (16 × 26) = 115,384.6 → +0.16 % (SBR row p.1871).
  All other fields 0 (MAEN1/2, M10, TDMAE/RDMAE/RIDMAE, MATCFG, BOTHEDGE, RESYNCDIS, LBKDIE, RXEDGIE, SBNS = 1 stop bit).
  Value 0x0F00001A = reset 0x0F000004 with SBR 4 → 26.
  Slips: 28-bit binary for the reset value; "12M" typed for 48M; table filled with the reset SBR (4);
  "OSR code is 16" (code is 01111b = 15, ratio = code + 1); hex first written as 0x0F000004, then 0x004 (SBR 4 again).
  Fixed by assembling the hex from the decode table with two 16-bit grids and back-decoding.
Setup: PSELID redone (lost on reset) → 0x00103071.
Predictions LOCKED (22:52), no reasons, no addendum. Score 0.5/2.
  P1 BAUD before 0x00103070 → ❌ (= PSELID value, wrong register; read 0x0F000004)
  P2 BAUD after 0x0F00001A → ½ (value ✅, no reason)
Process: "continue" typed twice; halted at 0xba as required → reads valid.
Result: pc 0x46 (main) → 0xba; PSELID 0x00103071; BAUD 0x500B_4010 = 0x0F000004 → 0x0F00001A.
PASS (register read-back, SBR changed).
Learned:
  - Assemble the hex from your own decode table, never from the reset value; back-decode before sending.
  - OSR field = ratio − 1 (code 01111b → ×16).
  - Keep each predicted value with its own register/address (P1 used PSELID's value).
  - Reset value is a valid prediction only with "nothing wrote it before the halt" (no code line; ROM left FC4 without a mode).
Open: are LPUART registers accessible while PSELID PERSEL = 000b? (untested)

### 1e.4c-2 LPUART4 CTRL = 8N1 + TE (GDB write, halted at bp *0xba) — session 7, 2026-10-24
Composition (user, tutor-checked, 2 rounds): RM 50.5.5.8 p.1879–1885. M (bit 4) = 0 8-bit, M7 (bit 11) = 0, BAUD M10 = 0 → 8 data bits;
  PE (bit 1) = 0 no parity (PT ignored); TE (bit 19) = 1; RE (bit 18) = 0 (TX only in 1e.4); all others 0 → 0x00080000.
  Slips: M7 given as bit 7 (= LOOPS); TE/RE bit numbers missing; RE reason quoted the "turning RE off" behaviour;
  IDLECFG first 011b with no reason → 000b (receiver off). TXDIR acts only in single-wire mode.
  Write order PSELID → BAUD → CTRL (SBR only while TE = RE = 0, p.1871).
Setup: PSELID 0x00103071, BAUD 0x0F00001A redone.
Predictions LOCKED (12:42), no reasons; reasons arrived WITH results → ungraded. Score 1/2.
  P1 CTRL before 0x00000000 → ½ (late reason "reset value" alone)
  P2 CTRL after 0x00080000 → ½ (late reason "IDLECFG bits 8–10" wrong: value sets TE bit 19)
Process: "continue" typed twice (2nd time); halted at 0xba → reads valid.
Result: pc 0x46 → 0xba; CTRL 0x500B_4018 = 0x00000000 → 0x00080000. PASS (read-back, value changed).
Learned:
  - Reasons go in the prediction message or an addendum BEFORE the run; sent with results they don't count.
  - Decode your own written value before giving its reason (0x00080000 = bit 19 TE).
  - Reset value + "nothing wrote it before the halt" = a reason; reset value alone = ½ (7th time).
State left: halted at 0xba, FC4 = UART 115,384.6 baud 8N1, TE on (GDB-only).

### 1e.4d One byte 'a' out through VCOM (GDB, halted at bp *0xba) — session 7, 2026-10-24/25
Paused 2026-10-24 15:12 during composition (board disconnected); resumed 2026-10-25.
Part A: terminal on MCU-Link VCOM COM port, 115200 8N1, no flow control. (COM3)
Composition (user, tutor-checked): DATA 0x500B401C = 0x00000061 ('a' = 0110 0001b in T7:T0); FRETSC 0 (normal character;
  1 = break if T9 = 0 / idle if T9 = 1 instead of T9:T0, p.1887); T9/T8 0 (8-bit mode, 1e.4c); receive-status fields
  (NOISY, PARITYE, RXEMPT, IDLINE, LINBRK) 0, meaningless on writes. First reasons gave read meanings → corrected.
  p.1886 NOTE: DATA reads = receive FIFO, writes = transmit FIFO (two registers, one address).
  p.1886 Function: "A 16-bit or 32-bit write pushes the data written into the FIFO and does not update the value of
  CTRL[R8T9] or CTRL[R9T8]." (user first quoted the NOTE instead)
Clarified: terminal only displays (RE = 0); one GDB 32-bit write sends the whole byte.
Setup: PSELID 0x00103071, BAUD 0x0F00001A, CTRL 0x00080000 (redone after reconnect).
Predictions LOCKED (00:01) + addendum (00:06, before run; first P2 gave DATA's value, not STAT's). Score 2/3.
  P1 STAT before 0x00C00000 (TDRE 1, TC 1) ✅
  P2 STAT after 0x00800000 (TC 0, transmitter active) ❌ read 0x00C00000
  P3 terminal 'a' ✅
Process: first print/x $pc (main) not pasted; reads at pc 0xba (printed before and after) accepted.
Result: STAT 0x500B_4014 = 0x00C00000 before and after; terminal shows "a".
PASS (terminal + register reads). FIRST UART OUTPUT. End-to-end baud check passed (48 MHz FC4 clock + SBR 26 confirmed).
Learned:
  - One 8N1 character = 10 bits ≈ 87 µs at 115,384 baud; a GDB read takes ms (inference) → TC = 0 window invisible to GDB.
  - STAT before = after does not mean "no transmission" — the terminal is the evidence (cf. 1e.3d).
  - To observe TDRE/TC changing, the CPU must poll them (1e.4e).
  - Predictions need the asked register's value.

### 1e.4e-1 UART init + polled putc in C (issued, not started) — session 7, 2026-10-25
Task issued: user composes (1) macros PSELID/BAUD/CTRL/STAT/DATA (option A, Secure addresses), (2) three init lines in order
  PSELID 0x00000001 → BAUD 0x0F00001A → CTRL 0x00080000 after the pin mux, with a comment on why BAUD precedes CTRL,
  (3) static void uart4_putc(char c): wait while STAT bit 23 TDRE = 0, then write DATA, (4) uart4_putc('a') before for(;;),
  (5) one sentence: why wait on TDRE, not TC (RM p.1874–1875). Tutor checks before build.

Session 7 tutor corrections: none of substance.
Session 7 scores: 1e.4a 1.5/2 · 1e.4b docs · 1e.4c-1 0.5/2 · 1e.4c-2 1/2 · 1e.4d 2/3.
Weak points this session: reset value alone as reason (6th, 7th time); no reasons (1e.4c-1, 1e.4c-2);
  reasons sent with results; reset-value bits copied into composed hex (1e.4a, 1e.4c-1); predicted another register's value
  (1e.4c-1 P1, 1e.4d first P2); "continue" typed twice; first print/x $pc (at main) not pasted (1e.4a, 1e.4d).

### Log housekeeping done (session 7, 2026-10-25, tutor)
- (1) Session 2/3 flattened copies deleted; 1c and "1d (started)" moved into ### blocks (text unchanged, only line breaks added);
  "## Session 2" / "## Session 3" headers added. 1b.4c given a ### heading. Both 1a.6 records kept (first one marked as superseded).
- (2) 1d.3/1d.4 blocks replaced with the session4_log_blocks.md versions (with its "## Session 4" header).
- (3) Older session-5 copy (1e.1–1e.3b at the end of the session-4 section) deleted; "## Session 5" section kept.
- (5) Session 6 ### copies + flattened copy deleted; session6_log_blocks.md pasted in their place.
- (6) Session 7 duplicate (### + flattened) replaced with session7_log_blocks.md; COM3 filled in; "State left" and weak-point lines kept.
- Intake notes from sessions 4–7 that list these items as pending are kept as history.

## Session 8 (2026-10-25 / 2026-10-26)

### Session-8 intake notes
- learning_log.md attached after the block files: sessions 4–7 identical line-for-line to session4–7_log_blocks.md
  (session 7 + documented additions: 1e.4d "State left", COM3, weak-points line). Duplicates only intended
  (1a.6 superseded record; 1e.4a session-6 paused + session-7 run). Cosmetic: no "## Session 1" header; 1a.5c before 1a.5b.
- Source files at session start = end of session 6 (1e.3e image).

### 1e.4e-1 UART init + polled putc in C — session 8, 2026-10-25/26
Composition (user, tutor-checked, 6 rounds):
  Macros: LP_FLEXCOMM4_PSELID 0x500B4FF8 (renamed from LPUART4_PSELID: PSELID belongs to LP_FLEXCOMM, RM 50.2.6.1.3),
    LPUART4_BAUD 0x500B4010, _STAT 0x500B4014, _CTRL 0x500B4018, _DATA 0x500B401C; LPUART4_STAT_TDRE (1u << 23).
  Init after PCR9: PSELID = 1u<<0; BAUD = bits 1,3,4,24–27 (= 0x0F00001A); CTRL = 1u<<19; then uart4_putc('a') before for(;;).
  Comment: "RM 50.5.5.6 p.1871: BAUD[SBR12:SBR0] may only be changed while both CTRL[RE] and CTRL[TE] are 0 —
    so program BAUD before enabling CTRL". First drafts added unverified claims (TE starts baud clock, preamble at reset
    baud, M10/SBNS same rule) and a hedged consequence → removed.
  uart4_putc: while ((REG32(STAT) & TDRE) == 0u) {} ; REG32(DATA) = (uint32_t)(unsigned char)c;
  BUG caught before build: while (STAT & TDRE == 0u) → == binds tighter than & → STAT & ((1u<<23)==0) = STAT & 0 = 0
    → loop never runs, DATA written without waiting. First "fix" parenthesised the comparison (same meaning). Q1–Q3 answered
    correctly. Tutor note (inference): the volatile STAT read is still performed once, it just doesn't gate.
    Saved file still had the old loop at the pre-prediction check → fixed.
  TDRE vs TC (RM p.1874–1875): TDRE = 1 as soon as the buffer can take the next character while the current one shifts out
    ("updated at the start of each transmitted character") → back-to-back; TC = 1 only when buffer empty AND nothing is being
    transmitted (line idle). Tutor correction of user claim: waiting on TC adds an idle gap of the CPU's reaction time
    (< 1 µs at 48 MHz), not "a full character time".
Predictions LOCKED (2026-10-26 09:19) + P2 addendum (09:29, before run step 5). Score 1.5/3.
  P1a 0 errors / 0 warnings → ½ (no reason)
  P1b FLASH 474 B (+106) → ❌ 464 B (+96)
  P2 "a" once (0x61), then silence; only call is in main, loop has no putc → ✅
Result: build 0/0; FLASH 368 → 464 B, RAMB 8 B; size text 460 data 4 bss 4.
  objdump: uart4_putc 0x40–0x73 (push {r7}; sub sp,#12; mov r3,r0; strb r3,[r7,#7]; poll 0x4c–0x56: ldr STAT addr,
    ldr [r3], and.w #0x800000, cmp #0, beq; ldr DATA addr; ldrb; str; adds r7,#12; mov sp,r7; ldr.w r7,[sp],#4; bx lr;
    3 nop; literals 0x500B4014, 0x500B401C). main 0x74; first C line 0x7a; PSELID 0xee (ldr+movs+str); BAUD 0xf4
    (ldr addr + ldr value literal 0x0F00001A + str); CTRL 0xfa (ldr + mov.w #0x80000 + str); movs r0,#97 + bl 0x40 @0x102;
    PTOR loop top 0x108; b.n 0x108 @0x124; pad nop 0x126; literals 0x128–0x170.
  Size: +96 = init 36 (6+4, 6+8, 8+4) + call 6 + uart4_putc 52 (44 code incl. nops + 8 lit) + 2 pad.
  Run: print/x $pc = 0x7a (stop at main). delete; continue → terminal "a", LED 16 ON flashes / 10 s.
    Terminate, RESET button, no debugger → terminal "a", LED 16 / 10 s.
PASS (terminal + objdump + build output). First UART output from our own firmware; survives reset without GDB.
Learned:
  - Size rules extended: ldr-literal = 2 B (narrow); constant not encodable as a modified immediate → 2nd literal
    (ldr 2 B + 4 B), not movw/movt at -O0; 0x0008_0000 and 0x0080_0000 ARE modified immediates (8-bit value shifted);
    leaf function: push {r7} / bx lr (no lr save); char arg spilled with strb; -O0 inserts nops.
  - Never guess encodings: use the logged rules or objdump (cf. 1d.4 cycle guesses).
  - C precedence: == and != bind tighter than & → always write ((x & MASK) == 0).
  - A rule comment = RM statement + source; no unverified consequences.
  - Prefix a register macro with the block that owns it (PSELID → LP_FLEXCOMM4, not LPUART4).
  - New addresses: uart4_putc 0x40, main 0x74, stop-at-main 0x7a, loop top 0x108 (old 0x46/0xba invalid).
  - No GDB-only state left: PSELID/BAUD/CTRL now in C.
Process: "continue" typed twice (3rd time). print/x $pc at main pasted ✅.
Closed: firmware alone brings up the UART after reset (no debugger).

### 1e.4e-2 uart4_puts("Hello\r\n") — session 8, 2026-10-26
Composition (user, tutor-checked, 2 rounds): static void uart4_puts(const char *s){ while (*s != '\0'){ uart4_putc(*s); s++; } }
  defined after uart4_putc (C99+: no implicit declaration; GCC 14 = error); main: uart4_puts("Hello\r\n") replaces
  uart4_putc('a') (commented-out line deleted). CR 0x0D = column 0, LF 0x0A = next line; LF alone → staircase,
  CR alone → overwrite (tutor note, inference: some terminals offer implicit CR on LF). "Hello\r\n" = 8 B stored
  (7 + '\0'), 7 B / 70 bit times on the wire.
Predictions LOCKED (10:20). Score 2/3.
  P1a 0 errors / 0 warnings (reasons per warning class) → ✅
  P1b FLASH 516 B → ❌ 520 B
  P2 "Hello", cursor column 0 of next line, once → ✅
Result: build 0/0; FLASH 464 → 520 B, RAMB 8 B; size text 460 → 516, data 4, bss 4 (FLASH = text + data).
  objdump: uart4_puts 0x1d0–0x1fb (44 B: push {r7,lr}; sub sp,#8; add r7,sp,#0; str r0,[r7,#4]; b.n cond;
    body ldr/ldrb/mov r0/bl 0x40/ldr/adds/str; cond ldr/ldrb/cmp #0/bne; nop; nop; adds r7,#8; mov sp,r7; pop {r7,pc}).
  main: 0x102 ldr r0,[pc] (literal 0x16c = 0x000001FC) + 0x104 bl 0x1d0 (was movs r0,#97 + bl 0x40 → +0 code, +4 literal).
  String at 0x1fc: 48 65 6c 6c 6f 0d 0a 00 (.rodata after .text, per .ld). Stop-at-main 0x7a, loop top 0x108 unchanged.
  Reset_Handler literals (-s dump) 0x1b4–0x1c8: 0xE000ED88 (CPACR), 0x204 (data_load), 0x20008000, 0x20008004,
    0x20008004, 0x20008008. Default_Handler 0x1cc (b .) + nop pad 0x1ce.
  Size: +56 = uart4_puts 44 + literal 4 + string 8 + 0 pad. (Predicted 38 + 6 + 8.)
  Run: print/x $pc = 0x7a; delete; continue (typed twice, 4th time) → terminal "aHello", LED 16/10 s.
    Suspend → "Suspension Timeout"; Terminate no effect → board unplugged/replugged (cold boot, no debugger)
    → terminal "Hello", cursor under 'H' on the next line, LED 16/10 s.
PASS (terminal + objdump + build).
Learned:
  - -O0 epilogue template: [nop…] adds r7,#frame; mov sp,r7; pop/ldr.w … — reuse patterns already seen in objdump.
  - Call-site change ldr-literal vs movs: both 2 B → only the literal is new.
  - .rodata strings land after .text (our .ld order); code reaches them through a literal-pool address.
  - FLASH Used = text + data (the .data initial values are stored in flash).
Open (inference): 'a' before "Hello" in the debug run = old 1e.4e-1 image ran during probe connect/reset before
  reflash; step-5 terminal clear unconfirmed.
Process: Suspension Timeout after double "continue" (cause unknown, inference). Recovery: GDB "interrupt" →
  Terminate → unplug as last resort; then Debug view → Remove All Terminated before next launch.
1e (polled UART TX) COMPLETE.

### Phase 1 self-test (session 8, 2026-10-26) — paper, open-book, no hardware. Score 3.75/5
Q1 (stop-at-main 0x7a): (a) CTRL 0x00000000 ½ — value ✅; reason covered Reset_Handler/main but not the boot ROM
     (needed: ROM left FC4 without a mode, PERSEL 000b 1e.4a; CTRL read 0 at loop top 1e.4c-2).
   (b) FCCLKSEL4 0x00000007 ❌ — log 1e.2b: 0x00000003 at main (changed before main; RM reset 111b). 8th ROM-handed miss.
Q2 (first hit 0x108): (a) AHBCLKCTRL1 0x00008000 ❌ — 0x20008000 (1e.3a: 0x20000000 at main, reserved bit 29;
     | SET1 bit 15, 1e.3e). Method old | bits ✅, old = RM reset instead of value at main. 9th ROM-handed miss.
   (b) AHBCLKCTRLSET1 0x00000000 ✅ (SET/CLR registers read 0, 1d.2f/1e.3b).
Q3 (a) Secure; bit 28 = alias, state from reset/attribution (SAU off → all Secure) ✅
   (b) vector LSB → EPSR.T; BL never changes state (only BX/BLX use the LSB); even entry → UFSR.INVSTATE,
       escalated to HardFault FORCED with UsageFault disabled (1c) ✅
Q4 LMA 0x0000_0204, VMA 0x2000_8000, g_zero 0x2000_8004 / 0 flash bytes ✅ — confirmed by the -s dump:
   Reset_Handler literals 0x1b8–0x1c8 = 0x204, 0x20008000, 0x20008004, 0x20008004, 0x20008008; FLASH 520 = text 516 + data 4.
Q5 (a) UFSR.INVSTATE, CFSR bit 17 ✅  (b) no FP instruction → FPCA 0 → EXC_RETURN 0xFFFFFFF9, 8-word frame, bit 4 FType 0→1 ✅
   (rerun not done; matches 1b.4a, inference).
Learned: before predicting any value at a breakpoint, check the log's "at main" value — the boot ROM runs before
   Reset_Handler. A reset-value reason must cover ROM + our code. Weak point stays TOP for Phase 2.

HW check of Q1/Q2 (2026-10-26): pc 0x7a: CTRL 0x500B4018 = 0x00000000; FCCLKSEL4 0x500002C0 = 0x00000003.
  bp 0x108 (pc 0x108): AHBCLKCTRL1 0x50000204 = 0x20008000; AHBCLKCTRLSET1 0x50000224 = 0x00000000.
  All four = log values (1e.2b, 1e.3e, 1e.4c-2, 1d.2f). Self-test 3.75/5 confirmed on hardware.
Open: GDB console shows "continue" twice (first with a leading space) with one "Continuing." — echo by the IDE
  console or typed twice? (user to confirm; if echo → tutor correction to the 1e.4c–1e.4e process notes)
PHASE 1 COMPLETE (2026-10-26).

### Phase 2 started — 2.0 decision issued (session 8, 2026-10-26)
Options for SCB/NVIC/SysTick/DWT register names: A own macros; B CMSIS core_cm33.h names only (needs config defines,
  e.g. __NVIC_PRIO_BITS 3; still no SDK drivers/startup); C hybrid — own macros 2.0–2.3, switch to CMSIS from 2.4
  (tutor recommendation: addresses teach most in 2.1–2.3; Phase 6 FreeRTOS port uses CMSIS names). User decision
  pending. Proposed Phase 2 steps: 2.0 decision · 2.1 GDB read-only audit at main (VTOR, AIRCR.PRIGROUP, SHPR1–3,
  ICSR, SysTick CTRL; ROM-handed re-test) · 2.2 IPR 0xFF → 0xE0 + Phase 0 Q5 re-test (0xA0) · 2.3 SysTick polled
  (COUNTFLAG) vs CYCCNT · 2.4 SysTick interrupt handler blinks LED · 2.5 NVIC IRQ pended by software (ISPR),
  priorities/preemption · 2.6 tail-chaining in cycles.

### Session 8 tutor corrections and summary
Session 8 tutor corrections: none of substance so far. PENDING: in every paste "continue" appears twice (first with a
  leading space) followed by ONE "Continuing.", while all other commands appear once → possibly an IDE console echo.
  If the user confirms he typed it once, log a tutor correction: the "continue typed twice" process notes in 1e.4c-1,
  1e.4c-2, 1e.4e-1, 1e.4e-2 were wrong; drop that weak point. Session 8 scores: 1e.4e-1 1.5/3 · 1e.4e-2 2/3 · Phase 1
  self-test 3.75/5. Weak points this session: ROM-handed value (8th, 9th: FCCLKSEL4, AHBCLKCTRL1 bit 29); guessed
  instruction encodings (ldr-literal as 4 B, movw/movt, mask literal, non-leaf prologue, -O0 epilogue); C precedence
  (& vs ==); reason missing on a build-result row (1e.4e-1 P1a); comment claims beyond the RM. Strengths: Q3–Q5 of the
  self-test full marks; 1e.4e-2 uart4_puts body counted instruction-exact; precedence bug found and explained on
  paper; P2s fully right twice.

## Session 9 (2026-10-26)

### Session-9 intake notes
- learning_log.md: session 8 appears TWICE — lines 826–932 (formatted) and 934–960 (flattened duplicate).
  Second copy only adds: 1e.4e-2 Reset_Handler literals 0x1b4–0x1c8 (CPACR, 0x204, 0x20008000, 0x20008004,
  0x20008004, 0x20008008) + Default_Handler 0x1cc / pad 0x1ce; blocks "Phase 2 started" and "Session 8 tutor
  corrections". Fix: merge those into the formatted copy, delete 934–960. Nothing missing.
  DONE (tutor, 13:30): merged, flattened copy deleted, stale "HW check of Q1/Q2: pending." line removed.
- Open question closed: "continue" shown twice = typed twice (user confirmed). No tutor correction; process
  notes 1e.4c-1…1e.4e-2 stand. Weak point stays: type continue ONCE. Inference (untested): a 2nd continue while
  running may be linked to the 1e.4e-2 Suspension Timeout.

### 2.0 register-name decision — A vs C explained (session 9)
A = own macros through Phase 2 (addresses/bits composed from DDI0553; NVIC index math + byte-wide IPR by hand).
C = own macros 2.0–2.3, CMSIS core_cm33.h names from 2.4 (needs IRQn_Type + config defines or device header;
  sub-decisions: names only vs header functions; peripherals stay own macros).
Tutor correction (session 8 rationale): "Phase 6 FreeRTOS port uses CMSIS names" — wrong as stated; port.c uses
  its own raw-address macros (e.g. portNVIC_SYSTICK_CTRL_REG 0xE000E010, tutor knowledge, verify in Phase 6);
  CMSIS ties are only __NVIC_PRIO_BITS → configPRIO_BITS and handler-name mapping. Recommendation C kept, reason
  restated: CMSIS names = the common reading vocabulary after 2.3.
User decision: pending.

### 2.0 decision — tutor recommendation revised (session 9)
Tutor recommendation changed C → A after user restated the objective (learn what happens behind the scenes).
Reason: C hides addresses, NVIC index math (n/32, n%32) and IPR byte access from 2.4 on.
Plan under A: own macros named after DDI0553 register names with block prefix (SCB_VTOR, SCB_AIRCR, SCB_SHPR3,
  SCB_ICSR, SYST_CSR/RVR/CVR, NVIC_ISER0, NVIC_IPR0); REG8 macro for byte-wide IPR (2.2);
  end of Phase 2: read-only mapping exercise core_cm33.h names ↔ own macros (header not included in the build).
DDI0553 B.z = Armv8-M Architecture Reference Manual (architecture: exception model, SCB/NVIC/SysTick/SAU/MPU/DWT
  registers). TRM 100230 = Cortex-M33 implementation. NXP RM = chip outside the PPB. To be attached for 2.1.
User decision: pending confirmation.
User decision: A (2026-10-26 12:56). 2.0 CLOSED. Bench Map v32.

### 2.1 Core-register audit at main (GDB read-only, stop-at-main pc 0x7a) — session 9, 2026-10-26
Registers (DDI0553 B.z D1.2): VTOR 0xE000ED08 (D1.2.272 p.1902), AIRCR 0xE000ED0C (D1.2.3 p.1458), SHPR1 0xE000ED18
  (D1.2.234 p.1844), SHPR2 0xE000ED1C (D1.2.235 p.1846), SHPR3 0xE000ED20 (D1.2.236 p.1847), ICSR 0xE000ED04
  (D1.2.126 p.1675), SYST_CSR 0xE000E010 (D1.2.241 p.1854). PDF page = printed page in DDI0553.
Paper prep: field-reset table from DDI0553 checked — misreads: PRIS, PRIGROUP, DIT read as IMPLEMENTATION DEFINED
  (they reset to zero; only writability / WI behaviour is IMP DEF); VECTKEYSTAT "reads as 0xFA05" (not a reset value);
  SYSRESETREQ is RW (not WO). Lesson: read the field to its "resets to …" line.
Predictions LOCKED (18:57). Score 6/7.
  R1 VTOR = 0x00000000 ✅ (log 1a.5c + no writes; deeper: TRM VTOR row — VTOR_S[31:7] from INITSVTOR)
  R2 AIRCR = 0xFA050000 ✅ (PRIGROUP 0 → group [7:1], sub [0]; 3 prio bits → all preemption)
  R3 SHPR1 = 0 ✅   R4 SHPR2 = 0 ✅   R5 SHPR3 = 0 ✅
  R6 ICSR = 0x00000000 ✅ (VECTACTIVE 0 = Thread; a debug halt is not an exception)
  R7 SYST_CSR = 0x00000004 ❌ → 0x00000000: CLKSOURCE 0 = external reference clock. Chip has one: SYSTICKCLKSEL0
     0x5000_0260 (RM 14.4.1.18 p.277), Fig 72 RM 24.3.7 p.765; CPU0STCKCAL NOREF reset 0 = reference clock provided
     (RM 14.4.1.3 p.247). Quoted "External clock is not available in this device" NOT in RM Rev.4 (full-text search).
Run: print/x $pc = 0x7a before and after reads; no continue; terminated.
Weak point re-test (ROM-handed value): PASSED — log "at main" values (1a.5c) used; reasons covered ROM/RH/main/debugger.

### 2.2a NVIC_IPR9 PRI_N3 ← 0xFF (GDB, stop-at-main pc 0x7a) — session 9, 2026-10-26
Composition (user, tutor-checked, 2 rounds): LP_FLEXCOMM4 vector 55, IRQ 39 (RM 3.3.3 Table 15 p.33; IPR reg 9 ✓);
  39 = 4×9 + 3 → n 9, m 3; IPR9 0xE000E424 (DDI0553 D1.2.185 p.1769: 0xE000E400 + 4n); PRI_N3 byte 0xE000E427,
  bits 31:24. Fixes: duplicated "x/1wx"; "set {unsigned int}0xE000E427" = 4-byte unaligned store spilling into IPR10
  → {unsigned char} (type in braces = access size).
Predictions LOCKED (23:25). Score 2.5/3.
  P1 IPR9 before = 0x00000000 ½ — value ✅; reason said main's LED/UART writes run before 0x7a (wrong: 0x74–0x79 =
     prologue, 0x7a = first C line; those writes come after the halt).
  P2 byte after 0xFF = 0xE0 ✅ (3 implemented bits [7:5], [4:0] RAZ/WI)
  P3 IPR9 after = 0xE0000000 ✅
Result: pc 0x7a before/after; 0x00000000 → byte 0xe0 → word 0xe0000000. Terminated (GDB-only write gone).
Learned: __NVIC_PRIO_BITS = 3 measured on hardware (RM 3.3.1 confirmed). GDB {type} sets the access width.
  At stop-at-main 0x7a nothing in main has executed except the prologue.

### 2.2b Priority level 5 → IPR9 PRI_N3 (GDB, stop-at-main pc 0x7a) — session 9, 2026-10-27 — Phase 0 Q5 re-test
Composition (user, tutor-checked, 1 round): level 5 = 0b101 → bits [7:5], [4:0] = 0 (RAZ/WI, 2.2a) → 0b1010_0000 =
  0xA0; back-decode (0xA0 >> 5) & 7 = 5. Commands: set {unsigned char}0xE000E427 = 0xA0; x/1bx; x/1wx 0xE000E424.
Predictions LOCKED (11:44). Score 2/2.
  P1 byte = 0xA0 ✅   P2 IPR9 = 0xA0000000 ✅
Result: pc 0x7a before/after; IPR9 before 0x00000000 (extra read); byte 0xa0; word 0xa0000000. Terminated.
Note: reasons hedged ("not normally", "not expected") — cite measured evidence (2.2a: IPR9 0 at 0x7a, same image).
PHASE 0 Q5 RE-TEST PASSED: priority level L is written as L << (8 − __NVIC_PRIO_BITS) = L << 5; level 5 = 0xA0.

### 2.3a SysTick clock path + counter registers at main (GDB read-only, pc 0x7a) — session 9, 2026-10-27
Predictions LOCKED (12:14). Score 1/4 (S4/S5 "no prediction" → ungraded).
  S1 SYSTICKCLKSEL0 0x50000260 = 0x00000007 ❌ → 0x00000000 (SEL 000 = SYSTICKCLKDIV0 output; RM 14.4.1.18 p.277,
     reset 111b none) — changed before main. Cited "RM Table 64" = pinmux table (wrong source).
  S2 SYSTICKCLKDIV0 0x50000300 = 0x40000000 ❌ → 0x00000000 (HALT 0, DIV 0 → running ÷1; RM reset HALT 1)
     — changed before main.
  S3 CPU0STCKCAL 0x50000038 = 0x00000000 ½ — value ✅; cited "RM Table 41" = flash IFR command table; right source
     RM 14.4.1.3 p.247.
  S4 SYST_RVR 0xE000E014 = 0x00FFFFFF (ungraded; DDI0553 D1.2.243 UNKNOWN reset)
  S5 SYST_CVR 0xE000E018 = 0x00000000 (ungraded; D1.2.242 UNKNOWN reset)
  S6 SYST_CALIB 0xE000E01C = 0x00000000 ½ — value + mapping (S3[25]→NOREF[31], [24]→SKEW[30], [23:0]→TENMS) ✅;
     cited "RM Table 572" not found in RM Rev.4. NOREF 0 = reference clock provided; TENMS 0 = calibration not
     known (D1.2.240 p.1853).
Weak points: ROM-handed value — 10th/11th miss (SYSCON clock select/divider changed before main, same pattern as
  FCCLKSEL4/FROHFDIV 1e.2b). NEW TOP: cited sources must exist in the attached docs (2.1 CLKSOURCE quote; 2.3a
  Tables 41/64/572) → unopened source = ½ max.
Findings: SysTick reference clock live at main = main_clk ÷1 via SYSTICKCLKSEL0 000 (Fig 72, RM 24.3.7 p.765).
  RM Table 205 p.760 "Maximum clock speed of modules in run modes": System tick clock OD 25 / SD 16 / MD 8 MHz →
  48 MHz ÷1 at main exceeds every mode (voltage mode unknown).
Open (inference): ROM used SysTick (RVR max, CVR 0, disabled)? ROM vs debugger connect: test by UART dump after cold
  power-on without debugger.

### 2.3b SysTick polled (COUNTFLAG), processor clock, 1 ms — session 9, 2026-10-27
Composition (user, tutor-checked, 5 rounds): clock P (CLKSOURCE 1; 48 MHz log 1e.2a; avoids R-path unknowns:
  voltage mode, Table 205 limit). Macros SYST_CSR 0xE000E010u / RVR 0xE000E014u / CVR 0xE000E018u /
  SYST_CSR_COUNTFLAG (1u<<16) with DDI0553 refs. RELOAD = f/1000 − 1 = 47,999 (0xBB7F) from DDI0553 B11.1 IVHDT
  (p.290: period = RELOAD+1). CSR = (1u<<2)|(1u<<0) = 0x5. Order per IPPGV: RVR, CVR, CSR; then two waits
  ((CSR & COUNTFLAG) == 0u). Placed in main after LPUART CTRL, before uart4_puts.
  Fixes: first draft f = 16 MHz (a limit, not our clock); block first placed inside uart4_putc (would run per
  character) → moved; COUNTFLAG "read-only" unsourced (p.1855: cleared by a software read as 1 or any SYST_CVR
  write); read vs write meaning mixed in back-decode.
  Side facts (B11.1): two SysTicks with Main+Security ext (RXPCW); SysTick stops in Debug state (RQSKV).
Predictions LOCKED (18:44). Score 1/4.
  P1 0 err / 0 warn ½ (no reason)
  P2 FLASH 596 B ❌ → 580 B (+60 = RVR 8 [ldr + movw + str] + CVR 6 + CSR 6 + 2 waits × 14 [nop, ldr, ldr,
     and.w #0x10000, cmp, beq] + 3 literals 12). Mask is a modified immediate (no literal); no pad needed.
  P3 CYCCNT Δ 47,998 ❌ → 48,005 (0x0000BD4D @0x124 → 0x000178D2 @0x132). Δ = 48,000 period + difference of
     flag-detection phase within the poll loop (both exits are the same not-taken beq). Exact value not derivable
     without the measured poll-iteration cost (unmeasured; inference ~6–10 cycles).
  P4 "Hello" ✅ + LED 15/10 s ❌ (log 1d.4: 15 cycles/iteration → 16/10 s; "~16 cycles" was guessed) → ½
Result: build 0/0; FLASH 580 B, RAMB 8 B; text 576 data 4 bss 4. objdump main: SysTick writes 0x102–0x115,
  wait 1 0x116–0x123, wait 2 0x124–0x131, ldr r0 string + bl uart4_puts 0x132/0x134, LED loop top (PTOR) 0x138,
  b.n 0x138 @0x154, pad 0x156, literals 0x158–0x1b0. uart4_puts 0x20c, string 0x238. Stop-at-main 0x7a.
  Run: pc 0x7a; bp 0x124 / 0x132 (HW); terminal "Hello", LED 16/10 s; RESET button (warm, no debugger) → same.
PASS. SysTick period = 48,000 core cycles = 1 ms at 48 MHz (confirms 1e.2a independently).
Tutor correction (size rule, session 8): a constant ≤ 0xFFFF that is not a modified immediate → movw (4 B) at -O0;
  only wider constants (e.g. 0x0F00_001A) come from a literal.
Process: step 8 asked for unplug (cold); RESET used (warm) — accepted. "continue" still shown twice in every paste
  after the instruction to type it once → question re-opened (if typed once → IDE echo → tutor correction to the
  1e.4c–1e.4e and session-9 "typed twice" notes, drop the weak point).

### Session 9 summary (2026-10-26 / 2026-10-27)
Scores: 2.1 6/7 · 2.2a 2.5/3 · 2.2b 2/2 (Phase 0 Q5 passed) · 2.3a 1/4 · 2.3b 1/4.
Tutor corrections: (1) session-8 2.0 rationale "FreeRTOS port uses CMSIS names" wrong (port.c uses raw-address
  macros; verify Phase 6); recommendation changed C → A. (2) Size rule: 16-bit constants → movw at -O0.
  (3) Tutor said "PDF pages" for DDI0553 — PDF page = printed page there, so no harm.
Weak points this session: fabricated/unopened citations (NEW TOP: 2.1 quote, 2.3a Tables 41/64/572); ROM-handed
  value (10th, 11th: SYSTICKCLKSEL0, SYSTICKCLKDIV0 — but PASSED in 2.1 where log values existed); "IMPLEMENTATION
  DEFINED" read as the reset value when it only covers writability; hedged reasons instead of measured evidence;
  guessed numbers (LED 16 cycles/iteration vs logged 15; 596 B size); polling exit modelled as a fixed branch cost;
  reason missing on build row (P1 again); read vs write meaning; what has executed at stop-at-main (prologue only).
Strengths: 2.2 composition (IRQ → n, m, byte address) right first time; Q5 re-test passed; RELOAD derivation from
  IVHDT; predicted movw for 47999; placement bug fixed when shown; saved file sent before build.

## Session 10 (2026-10-27 / 2026-10-28)

### Session-10 intake notes
- learning_log.md: session 9 present once (955–1091); matches the session-10 prompt. session9_log_blocks.md
  not attached → no cross-check needed.
- Prompt correction: study guide Part 2 = FreeRTOS. Exceptions are G1.6–G1.11 ("Part 1 continued:
  Exceptions": G1.6 exceptions/NVIC, G1.7 priorities/masking, G1.8 entry/exit).
- Guide discrepancy: G1.7 "Reset (−3)" vs DDI0553 B3.9 RCMTC p.80: Reset −4 (−3 = Secure HardFault when
  AIRCR.BFHFNMINS = 1). Guide fix: pending user decision.
- Open question CLOSED: "continue" shown twice in GDB pastes. User typed it ONCE in 2.3b; the paste still showed
  two → IDE echo, not a double keystroke.
  Tutor correction: session-9 intake note "typed twice (user confirmed)" and the 1e.4c-1…1e.4e-2 process notes
  that counted a double continue are withdrawn; weak point "type continue ONCE" dropped. The inference that a 2nd
  continue caused the 1e.4e-2 Suspension Timeout loses its basis → Suspension Timeout cause: unknown.
- Bench Map v38.

### 2.4 SysTick interrupt — composition issued (session 10, 2026-10-27)
Sources checked this session: B3.9 RCMTC p.80 (SysTick = exception 15); B3.30 RWPRT p.141 (word offset =
  exception number); D1.2.241 p.1855 (TICKINT bit 1: count to 0 → SysTick pending; resets to 0 on Warm reset);
  B11.1 IVDJQ p.291; D1.2.236 p.1847 (SHPR3; word/halfword/byte accessible if Main Extension — TRM §1.2: M33
  implements Armv8-M with the Main Extension); D1.2.126 p.1675 (ICSR; VECTACTIVE [8:0] text on p.1679, not
  banked, = IPSR exception number); D1.2.142 p.1707 (IPSR [8:0]); B3.5 RZFHH p.74 (IPSR inside XPSR); B3.19
  p.106–113 (frame; figure p.107: State context 8 words R0 R1 R2 R3 R12 LR(R14) ReturnAddress RETPSR,
  Additional state context 10 words, FP context 18, Additional FP context 16; higher addresses at top);
  B3.22 p.118 / D1.2.96 p.1628–1629 (EXC_RETURN: PREFIX 31:24 = 0xFF, 23:7 RES1, S 6, DCRS 5, FType 4
  [0 = extended, 1 = standard], Mode 3 [1 = Thread], SPSEL 2 [0 = MSP], bit 1 RES0, ES 0); D1.2.9 CCR p.1471–1472
  (bit 9 RES1 — "STKALIGN" appears in neither TRM nor DDI0553); D1.2.100 FPCCR p.1633 (0xE000EF34; ASPEN 31,
  LSPEN 30, TS 26, LSPACT 0); Glossary p.2137 (PE = Processing Element).
B3.19 rule analysis (user, tutor-checked): keep RSHNX (baseline) + RBLQS (Secure→Secure Additional state =
  IMP DEF, governs our case; TRM has no DCRS text) · RSGKY (covers FPCA 1 and 0; decides FP section) · RZWQX
  (ASPEN 1 → FPCA set by FP instr; LSPEN 1 → lazy) · RPBVF (realign; CCR bit 9 RES1, log CCR 0x201) · RBKVD
  (RETPSR content) · RQDKQ context only. Skip ITQYR (late arrival), RNXDF (FPCCR.TS bit 26 = 0 in 0xC000_0004).
  Fixes during review: first table skipped FP rules on "code uses no FP" (wrong: .c lines 84–85, log 1b.4b);
  "lines 69–72 of the PDF" is not a citation (rule ID + page); lazy preservation RESERVES space (RSGKY bullet 2);
  SPSEL reason = reset value → use measured MSP (1a.5a).
Tutor correction (session 10, 2.4 composition): tutor said RBLQS/DCRS cannot be settled by any attached
  document for our core → likely "no prediction". Wrong: log 1b.4a (EXC_RETURN decoded, 8-word frame, FPCA 0)
  and 1c (EXC_RETURN + 26-word frame, FPCA 1) are measured Secure→Secure entries on this core. Predictions
  must use them (arguing which differences to 2.4 matter).
C6 review: section word counts miscounted (Additional state, FP — use p.107 figure labels; +1 RPBVF word);
  frame top formula missed main's push → measure $sp at stop-at-main instead; ReturnAddress landmark
  depends on where SysTick can fire (C5: Hello before/after enable). FPCCR 0xE000EF34, LSPACT bit 0 verified.
Composition review notes: drafts contained generic-system values contradicting our log (150 MHz PLL0, RVR
  149,999, GPIOx->PTOR, "often 0x00", "classic armex", a non-attached "Exception Model User Guide" citation).

### 2.4 SysTick interrupt: own C handler in vector slot 15 — session 10, 2026-10-28
Composition (user, tutor-checked, many rounds): C handler (strong SysTick_Handler) overrides .weak +
  .thumb_set SysTick_Handler, Default_Handler in startup_m33.S; slot 15 .word SysTick_Handler. Reason: B3.19
  p.107 State context = AAPCS caller-saved set; G1.8. Thumb bit of the C symbol from -mthumb.
  SYST_CSR = (1u<<2)|(1u<<1)|(1u<<0) = 0x7. PRI_15 byte 0xE000ED23 (D1.2.236 p.1847, byte-accessible with Main
  Extension, TRM §1.2) ← 0x80 = level 4 via REG8 (no functional effect in 2.4). Handler: local static tick (no
  volatile: only the handler touches it), toggle GPIO4_PTOR bit 18 every 500 ticks. main: RVR → CVR → Hello →
  PRI_15 → CSR → empty for(;;); COUNTFLAG waits + busy-wait deleted; FP lines kept (FPCA).
  Saved-file review: 2 lvalue errors (GPIO4_PTOR = …, SYST_CSR = … without REG32), GPIO4->PTOR/LED_PIN from a
  generic draft, leftover waits, PRI_15 after enable, commented-out code → fixed before build.
Predictions LOCKED (17:42). Score 7/9 (P9 ungraded: no single value).
  P1 0/0 ✅
  P2 FLASH 588 ❌ → 584 B. main+pool 320 → 268 B (−52); SysTick_Handler 0x74–0xab 56 B (leaf shape, cmp.w #500
     modified immediate, 2 literals). Reasons used guessed ranges, not the size rules.
  P3 RAMB 12 ✅ (bss 8: g_zero + tick @0x2000_8008)
  P4 10 ON/10 s + "Hello" ✅
  P5 slot 15 = handler|1 ✅ (0x0000_0075, handler 0x74)
  P6 IPSR 0xF ✅ ($xpsr 0x0900_000F)   P7 VECTACTIVE 0xF ✅ (ICSR 0x0000_080F; RETTOBASE 1)
  P8 EXC_RETURN 0xFFFFFFF1 ❌ → 0xFFFF_FFE9 (S1 DCRS1 FType0 Mode1 SPSEL0 ES1) = log 1c. F1 contradicts the
     user's own field rows (FType 0, Mode 1) → back-decode not done; SPSEL reason = reset value (½ pattern).
  P9 ungraded → 26 words (0x2000_FFF0 − 0x2000_FF88 = 0x68)
  P10 LSPACT 1 ✅ (FPCCR 0xC000_001D: ASPEN LSPEN HFRDY THREAD S LSPACT; USER 0)
Result: objdump SysTick_Handler 0x74, main 0xac (stop-at-main 0xb2), loop nop/b.n 0x15a/0x15c, uart4_puts
  0x210, string 0x23c. Build 0/0, FLASH 584, RAMB 12, text 580 data 4 bss 8. sp at main 0x2000_FFF0
  (= 0x2001_0000 − push{r7,lr} 8 − sub #8). Frame @0x2000_FF88: R0 0xA, R1 0x2000_800C, R2 7, R3 0xE000_E010,
  R12 4, LR 0x225 (stale, inside uart4_puts), ReturnAddress 0x15A, RETPSR 0x0910_0000; then 18 words FP space
  reserved, NOT written (stale 0x14F, 0x243, 0x2000_FFE0 from old uart4_puts frames). No Additional state
  context (DCRS 1). SPREALIGN 0. LED 10/10 s, terminal "Hello". PASS.
Closed: stacked RETPSR bit 20 = SFPA (D1.2.221 p.1817), measured 1.
New open (inference): APSR.Q = 1 in 1b.4a, 1c and 2.4 RETPSR/xPSR — no saturating instruction in our code;
  set before main (ROM?).
Learned: lazy preservation = 18-word FP slot reserved at entry, filled only if the handler executes an FP
  instruction (FPCCR.LSPACT 1, FPCAR → slot; Phase 5). LR in the frame is whatever LR held (stale here).
Weak points: back-decode composed hex against your own field table (P8); use measured log values over reset
  values (SPSEL); sizes from the logged rules, not ranges (P2); citations from attached docs only (C1 user
  guide); verify the saved file matches the composition (generic draft leaked into the .c twice).
Process: "continue" doubled again in the paste (IDE echo, consistent). Bench Map v40.

### Session 10 summary (2026-10-27 / 2026-10-28)
Scores: 2.4 7/9 (P9 ungraded).
Tutor corrections: (1) session-9 "continue typed twice" notes withdrawn (IDE echo); (2) RBLQS/DCRS said to be
  unknowable — log 1b.4a/1c already measured it.
Prompt/guide fixes: exceptions = G1.6–G1.11 (not Part 2); G1.7 Reset −3 vs DDI0553 −4 (guide fix pending).
Weak points this session: generic-system answers (150 MHz, GPIOx->PTOR, typical-MCU priorities) instead of
  tracing our files/log; back-decode of composed hex (P8); reset value instead of measured (SPSEL); guessed
  size ranges (P2); non-attached citation; placeholder sources ("the log entry showing…"); saved file not
  matching the agreed composition (twice).
Strengths: B3.19 rule filtering done to the end; RSHNX vs RBLQS resolved correctly; FPCCR decode right
  (ASPEN/LSPEN/TS); C5 ordering (Hello before enable) chosen for a clean ReturnAddress landmark; weak-alias
  vector design; predicted LSPACT 1, RAMB, slot-15 Thumb bit.

## Session 11 (2026-10-28 / 2026-10-29)

### Session-11 intake notes
- learning_log.md: session 10 present once (1093–1187), ends with "Session 10 summary". session10_log_blocks.md
  not attached → no cross-check needed.
- Bench Map v40 read; stale items fixed in v41 (Phase 2 chip "2.0", trail marker at 2.0, Phase 5 text still
  asking to verify SFPA — closed in 2.4).
- Guide fix DONE (user decision yes): G1.7 now "Reset (−4), NMI (−2), and HardFault (−1) … Secure HardFault
  becomes −3 (above NMI) only when AIRCR.BFHFNMINS = 1 (DDI0553 B3.9 RCMTC p.80)". Open question closed.
- Next step chosen: (B) 2.5 NVIC external IRQ pended by software. 2.4b lazy-FP detour moved to Phase 5.
- 2.5 split (proposed): 2.5a table to vector 55 + own IRQ 39 handler (static) · 2.5b GDB pend/enable ·
  2.5c priority vs SysTick · 2.5d pend from C.
- Sources verified: NVIC_IABRn D1.2.182 p.1766 (RO, 0xE000E300+4n, word only); NVIC_ICPRn p.1768;
  NVIC_ISERn D1.2.186 p.1770 (W1S, 0xE000E100+4n, word only, resets 0); NVIC_ISPRn D1.2.187 p.1771–1772 (W1S,
  0xE000E200+4n, word only, writes of 0 ignored, resets 0); NVIC_ITNSn D1.2.188 p.1773 (0xE000E380+4n, resets
  0 = targets Secure); B3.13 ICTFJ/RCJDM/RRGCH/RVJPG/RRKCQ p.93 (states; lower number wins; preempt only with
  lower group priority value); B3.18 RKLWH (pended async exception taken if enabled + sufficient priority),
  RVLDB, RWYWW (entry sequence; step 9 pending→0, active→1) p.104; RM 3.3.1 p.31 (8 levels, 3 bits per IPR
  field); RM Table 15 p.31–37 (columns: Address, Vector, IRQ, NVIC non-IPR register number, NVIC IPR register
  number, Alias, Source; LP_FLEXCOMM4 row: 0x00DC, 55, 39, 1, 9); RM Table 158 p.220–221 (header rows
  0x00–0x34; row 0x38 "Vector table — Cortex-M33 core's vector table entries").

### 2.5a Vector table to vector 55 + own IRQ 39 handler — composition issued (session 11, 2026-10-28)
C1 table length/offset · C2 slots 16..54 contents (Table 158) · C3 handler name + weak alias · C4 handler body
(GDB-visible trace, no FP) + LPUART4 CTRL interrupt enables (RM 50.5.5.8) · C5 comment cleanup lines 51/127.
No NVIC register writes in 2.5a. Bench Map v41.

### 2.5a Vector table to vector 55 + own IRQ 39 handler — session 11, 2026-10-29
Composition (user, tutor-checked): C1 56 words / 0xE0, slot 55 @0xDC (RCMTC p.80 16+39; RWPRT p.141; RM Table 15
  p.33). C2 slots 16–54 plain .word Default_Handler (Table 158 p.221 row 0x38: vector entries, no header fields);
  slot 55 .word LP_FLEXCOMM4_IRQHandler; misfire of 16–54 → .S Default_Handler "b ." . C3 name from Table 15
  Alias LP_FLEXCOMM4 + block prefix; .weak + .thumb_set → Default_Handler (pattern of SysTick); misspelling check
  = word @0xDC vs Default|1 (+ gc-sections would drop an unreferenced C body — inference, cf. 1a.3b). C4 body
  g_lpflexcomm4_irq_count++ (volatile, option B: main reader planned 2.5c/d; .bss, no initializer — log 2.4 tick
  shows "= 0" also lands in .bss).
  LPUART4 cannot raise IRQ 39 itself: CTRL ORIE 27, NEIE 26, FEIE 25, PEIE 24, TIE 23, TCIE 22, RIE 21, ILIE 20,
  MA1IE 15, MA2IE 14 all 0 in 0x0008_0000 (RM 50.5.5.8 p.1880–1883); BAUD LBKDIE 15 / RXEDGIE 14 = 0 in
  0x0F00_001A (RM 50.5.5.6 p.1871); proviso FIFO (0x500B_4028) TXOFE 9 / RXUFE 8 (RM 50.5.5.12 p.1895) unmeasured → read in
  2.5b. Scope: RM 50.2.2.4 p.1718 single interrupt from the configured function(s); .c PSELID = 1 (UART only),
  PERSEL 000b before our write (log 1e.4a). ISTAT FF4h (p.1720) identifies the source.
  Theory note: if TIE were 1, TDRE (set while TX idle) would keep IRQ 39 pending once ISER enables it.
  Review fixes: slot 55 first drafted as Default_Handler; "linker pads a table boundary" and "post-build tool
  patches header words" (generic, no source — our build has no post-build tool); .bss loop cited as .S 44–50
  (twice) → 56–63 (old .S) → 99–106 (new .S after the table + 2-line comment); "explicit = 0 → .data"
  contradicted by log 2.4; volatile reason "compiler may elide the store" + "same as 2.4 tick" contradicted the
  2.4 decision (tick not volatile; LED was the evidence); saved .c first dropped volatile; reason 2 (PERSEL
  routes pins / ROM set 001b) contradicted log 1e.4a/1e.3c → rewritten as a scope line.
  Line 54 comment still states option A's reason ("only the IRQ handler writes it, GDB reads it") — fix pending
  (comment-only).
Predictions LOCKED (17:27, P7 addendum 17:30). Score 4.5/6 (P5, P6 ungraded: symbolic, no number).
  P1 0/0 ✅
  P2 FLASH 744 ❌ → 772 (+160 table, +28 handler 0x14C–0x167 = 24 B leaf shape + 1 shared literal 0x2000_8004).
     Reason used a guessed range "~6–8 B" (4th size miss in a row: 2.3b, 2.4, 2.5a).
  P3 RAMB 16 ✅ (bss 12)   P4 .isr_vector 0xE0 ✅
  P5 ungraded → 0x0000_02C9 (Default 0x2C8|1; computable: log 2.4 Default 0x20C + 0xA0 table + 0x1C handler)
  P6 ungraded → 0x0000_014D (handler 0x14C|1 ≠ Default → strong overrides weak)
  P7 0x2000_8004 ✅ (.data 4 B; source order: counter 0x8004, g_zero 0x8008, tick.0 0x800C)
  P8 ½: Hello ✅ (RESET button); LED 1/10 s ❌ → 10/10 s (= log 2.4; toggles counted as flashes)
Result: Build 0/0, FLASH 772, RAMB 16, size text 768 data 4 bss 12. .isr_vector 0x00–0xDF; .text from 0xE0
  (0x220 B); SysTick_Handler 0x114 (56 B, slot 15 = 0x115); LP_FLEXCOMM4_IRQHandler 0x14C (literal @0x164);
  stop-at-main pc 0x16E (main prologue 0x168–0x16D — inference from handler end, confirm with objdump);
  Reset_Handler 0x274 (word1 0x275); Default_Handler 0x2C8 (+ nop pad 0x2CA); .data LMA 0x300.
  Words 0x20/0x24/0x28/0x34 = 0. Cold power-on (USB replug): terminal empty; RESET button → "Hello" (inference:
  VCOM re-enumerates on replug, terminal reconnects after the boot print). LED 10 ON / 10 s. PASS (static).
Weak points: sizes from the logged rules, not ranges; compute addresses from the log instead of symbolic answers
  (P5/P6); check the log for an already-measured value (LED rate, 2.4); saved file = agreed composition
  (volatile dropped once); line numbers from the file that is built.
Process: use the RESET button (not USB replug) for terminal checks. Bench Map v42.

### Session 11 summary (2026-10-28 / 2026-10-29)
Scores: 2.5a 4.5/6 (P5, P6 ungraded).
Decisions: G1.7 guide fix done (Reset −4); next step = 2.5 (lazy-FP detour to Phase 5).
Tutor corrections: none.
Weak points this session: guessed size ranges (P2, 4th time); symbolic answers where the log allowed a number
  (P5/P6/P7 first draft); already-measured value ignored (LED rate); generic-system claims (linker padding,
  post-build patching); wrong/stale line citations (.S 44–50 twice); saved file drifted from the composition
  (volatile dropped); a "reason" contradicting the log (PERSEL/ROM, 1e.4a).
Strengths: C1 right first time; C2/C3 corrected within one round; CTRL interrupt-enable bit table exact;
  scope line rewritten correctly from RM p.1718 + log 1e.4a; P7 address computed from .data size + source
  order; .S table offsets/labels all consistent (script-checked).

## Session 12 (2026-10-29 / 2026-10-30)

### Session-12 intake notes
- learning_log.md: session 11 present once (1189–1268), ends with "Session 11 summary".
  session11_log_blocks.md identical to that tail (diff clean) → nothing missing or duplicated.
- Bench Map v42 read → v43 (session 12, 2.5b split, 2.5b-1 current).
- Cleanup done (comment only, saved, not yet rebuilt): .c line 54 now reads
  `volatile uint32_t g_lpflexcomm4_irq_count;   /* .bss (zeroed by Reset_Handler .S lines 99–106); written by
  the IRQ 39 handler, read in main from 2.5c/d onward → volatile: main's reads must not be kept in a register. */`
  (one line; line numbers unchanged). First attempt resent the old line unchanged; template method used.
- 2.5b split: 2.5b-1 pend with ISER1 bit 7 = 0 · 2.5b-2 enable → taken at bp 0x14C.
- Sources verified: D1.2.182 NVIC_IABRn p.1766; D1.2.186 NVIC_ISERn p.1770; D1.2.187 NVIC_ISPRn p.1771–1772
  (word only; "write-one-to-set. Writes of zero are ignored"); D1.2.188 NVIC_ITNSn p.1773; ICSR D1.2.126
  ISRPENDING bit 22 p.1678, VECTPENDING 20:12 p.1679 ("highest priority pending and enabled interrupt";
  C_MASKINTS note), RETTOBASE bit 11 p.1679 (UNKNOWN in Thread); B3.18 RKLWH/RKFRF/RVLDB/RWYWW p.104;
  B3.13 ICTFJ/RCJDM/RRGCH/RVJPG/RRKCQ p.93; RM Table 15 p.33 row 0x00DC/55/39/1/9; RM 50.5.5.12 FIFO 28h
  p.1892–1896 (layout + reset row p.1893; TXOF 17 / RXUF 16 W1C p.1893–1894; TXOFE 9 / RXUFE 8 p.1895;
  TXFE 7 p.1895; TXFIFOSIZE 6:4, RXFE 3, RXFIFOSIZE 2:0 p.1896). D1.2.184 = NVIC_ICPRn, D1.2.185 = NVIC_IPRn,
  D1.2.189 = PAC_KEY_P_n (not IPR). FP_CTRL D1.2.109 p.1654–1655. SHCSR D1.2.233 p.1836 (0xE000ED24),
  SYSTICKACT bit 11 p.1840 (for 2.5c).

### 2.5b-1 Pend IRQ 39 with ISER1 bit 7 off — composition (session 12, 2026-10-29 / 2026-10-30)
objdump --disassemble=main (image 2.5a): main 0x168 (prologue push {r7,lr}; sub sp,#8; add r7,sp,#0
  0x168–0x16D confirmed), stop-at-main 0x16E; SYST_CSR = 7 at 0x210–0x214; for(;;) = nop 0x216 + b.n 0x216 at
  0x218; pool pad nop 0x21A (never a bp); literals 0x21C–0x270. uart4_puts 0x2CC (bl at 0x206); string
  "Hello\r\n" 0x2F8 (literal 0x268; 0x2F8 + 8 = 0x300 = .data LMA). Breakpoint: break *0x216 (tutor-confirmed).
C1 IRQ 39 → n = 39 div 32 = 1, m = 39 mod 32 = 7, mask 0x0000_0080; ISER1 0xE000E104 (D1.2.186 p.1770),
  ISPR1 0xE000E204 (D1.2.187 p.1771), IABR1 0xE000E304 (D1.2.182 p.1766), ITNS1 0xE000E384 (D1.2.188
  p.1773); RM Table 15 p.33 non-IPR register number 1 = n ✓.
C2 set *(unsigned int *)0xE000E204 = 0x00000080 (logged form set {unsigned int}… equivalent) — word only
  ("Halfword and byte accesses are UNPREDICTABLE", p.1771); no RMW: "write-one-to-set. Writes of zero are
  ignored" (p.1771). Theory: an RMW on ISPR in running code could re-pend an IRQ taken between the read and
  the write (RWYWW step 9 p.104).
C3 FIFO 0x500B_4028 decode: TXEMPT 23, RXEMPT 22, TXOF 17 / RXUF 16 (W1C), TXFLUSH 15, RXFLUSH 14, bit 13
  reserved, RXIDEN 12:10, TXOFE 9, RXUFE 8 (the only FIFO bits that let LPUART4 pend IRQ 39), TXFE 7,
  TXFIFOSIZE 6:4 (RO, 010 = 8), RXFE 3, RXFIFOSIZE 2:0 (RO, 010 = 8). Back-decode of the RM reset row =
  0x00C0_0022 ✓. ROM evidence for LPUART4: BAUD read 0x0F00_0004 before our write (1e.4c-1), PSELID PERSEL
  000b (1e.4a). TXEMPT timing: last DATA write ('\n', line 65) a few instructions before 0x216; GDB reads
  take ms vs ≈ 87 µs per character; LPUART keeps transmitting while the core is halted (inference). Do not
  read DATA (0x500B_401C) — a read can set RXUF (p.1894; inference for debugger reads).
Review fixes: TXFIFOSIZE first 000, then 001 (bit 5 misplaced) → 010; bits 13:11 "reserved" overlapped
  RXIDEN; reasons cited 1e.4b / line 125 for CTRL (→ 1e.4c-2, line 128); TXEMPT cited old bp 0xBA (→ 0x216);
  "TDRE = char complete" (→ buffer has room, RM 50.5.5.7); TXFE "single write succeeds" not evidence;
  C1 page list shuffled (ISER/ISPR/IABR pages swapped) while section IDs were right; C2 called 0xE000E204 a
  "Secure alias" (PPB: NVIC_ISPRn not banked, p.1771; 0xE002E204 = _NS view, RES0 to the debugger).

### 2.5b-1 Pend IRQ 39 with ISER1 bit 7 off (GDB, image 2.5a, bp 0x216) — session 12, 2026-10-30
Predictions LOCKED 10:11 (W2 VECTPENDING had two values → first, 0x027, graded). Score 5.5/14.
  S1 FIFO 0x00C0_0022 ✅   S2 ISER1 0 ½ (p.1766 = IABR; ROM claim unsupported)
  S3 ISPR1 0 ½ (p.1770 = ISER)   S4 IABR1 0 ½ (p.1771 = ISPR; circular)
  S5 ITNS1 0 ½ (ROM claim unsupported, never measured at main)
  S6 IPR9 0 ½ (D1.2.189 = PAC_KEY_P_n, IPR = D1.2.185 p.1769; PRI_15 write is .c line 138 not 136;
     log 2.2a IPR9 = 0 at main not cited)
  S7 ICSR 0/0/0 ½ (D1.2.184 = NVIC_ICPRn; ICSR = D1.2.126)
  S8 counter 0 ½ (.ld 31–35 = .data rule; .bss = 38–45)
  W1 ISPR1 0x80 ½ (p.1770 = ISER; ISPR = p.1771)
  W2 ICSR 0 / ISRPENDING 1 / VECTPENDING 0x027 ½ → measured 0x0040_0000 (VECTPENDING 0: "pending and
     enabled", D1.2.126 p.1679; 0x27 = 39 ≠ exception 55)
  R1 ISPR1 0 ❌ → 0x80   R2 IABR1 0 ½ (right value, wrong reason)   R3 ICSR 0/0/0 ❌ → 0x0040_0000
  R4 counter 1 ❌ → 0 (handler is .c 87–90, not 71). R1–R4 assumed IRQ 39 taken, contradicting locked S2
     ISER1 = 0.
Result (raw): pc at main 0x16E; bp 0x216 (x/2i: nop / b.n 0x216 → image 2.5a); FIFO 0x00C0_0022, ISER1 0,
  ISPR1 0, IABR1 0, ITNS1 0, IPR9 0, ICSR 0, counter 0. set {unsigned int}0xE000E204 = 0x00000080 → ISPR1
  0x0000_0080, ICSR 0x0040_0000. continue → bp 0x216: ISPR1 0x80, IABR1 0, ICSR 0x0040_0000, counter 0.
  (Typo read x/1wx 0xE000E3 → "Cannot access memory", discarded.) Extra: ISPR1 re-written (harmless, W1S)
  and a further continue (bp 2 "hit 3 times") → still ISPR1 0x80, ISER1 0 (third sample).
PASS: pending + disabled → not taken (RKLWH p.104). ISRPENDING (bit 22, p.1678) = 1 for a pending but
  DISABLED IRQ; VECTPENDING (20:12, p.1679) = 0 → only pending AND enabled. ITNS1 = 0 at for(;;) (IRQ 39
  targets Secure). LPUART4 FIFO TXOFE/RXUFE = 0 → open question closed.
Caveat (inference) at the time: run between halts = nop + b.n only; GDB may step over the bp with interrupts
  masked (C_MASKINTS, p.1679) → closed by 2.5b-2 (same continue, enabled → taken).
Weak points: page numbers shuffled again right after the flagged C1 fix (copy from the corrected
  composition); section IDs cited without opening them (D1.2.184, D1.2.189); line numbers (.ld 31–35,
  .c 136, .c 71); predictions contradicting own locked rows (RKLWH needs enabled AND priority);
  ROM claims without evidence for never-measured registers (ISER1, ITNS1).
Strengths: all snapshot values right (8/8); FIFO reason with measured ROM evidence; W1 predicted the target
  register; C3 back-decode loop converged.
Bench Map v44.

TUTOR CORRECTION (session 12): "few HW comparators (DWT NUMCOMP = 4)" mixed two units — DWT NUMCOMP (log 1a:
  4) = data watchpoint comparators; HW breakpoints = BPU, FP_CTRL 0xE0002000 (TRM Table 13-1, PDF p.82: reset
  0x1000_0040 = 4 / 0x1000_0080 = 8 instruction comparators). TRM config table (PDF p.11): Reduced = 2 DWT +
  4 BP; Full = 4 DWT + 8 BP. Closed by measurement below (8).

### Session 12 pause (2026-10-30 17:17) + FP_CTRL decode
FP_CTRL 0xE0002000 = 0x1000_0081 at bp 0x216 (raw). Decode (DDI0553 D1.2.109 p.1654–1655): REV 0001 = "Flash
  Patch Breakpoint version 2 implemented"; NUM_CODE [14:12] 000 + [7:4] 1000 = 8 instruction comparators;
  NUM_LIT 0 (RAZ/WI, "Remapping is not supported in Armv8-M"); KEY 0 (reads-as-zero; write key); ENABLE 1
  (resets 0 on a Cold reset). Masking ENABLE → 0x1000_0080 = 8 (TRM Table 13-1, PDF p.82) → "Full set"
  (TRM config table PDF p.11), consistent with DWT NUMCOMP 4. ENABLE writer: likely the debugger (GDB
  "automatically using hardware breakpoints"; our .c never writes 0xE0002000) — inference; ROM not excluded
  (FP_CTRL never read at reset).
Review fixes: KEY/ENABLE cited as "RM p.1654" (→ DDI0553 p.1655); TRM values cited from "search results" and an
  "MCX Nx4x" claim (other chip family; → TRM Table 13-1 PDF p.82 directly); "only writer = debugger" omitted
  the boot ROM (again); REV code read as "revision 1" (→ version 2); "FP_CTRL resets to zero" (→ only ENABLE
  resets to 0); "five… six free" (→ 6); planned symbolic bp `break LP_FLEXCOMM4_IRQHandler` (lands after the
  prologue → break *ADDR from the log).
Board unplugged after Terminate → GDB-only state lost; state redone before 2.5b-2.

### 2.5b-2 Enable IRQ 39 while pending (GDB, image 2.5a) — session 12, 2026-10-30
C4 (user, tutor-checked): set {unsigned int}0xE000E104 = 0x00000080 (word only, p.1770; no RMW: SETENA on a
  write 0 = "No effect", p.1770); break *0x14C (log 2.5a handler 0x14C = slot 55 0x14D − 1; first draft gave
  0x216 = main's for(;;) — corrected); order write → bp → continue; comparators in use 2 of 8.
Predictions LOCKED 20:11 (P4 symbolic, no addendum → ungraded). Score 10/13.
  P1 pc 0x14C ✅   P2 xPSR 0x0100_0037 ❌ → 0x0900_0037 (APSR.Q bit 27 missed; logged in every xPSR incl. 2.4
  handler 0x0900_000F)   P3 LR 0xFFFF_FFE9 ✅ (2.4 measured)   P4 ungraded → 0x2000_FF88 (computable from log
  2.4: 0x2000_FFF0 → 0x2000_FF88)   P5 ICSR 0x37/1/0/0 ✅ (0x0000_0837)   P6 ISPR1 0 ½ (no source, hedge;
  RWYWW step 9 p.104)   P7 IABR1 0x80 ✅   P8 ISER1 0x80 ✅   P9 counter 1 ❌ → 0 (bp at first instruction
  halts before the increment; handler = .c 87–90, increment line 89)   Q1 pc 0x216 ✅   Q2 ISPR1 0 ✅
  Q3 IABR1 0 ✅   Q4 ICSR 0/0/0 ✅   Q5 counter 1 ½ (reason built on P9)
Result (raw): main 0x16E; bp 0x216: sp 0x2000_FFF0, ISPR1 ← 0x80 → 0x80, ISER1 0 → ← 0x80; bp 3 0x14C; continue
  → 0x14C: xPSR 0x0900_0037, LR 0xFFFF_FFE9, sp 0x2000_FF88, ICSR 0x0000_0837, ISPR1 0, IABR1 0x80, ISER1
  0x80, counter 0. continue → 0x216: ISPR1 0, IABR1 0, ICSR 0, counter 1.
PASS: pending + enabled + priority 0 vs execution priority 256 (Thread, RVJPG p.93) → taken (RKLWH, RVLDB
  p.104). RWYWW p.104 observed: step 7 IPSR = 55; step 9 ISPR1 bit 7 → 0, IABR1 bit 7 → 1; step 4 LR =
  EXC_RETURN 0xFFFF_FFE9 (same as SysTick 2.4: FPCA 1, Thread, MSP, Secure); frame 0x68 = 26 words (8 State +
  18 FP reserved), same as 2.4. RETTOBASE 1 → no nesting. After return: IABR1 0, ICSR 0, counter 1, no
  re-pend (LPUART4 FIFO/CTRL IE bits 0). Contrast with 2.5b-1 closes the C_MASKINTS caveat. APSR.Q = 1 again
  (open question).
Weak points: use logged measured values when they exist (Q bit, 2.4 sp pair); a bp halts BEFORE the
  instruction at its address executes; give a number, not a rule (P4); cite the rule for hardware actions
  (RWYWW step 9) instead of "Hmm".
Strengths: page citations correct this time; handler address double-checked from two log sources; ICSR
  four-field prediction exact; Q rows consistent with P rows.
Bench Map v45.

### Session 12 summary (2026-10-29 / 2026-10-30)
Scores: 2.5b-1 5.5/14; 2.5b-2 10/13 (P4 ungraded).
Decisions: 2.5b split into 2.5b-1/2.5b-2; next 2.5c (IRQ 39 priority vs SysTick).
Tutor corrections: 1 — DWT NUMCOMP (watchpoints) was used as the HW breakpoint count; FP_CTRL measured 8.
Closed: LPUART4 FIFO TXOFE/RXUFE (0); C_MASKINTS caveat; HW breakpoint count (8).
New facts: ISRPENDING counts pending-but-disabled IRQs, VECTPENDING only pending+enabled; ITNS1 = 0 at for(;;);
  IRQ 39 exception: xPSR 0x0900_0037, EXC_RETURN 0xFFFF_FFE9, 26-word frame, ICSR 0x837; main 0x168,
  for(;;) 0x216/0x218, uart4_puts 0x2CC, string 0x2F8.
Weak points this session: page/section/line citations (shuffled pages after a flagged fix; D1.2.184/189
  cited unopened; .ld 31–35; .c 136/71); predictions contradicting own locked rows (2.5b-1 R rows);
  boot ROM omitted (FP_CTRL ENABLE writer; ISER1/ITNS1 claims); logged measured values not used (Q bit, sp);
  breakpoint timing (halts before the instruction executes); symbolic answers (P4); other-chip /
  "search results" sources (MCX Nx4x); first draft of the handler bp = 0x216.
Strengths: composition loops converged (C3 back-decode, C4); snapshot values 8/8; 2.5b-2 pages right;
  ICSR field predictions exact; good self-check with two independent log sources for 0x14C.

## Session 13 (2026-10-31 / 2026-11-01)

### Session-13 intake notes
- learning_log.md ends with session 12 exactly once (## Session 12 line 1270, summary 1396, EOF 1410).
  session12_log_blocks.md not attached → no diff possible; log is canonical.
- Bench Map read at v45 → republished v46 … v49 during the session.
- Saved .c line 54 = session-12 comment, one line; declaration unchanged; line numbers match the prompt
  (g_init 56, g_zero 57, putc 59–66, puts 68–74, SysTick 76–82, IRQ39 84–90, main 92–144).

### Rebuild check after the line-54 comment change (image 2.5a) — session 13, 2026-10-31
Predictions (locked): B1 FLASH 772 · B2 RAMB 16 · B3 768/4/12 · B4 main 0x168 · B5 stop-at-main 0x16E ·
  B6 for(;;) nop 0x216 — reasons: quotes of log 2.5a / 2.5b-1 values.
Result (raw): Clean build 0/0, FLASH 772 B, RAMB 16 B, size text 768 data 4 bss 12 dec 784.
  objdump main: 0x168 push {r7,lr}; 0x16A sub sp,#8; 0x16C add r7,sp,#0; 0x16E first C line;
  bl uart4_puts 0x206 → 0x2CC; strb PRI_15 0x20E; SYST_CSR = 7 at 0x210–0x214; nop 0x216 / b.n 0x218;
  pad 0x21A; literals 0x21C–0x270. GDB: $pc 0x16e; x/2i 0x216 = nop / b.n 0x216.
Grades: B1–B6 values ✅, reasons ½ each (cited the earlier number without why the edit cannot change it;
  B4 also cited the 2.5a line marked "inference … confirm with objdump" instead of session-12 objdump
  log 1292–1293). Score 3/6.
Closed: comment-only change leaves the image identical (session-12 inference confirmed).
Weak point (new): a logged earlier value is a source, but the reason must say why nothing since then
  changed it (same pattern as "reset value alone is not a reason").

### Theory Q&A during 2.5c-1 composition (session 13)
- "Preempt" = interrupt and pause, not replace: running handler's State context stacked (RWYWW step 1 p.104),
  stays ACTIVE (ICTFJ p.93 "was being handled … preempted"), resumes on return; configured priorities
  (IPR/SHPR) unchanged, only the execution priority (RVJPG p.93) changes. Analogy: bookmark.
- Bookmark = whole State context (R0–R3, R12, LR, ReturnAddress, RETPSR), not just the address; LR ←
  EXC_RETURN (RWYWW step 4); `bx lr` with EXC_RETURN in PC → hardware unstacks (B3.22 p.118).
- Debug halt: no instructions, no exceptions taken, SysTick (RQSKV) and CYCCNT stopped; GDB reads/writes go
  through the debug port; peripherals may continue (LPUART inference, open).
- Exception entry = hardware only, no instructions: RWYWW steps 1–10 p.104 (state context, additional state,
  FP context/lazy, LR = EXC_RETURN, FP clear, IT/FPCA/SFPA cleared, IPSR set, SPSEL 0, pending→0/active→1,
  Security state) + vector fetch (RWPRT p.141) + late-arrival re-prioritisation (RNMTT p.124).

### 2.5c-1 IRQ 39 (level 0) pended inside SysTick_Handler (level 4) → preemption — session 13, 2026-10-31
Composition (user, tutor-checked, several rounds): IPR9 PRI_N3 not written (0 at main 2.2a, 0 at bp 0x216 2.5b-1;
  no IPR literal in main 0x21C–0x270 / .c 59–74; new session) → level 0 vs SysTick level 4 (.c 138 0x80);
  PRIGROUP 0 (AIRCR 0xFA05_0000) → all 3 bits group (IDPSP p.93); RCJDM/RRKCQ/RVJPG p.93, RVLDB p.104;
  execution priority at 0x114 = level 4 (only SysTick active; taken from Thread; log 2.4 ICSR 0x80F).
  bps *0x114 (log 2.5a + slot 15 = 0x115 today) and *0x14C (objdump today + slot 55 = 0x14D), 2 of 8.
  Today's objdump: SysTick_Handler 0x114–0x142 (+ literals 0x144 tick 0x2000_800C, 0x148 PTOR) = 56 B;
  LP_FLEXCOMM4_IRQHandler 0x14C–0x162 (+ literal 0x164 = 0x2000_8004) = 28 B; .isr_vector word0 0x2001_0000,
  word1 0x275, slot 15 0x115, slot 55 0x14D.
  At (a): ISPR1 ← 0x80, ISER1 ← 0x80 (word, W1S; order irrelevant while halted). Discriminator for (d):
  tick 0x2000_800C + CYCCNT 0xE000_1004 (D1.2.59 p.1566). Composition errors fixed on the way: bp at stop-at-main
  (temporary, already consumed), "at main or …" two options, ISER1 write missing, print/x control_s (needs
  info registers), SHCSR D1.2.33 → D1.2.233, N = 26 copied from Thread mode, RVJKL/RRPGL cited for the return
  address (they are fault-on-return / Security-state rules; right: RKPSS/RNCQN p.118), (d) list that could not
  separate resumed vs new entry.
Predictions LOCKED (27 rows). Score 11/27.
Result (raw):
  (a) pc 0x114, xPSR 0x0900_000F, LR 0xFFFF_FFE9, sp 0x2000_FF88, control_s 0, ICSR 0x0000_080F, SHCSR 0x800,
      IABR1 0, ISPR1 0, counter 0, tick 0, CYCCNT 0x0001_1F18.
  (b) ISPR1 0x80, ISER1 0x80, ICSR 0x00C3_780F (ISRPREEMPT 1, ISRPENDING 1, VECTPENDING 55, RETTOBASE 1, VECTACTIVE 15).
  (c) pc 0x14C, xPSR 0x0900_0037, LR 0xFFFF_FFF1, sp 0x2000_FF60, control_s 0, ICSR 0x0000_0037, SHCSR 0x800,
      IABR1 0x80, ISPR1 0, counter 0. Frame @0x2000_FF60: 0xA, 0x2000_8010, 7, 0xE000_E010, 4, 0xFFFF_FFE9,
      0x116, 0x0900_020F.
  (d) pc 0x114, LR 0xFFFF_FFE9, sp 0x2000_FF88, ICSR 0x80F, SHCSR 0x800, IABR1 0, counter 1, tick 1,
      CYCCNT 0x0001_DA98 (Δ from (a) 0xBB80 = 48,000). bp 2 hit 2 times. delete; continue → LED 10 ON / 10 s.
Learned: nesting = SYSTICKACT 1 + IABR1 bit 7 1 + RETTOBASE 0; handler→handler EXC_RETURN 0xFFFF_FFF1
  (FType 1, Mode 0); in a handler CONTROL_S = 0 (FPCA, SFPA cleared at entry, RWYWW step 6) → standard frame;
  RETPSR SFPA 0. Frame R0–R3/R12 = main's values when SysTick was taken (same pattern as 2.4).
  push {r7} at 0x114 executed before IRQ 39 was taken: ReturnAddress 0x116 (RQLHB p.105),
  sp 0xFF88−4 = 0xFF84 → realign −4 (RPBVF p.109, RETPSR.SPREALIGN 1) → −0x20 = 0xFF60. Inference: debugger
  steps over the breakpointed instruction with interrupts masked, although ISRPREEMPT read 1 (D1.2.126 p.1678).
  → the paused SysTick_Handler resumed at 0x116 (past the bp), completed; (d) = next SysTick entry
  (tick 1, CYCCNT Δ exactly one period 48,000).
Grades: A1 ❌ (T bit; log 2.4 0x0900_000F) A2 ✅ A3 ❌ (Thread sp; log 2.4 handler sp 0xFF88) A4 ❌ (Thread CONTROL)
  A5 ✅ A6 ✅ A7 ½ (line 59 → 77) B1 ❌ (ISRPREEMPT) C1 ½ (copied) C2 ❌ (copied Thread EXC_RETURN) C3 ❌
  C4 ❌ (0x4 = FPCA 1, contradicts own reason) C5 ❌ (copied; RETTOBASE 0) C6 ✅ C7 ½ (copied) C8 ✅ C9 ✅
  C10 ½ (2.4 stacked LR was 0x225) C11 ❌ (old-image 0x15A; is in IRQ handler today) C12 ❌ (SFPA 0, SPREALIGN 1)
  D1 ❌ D2 ½ D3 ½ (wrong mechanism) D4 ✅ D5 ✅ D6 ❌ D7 ❌.
Tutor correction: composition check accepted "resumes at 0x114" and N = sp(a) − sp(c) without allowing for the
  debugger executing the breakpointed instruction on continue.
Weak points (new): copying values measured in a different context (2.5b-2 Thread-mode EXC_RETURN/ICSR/RETPSR);
  using the pre-entry sp instead of the handler sp from the same log entry; value contradicting own reason (C4).
Strengths: two-column discriminator (tick + CYCCNT) worked and exposed the surprise; FPCA-at-entry reasoning
  (C4 reason, N = 8 / FType 1).
GDB-only state after: ISER1 bit 7 = 1; no breakpoints; board free-running.

### 2.5c-1b chosen — step-over test (composition round 1, session 13, 2026-10-31)
Plan: new session; same writes; at (b) delete bp 0x114 before continue → IRQ 39 taken before or after push {r7}?
  Deciding row: stacked ReturnAddress (RQLHB p.105); also SPREALIGN (RPBVF p.109) and sp at (c), both depending
  on sp(a) alignment; (d): bp 0x114 set at (c) catches the return landing; tick + CYCCNT separate resumed vs new.
Round-1 check: C1 ✅ new session (clears ISER1 bit 7). Fixes open: C2 stop-at-main 0x16E (not 0x7a), one timing
  for bp 0x14C, `clear 1` → `delete N` (clear takes a location; stop-at-main temp = #1, so 0x114 was #2);
  C3 writes happen at (a); C4 sp row: push {r7} (b480) = 1 word + 1 RPBVF pad word, not R7/LR; C5 (b) add ICSR
  (ISRPREEMPT), (c) x/8xw $sp (x/2xw $sp+0x14 = stacked LR + ReturnAddress; ReturnAddress +0x18, RETPSR +0x1C);
  C6 fate of bp 0x14C at (c) + comparator count, (d) add pc + sp, end with delete (all).

### Session 13 pause (2026-11-01 00:19)
Board terminated and unplugged; GDB-only state: none (ISER1 bit 7 write lost — intended, C1 = new session).

### Session 13 summary (2026-10-31 / 2026-11-01)
Scores: rebuild check 3/6; 2.5c-1 11/27.
Decisions: 2.5c split into 2.5c-1 (nesting), 2.5c-1b (step-over test, chosen next), 2.5c-2 (level 5 → tail-chain).
Tutor corrections: 1 — composition check accepted "resumes at 0x114" / sp-difference frame check without the
  debugger step-over.
Closed: comment-only change leaves the image identical; preemption of a handler by a more urgent IRQ (measured).
New facts: handler→handler EXC_RETURN 0xFFFF_FFF1; RETTOBASE 0 while nested; CONTROL_S 0 in handlers (FPCA, SFPA
  cleared at entry); ICSR.ISRPREEMPT bit 23 = 1 at a halt with an enabled pending IRQ; RETPSR.SPREALIGN measured 1;
  SysTick entry-to-entry = 48,000 cycles exactly (CYCCNT); continue from a bp executes the bp'd instruction
  first (inference — 2.5c-1b tests it).
Weak points this session: reasons that quote an earlier value without saying why it still holds; values copied
  from a different context (Thread-mode 2.5b-2/2.4, old image 0x15A); pre-entry sp vs handler sp; value
  contradicting own reason (CONTROL 0x4); citations to rules not opened (RVJKL/RRPGL, "RAGCH", "Ippse",
  D1.2.33, log 2.3a for IPR9, 1a.5b for CYCCNT, .c line 59 for tick); composition items with two options
  ("at main or halt (a)", twice); old-image addresses (0x7a); GDB syntax (print/x control_s, clear 1); frame
  offsets (+0x14 = stacked LR).
Strengths: tick + CYCCNT discriminator design; FPCA-at-entry reasoning; objdump two-source breakpoint check;
  C1 IPR9 evidence chain (measured at main + at for(;;) + literal check + GDB state).

## Session 14 (2026-11-02)

### Session-14 intake + image check
- learning_log.md: ## Session 13 once (line 1412) after ## Session 12 (1270); session13_log_blocks.md — all 8
  blocks present exactly once, contiguous at the end. Nothing missing or duplicated.
- Bench Map read at v49 → republished v50 … v53 during the session.
- Saved .c line 54 = session-12 comment (one line); line numbers unchanged. No rebuild (sources = session-13
  build). New debug launch → stop at main: $pc 0x16e; x/2i 0x216 = nop / b.n 0x216 → image 2.5a in flash.

### 2.5c-1b composition accepted (rounds 2–5, session 14, 2026-11-02)
Halts: main 0x16E: break *0x14C (#2), break *0x114 (#3), continue → (a) 0x114: pc, sp, tick 0x2000_800C,
  CYCCNT 0xE000_1004 → (b) same halt: ISPR1/ISER1 ← 0x00000080 ({unsigned int}), info breakpoints, delete 3,
  read ISPR1, ISER1, ICSR, continue → (c) 0x14C: pc, sp, x/8xw $sp, x/1xw $sp+0x20, tick, CYCCNT; delete 2,
  break *0x114 (#4), continue → (d) 0x114: pc, sp, tick, CYCCNT → end: delete, continue, LED 10 ON / 10 s.
  Comparators: 2 / 2 / 1 / 1 / 1 / 0.
Rule (d): resumed → tick = tick(a), Δ small; new entry → tick(a)+1, Δ ≥ 48,000.
C4: ReturnAddress (+0x18 at (c), RQLHB p.105) decides whether push {r7} ran → sp at entry = sp(a) or sp(a)−4
  → aligned? pad 0/4 + SPREALIGN 0/1 (RPBVF p.109) → sp(c) = entry − pad − 32 B (FPCA 0: RWYWW step 6 p.104,
  log 2.5c-1 CONTROL_S 0; RSGKY p.108). push {r7} = −4 B (2.5c-1 frame analysis 0xFF88 → 0xFF84).
Composition errors fixed on the way: generic read lists (no tick/CYCCNT), stop-at-main from print &main,
  W1S "setup preamble", (b) as a separate pc, stepi at (c) (would itself be the step-over), return bp 0x118
  (not in objdump; merges both outcomes), #1 listed as alive (temporary, consumed), comparator count via
  "status registers"/DWT, sp(a) used as sp at entry.

### 2.5c-1b step-over test — session 14, 2026-11-02
Composition: accepted round 5 (see composition block). Predictions LOCKED (26 rows), score 8/26.
Result (raw):
  (a) pc 0x114, sp 0x2000_FF88, tick 0, CYCCNT 0x0001_1F18 (= 2.5c-1 (a), reproducible).
  (b) info breakpoints #2 0x14C, #3 0x114 (hit 1); delete 3; ISPR1 0x80, ISER1 0x80, ICSR 0x00C3_780F.
  (c) pc 0x14C, sp 0x2000_FF68; frame R0 0xA, R1 0x2000_8010, R2 7, R3 0xE000_E010, R12 4,
      LR 0xFFFF_FFE9, ReturnAddress 0x114, RETPSR 0x0900_000F; @0x2000_FF88 = 0xA; tick 0; CYCCNT 0x0001_1F29.
  (d) bp #4: pc 0x114, sp 0x2000_FF88, tick 0, CYCCNT 0x0001_1F52. delete; continue → LED 10 ON / 10 s.
Learned: with no bp at the current pc, IRQ 39 is taken before the instruction at 0x114 executes
  (ReturnAddress 0x114, RQLHB p.105); entry sp 0xFF88 aligned → SPREALIGN 0, no pad (RPBVF p.109);
  8-word frame (FPCA 0 in handler) → 0xFF68. Word above the frame = SysTick's stacked R0 (its Thread frame
  starts at 0xFF88). (d) = resumed SysTick (tick 0, Δ(a→d) 58 cycles) — bp 0x114 catches a return landing.
  CLOSED: 2.5c-1 ReturnAddress 0x116 / SPREALIGN 1 were caused by the bp at the current pc — the debugger
  executes the breakpointed instruction on continue (measured contrast). Rule: delete the bp at the current
  pc before continue when the first instruction matters.
  Cycles: (a)→(c) 17 (entry, no handler instruction; incl. debug restart — inference); (c)→(d) 41
  (IRQ 39 handler + return); CYCCNT at first SysTick entry 0x1_1F18 in both sessions.
Grades: A1 ✅ A2 ❌ (16-bit; "Thread baseline" — 0xFF88 is handler sp) A3 ½ (no source) A4 ❌ (log 2.5c-1:
  0x1_1F18) B1 ✅ B2 ✅ B3 ❌ (in handler; log 2.5c-1 0x00C3_780F) C1 ✅ C2 ❌ (contradicts own C4/C9)
  C3–C7 ❌ (log 2.5c-1 frame) C8 ❌ (stacked = SysTick's EXC_RETURN 0xFFFF_FFE9) C9 ½ (no rule/cause)
  C10 ❌ (Q, IPSR 15) C11 ❌ (contradicts C9) C12 ❌ C13 ❌ D1 ✅ D2 ❌ D3 ❌ D4 ❌ D5 ✅ E1 ✅.
Weak points (new): not using the log for values measured at the SAME halt in an earlier run — only the
  rows the change affects should differ (13 of 18 misses); 16-bit addresses after a Lock flag;
  decimal CYCCNT guesses with no source.
Strengths: composition converged to a design that separated both outcomes; D5 relation right.
Still open: 2.5b-2 ReturnAddress (0x218 expected by the same mechanism — inference).

### Suspend operation timeout on Terminate — session 14, 2026-11-02 13:50
Context: after 2.5c-1b end (console delete → continue, free-running, ISER1 bit 7 = 1).
  IDE Breakpoints view still listed 0x14C and 0x114 (console delete does not update the IDE list).
LED at the time: blinking (core running our code — probe failed to halt it).
Recovery: OK → console `interrupt` → GDB "No support for interrupting the remote target." → then
  "Program received signal SIGINT" → halted in main for(;;) (.c line 142). print/x $pc typed while running:
  no output; not re-read before Terminate → pc at the SIGINT halt: not read (source line 142 only).
  Terminate succeeded after the SIGINT halt (no Disconnect, no unplug).
Rule: Breakpoints view → Remove All before every launch (IDE list ≠ GDB list).

### Probe lost after the timeout + recovery — session 14, 2026-11-02 13:58–14:04
New debug launch after Terminate: incremental build (text 768 — image unchanged), then
  TargetDiscovery → "SWD Configuration: 0 available SWD Devices detected". Breakpoints view empty.
Fixed by ending a leftover process in Task Manager (name not recorded); no USB replug.
Launch: GDB "Program stopped. 0x20018040 in ?? ()" at connect → Temporary breakpoint 1, main line 94 →
  print/x $pc $2 = 0x16e ($1 not typed by the user — IDE-internal, inference). GDB-only state none.
  CP1252→UTF-32 'main' warning: host encoding, harmless (inference).
Rule: after a Suspension Timeout, check Task Manager for a leftover debug process before replugging.
Open question (new): core halted at 0x2001_8040 (RAM outside RAMB/our image) at probe connect — whose
  code? (inference: LinkServer flash routine or connect/reset sequence; test: x/4i 0x20018040 at the next
  connect, before stop-at-main — optional, low priority).

### 2.5c-2 composition accepted (rounds 1–4, session 14, 2026-11-02)
Same as 2.5c-1b except IPR9 PRI_N3: set {unsigned char}0xE000E427 = 0xA0 (level 5 = 0b101 in [7:5], log 2.2b;
  NVIC_IPRn n 0–123 byte-accessible, D1.2.185 p.1769) at (b), read back x/1xb.
Halts: main 0x16E: break *0x14C (#2), *0x114 (#3), continue → (a) 0x114: pc, sp, tick, CYCCNT →
  (b) same halt: ISPR1/ISER1 ← 0x80, IPR9 byte ← 0xA0, info breakpoints, delete 3, read ISPR1, ISER1,
  IPR9 byte, ICSR, continue → (c) 0x14C: pc, sp, x/8xw $sp, $sp+0x20, tick, CYCCNT, $lr, ICSR, SHCSR;
  delete 2, break *0x216 (#4), continue → (d) 0x216: pc, sp, counter 0x2000_8004, tick, IABR1, ICSR →
  end: delete, continue, LED 10 ON / 10 s. Comparators 2/2/1/1/1/0.
C4 discriminators at (c) (preempted ← log 2.5c-1 (c) / 2.5c-1b (c) vs taken after SysTick's body):
  tick (.c line 78), stacked ReturnAddress (+0x18), ICSR.RETTOBASE (bit 11), SHCSR.SYSTICKACT (bit 11),
  live LR EXC_RETURN.Mode (bit 3, D1.2.96 p.1628–1629). Limit: tail-chain vs return-then-new-entry → 2.6.
Theory: RRKCQ/RCJDM/RVJPG p.93, RKLWH p.104, RKPSS p.118, RFKXX p.127, RSGKY p.108, RQRWD p.119 (all opened).
Composition errors fixed on the way: IPR byte 0x20 (= level 1, would preempt), "IP0–IP115" (CMSIS name),
  reset-value reason for IPR9, VECTACTIVE as discriminator (55 in both cases), (c) reads missing for two
  discriminators, ISRPREEMPT value inside a composition, landing bp 0x114 (= next SysTick) → 0x216, bp 0x216
  set at main (would halt before the first SysTick), ICSR/LR preempted values copied from (b)/(a)
  (different context), EXC_RETURN.Mode polarity inverted.
Tutor correction: the bp-0x216-at-main review said "log 2.5c-1b: (a)→(d) shows one period = 48,000" — the
  48,000-cycle period is log 2.5c-1 ((a)→(d) new entry); 2.5c-1b (a)→(d) was 58 cycles. Conclusion unchanged.

### 2.5c-2 IRQ 39 level 5 pended inside SysTick_Handler — session 14, 2026-11-02
Predictions LOCKED (31 rows). Score 15/30 (B1 ungraded: ISPR1 read typed as 0xE000E20 → discarded).
Result (raw):
  (a) pc 0x114, sp 0x2000_FF88, tick 0, CYCCNT 0x0001_1F18 (= 2.5c-1/2.5c-1b).
  (b) IPR9 byte ← 0xA0 → x/1xb 0xa0; ISER1 0x80; ICSR 0x0043_780F (ISRPREEMPT 0, ISRPENDING 1,
      VECTPENDING 55, RETTOBASE 1, VECTACTIVE 15). delete 3; continue.
  (c) pc 0x14C, sp 0x2000_FF88; frame R0 0xA, R1 0x2000_8010, R2 7, R3 0xE000_E010, R12 4, LR 0x0000_02E1,
      ReturnAddress 0x218, RETPSR 0x0910_0000; @0x2000_FFA8 = 0; tick 1; CYCCNT 0x0001_1F53;
      $lr 0xFFFF_FFE9; ICSR 0x0000_0837; SHCSR 0. delete 2; break *0x216 (#4); continue.
  (d) pc 0x216, sp 0x2000_FFF0, counter 1, tick 1, IABR1 0, ICSR 0. delete; continue → LED 10 ON / 10 s.
Learned: level 5 (0xA0) vs active SysTick level 4 → no preemption (RRKCQ p.93); ICSR.ISRPREEMPT 0 while
  halted (vs 1 at level 0, 2.5c-1b) — "will not handle" (D1.2.126 p.1678). IRQ 39 taken after SysTick's body
  (tick 1, SHCSR 0, RETTOBASE 1) on SysTick's Thread frame (sp 0xFF88) with SysTick's EXC_RETURN 0xFFFF_FFE9
  kept in LR → consistent with tail-chaining (RFKXX p.127); return-then-new-entry would leave the same
  sp/frame → cycle test 2.6. SysTick's first entry interrupted main at b.n 0x218; RETPSR 0x0910_0000 (= 2.4:
  Q, T, SFPA 1, IPSR 0); stacked LR = main's stale LR 0x2E1 (return address inside uart4_puts — inference).
  CYCCNT (a)→(c) 59 cycles = SysTick body (no bp at 0x114) + transition into IRQ 39.
Grades: A1 ✅ A2 ½ (called "Thread" sp) A3 ½ (no source) A4 ½ (no why-unchanged) B1 ungraded B2 ✅ B3 ✅
  B4 ❌ (ISRPREEMPT) C1 ✅ C2 ❌ (nested sp) C3–C7 ½ ×5 (no why-same) C8 ❌ (Thread frame LR slot) C9 ❌ (0x218;
  log could not decide → "no prediction") C10 ❌ (log 2.4 0x0910_0000) C11 ❌ (FP reserved word, not pad)
  C12 ✅ C13 ❌ (period ≠ handler cost) C14 ❌ (E1 bit 3 = 0, own reason) C15 ❌ (bit 11 = 0, own reason)
  C16 ✅ D1 ✅ D2 ❌ (Thread sp 0xFFF0) D3 ❌ (increment ran) D4 ✅ D5 ✅ D6 ✅ E1 ✅.
Weak points (new): copying values from the previous step into rows its one change affects (B4, C2, C11);
  back-decode still skipped (C14, C15); paste typo in an address (B1).
Strengths: composition converged on a 5-row discriminator; bp 0x216 landing design caught 0x218.

### Stop after free-run — session 14, 2026-11-02 14:38–14:54
After 2.5c-2 end (console delete → continue, free-running): console `interrupt` → no output for 10 min.
Tutor correction: the session-14 rule "interrupt → wait for SIGINT → Terminate" was built on one sample in
  which GDB printed "No support for interrupting the remote target"; the SIGINT then most likely came from
  the IDE's own suspend (inference). Console `interrupt` is NOT a working halt path on this setup (2/2).
Recovery: Suspend/Terminate hung → OK → Remove All Terminated → leftover process ended → USB unplugged.
Rule: end every GDB run while HALTED at a breakpoint and Terminate from there (worked 2/2 later today);
  to stop a free run use the Debug view Suspend (Thread #1); if it hangs → OK → Remove All Terminated →
  end leftover process → unplug. Console `interrupt` is unreliable here.
Open question: Suspension Timeout now 3 of 3 stops after a free run started by a console `continue`
  (1e.4e-2, 2× session 14) — cause unknown; test idea: free-run with the IDE Resume button instead.

### 2.5d composition accepted (rounds 1–3, session 14, 2026-11-02)
main pends IRQ 39 itself after SysTick enable: REG32(NVIC_ISER1) = NVIC_ISER1_IRQ39_SET;
  REG32(NVIC_ISPR1) = NVIC_ISPR1_IRQ39_SET; dsb; isb; then reads g_lpflexcomm4_irq_count → uart4_puts
  "IRQ 39 taken\r\n" (> 0) or "IRQ 39 not taken yet\r\n". Macros (after .c line 53): NVIC_ISER1 0xE000E104u
  (D1.2.186 p.1770), NVIC_ISPR1 0xE000E204u (D1.2.187 p.1771–1772), NVIC_ISER1_IRQ39_SET / NVIC_ISPR1_IRQ39_SET
  (1u << 7). IPR9 not written (measured 0 at main, no code writes it; Thread execution priority 256, RVJPG p.93).
Order enable/pend irrelevant in running code (2.5b-1 pending-but-disabled stays pending; 2.5b-2 taken on
  enable). Barriers: DSB completes the SCS write (RSJQJ p.222), alone not enough for visibility (RNPDJ
  p.222); ISB = context synchronization event → side effects visible to following instructions (RWQQB
  p.268, RHMNM p.222). Inference: visible ≠ handler finished (RKLWH p.104 "finite time").
Composition errors fixed on the way: raw addresses instead of macros, pointer-cast macros inside REG32,
  "v1.5" header, line numbers overlapping line 54, uncommented new lines, DSB claimed sufficient,
  two-option C5, "pending" label for a not-yet-taken read, generic priority reason.

### 2.5d pend IRQ 39 from C — session 14, 2026-11-02
Saved file (tutor-checked; user did not send the line table — from the next edit the user sends it):
  header line 13; macros 55–58; counter 60; g_init 62; g_zero 63; uart4_putc 65–72; uart4_puts 74–80;
  SysTick_Handler 82–88 (increment 84); LP_FLEXCOMM4_IRQHandler 90–96 (comment 90–92, line 92 now "no FP, no
  peripheral access — main and GDB read the counter.", increment 95); main 98–161 (Hello 142, PRI_15 144,
  SysTick enable 146, ISER1 148, ISPR1 149, dsb 150, isb 151, if 153–157, for(;;) 159–160).
Size predictions LOCKED (10 rows). Score 3/10.
Result: Clean build 0/0, FLASH 876 B, RAMB 16 B, size text 871 data 4 bss 12 dec 887.
  objdump: main 0x168 (stop-at-main 0x16E, $pc 0x16e); ISER1 0x216–0x21B, ISPR1 0x21C–0x221, dsb 0x222,
  isb 0x226, ldr/ldr/cmp/beq 0x22A–0x231, then ldr r0/bl 0x232/0x234, b.n 0x238, else ldr r0/bl 0x23A/0x23C,
  join nop 0x240; for(;;) nop 0x242 / b.n 0x244; pad 0x246; literals 0x248–0x2B0 (27); main ends 0x2B4
  (+64 B); Reset_Handler 0x2B4; Default_Handler 0x308; uart4_puts 0x30C; strings Hello 0x338,
  "IRQ 39 taken\r\n" 0x340, "IRQ 39 not taken yet\r\n" 0x350; .text 0xE0 size 0x287 (ends 0x367);
  .data LMA 0x368; .bss LMA 0x36C.
  Terminal after RESET (no debugger): "Hello" / "IRQ 39 taken". LED 10 ON / 10 s.
  Debug launch → stop at main → Terminate while halted: no timeout.
New size rules: dsb / isb = 4 B each (f3bf 8f4f / f3bf 8f6f); -O0 if/else = cmp + beq + then (… + b.n) +
  else + join nop (2 B); string literals start 4-aligned (pad after a 15-byte string); FLASH Used = .data
  LMA end — text + data + alignment pad when text ends unaligned (876 = 871 + 4 + 1).
Grades: S1 ❌ (estimate; ≠ own S3+S4) S2 ½ (bss split missed tick.0) S3 ❌ (~ estimates) S4 ✅ S5 ½ (counter 4 B,
  tick.0 missing) S6 ½ (uart4_puts is after main) S7 ❌ (0x242) S8a ❌ (0x340) S8b ❌ (0x350) S9 ½ (no mechanism).
Weak point (again): sizes estimated instead of counted per instruction from the logged rules (5th time).

### 2.5d-2 composition accepted (rounds 1–3, session 14, 2026-11-02)
Image 2.5d, no rebuild. main 0x16E: break *0x14C (#2); clear COM3 by hand; continue → (a) 0x14C: pc, sp,
  x/8xw $sp (ReturnAddress +0x18, RETPSR +0x1C — State context at the lowest addresses of the 26-word frame,
  B3.19 p.107, measured 2.5c-2), $lr, counter, ISPR1, IABR1, ICSR; delete 2; break *0x242 (#3); continue →
  (b) 0x242: pc, sp, counter, ICSR → Terminate while halted (no free run).
Thread-context proof: LR bit 3 (D1.2.96 p.1628), ICSR.RETTOBASE bit 11, RETPSR [8:0] (D1.2.221 p.1817).
ReturnAddress table (RQLHB p.105): 0x222 = ISPR1 store done, dsb not; 0x226 = dsb done; 0x22A = isb done;
  0x22C = counter address loaded, counter not → all consistent with "IRQ 39 taken"; ≥ 0x22E = counter
  loaded before the handler → would print "not taken yet"; < 0x220 impossible (nothing pending yet).
Composition errors fixed: frame offsets +0x68/+0x6C (State context is at $sp, not above the FP area),
  "CPACR sets FPCA" (first FP instruction does, 1b.4b; FPCA = FP context active, D1.2.13), "during" an
  instruction, "later" row unsplit, main pc 0x168 (stop-at-main 0x16E — 3rd time), invented GDB command
  "shell clear_com3", end-of-run free run contradicting C5.

### 2.5d-2 where is IRQ 39 taken (image 2.5d) — session 14, 2026-11-02
Predictions LOCKED (20 rows; A3–A7 "no prediction" flagged at Lock as gradable if the log/objdump gives
  them; A8 two values → first graded). Score 7/20.
Result (raw): main 0x16E → break *0x14C (#2), continue →
  (a) pc 0x14C, sp 0x2000_FF88; frame R0 0xA, R1 0x2000_8010, R2 0x80, R3 0xE000_E204, R12 4, LR 0x321,
      ReturnAddress 0x226, RETPSR 0x0910_0000; $lr 0xFFFF_FFE9; counter 0; ISPR1 0 (read twice); IABR1 0x80;
      ICSR 0x0000_0837. delete 2; break *0x242 (#3); continue →
  (b) "Breakpoint 3, 0x00000242 in main" (print/x $pc not typed; a duplicate break *0x242 #4 typed instead);
      sp 0x2000_FFF0; counter 1; ICSR 0. COM3: "Hello" / "IRQ 39 taken". Then Terminate while halted.
Learned: IRQ 39 was taken with the dsb at 0x222 completed and the isb at 0x226 not executed
  (RQLHB p.105) → on this core the pend took effect when the DSB completed the SCS store (RSJQJ p.222,
  RBMLS p.268) — one sample, implementation behaviour; architecturally the ISB is still required
  (RNPDJ p.222: DSB alone does not guarantee visibility). Frame R2/R3 = the ISPR1 write's registers;
  stacked LR = main's stale LR (0x321 = old 0x2E1 + 0x40 shift of uart4_puts); ISPR1 → 0 at entry
  (RWYWW step 9, again). Thread entry from main: sp 0xFFF0 → 0xFF88 (26 words), RETPSR 0x0910_0000.
Grades: A1 ✅ A2 ❌ (Thread sp 0xFFF0; 26 words = 104 B) A3–A7 ❌ (log 2.5c-2 / objdump 0x21C–0x21E gave them)
  A8 ❌ (Thread frame LR slot = main's LR) A9 ❌ (0x226) A10 ❌ (0x0910_0000) A11 ❌ (E1 bit 3 = 0 — repeat of
  2.5c-2 C14) A12 ✅ A13 ❌ (RWYWW 9) A14 ✅ A15 ❌ (bit 11 — repeat of 2.5c-2 C15) B1 ✅ (stop line) B2 ❌
  (repeat of 2.5c-2 D2) B3 ✅ B4 ✅ B5 ✅.
Weak point (new, TOP): corrections from the previous step's grade line not carried into the next
  predictions (5 repeats within one hour). Process: re-read the latest "Grades" line before predicting.

### Session 14 pause (2026-11-02 23:08)
Session ended at the user's request after 2.5d-2. Board: Terminate while halted at 0x242, then unplug
  (user to confirm at session 15 intake). GDB-only state: none (new session). Image 2.5d in flash.

### Session 14 summary (2026-11-02)
Scores: 2.5c-1b 8/26; 2.5c-2 15/30 (B1 ungraded); 2.5d size 3/10; 2.5d-2 7/20.
Closed: debugger step-over on continue from a bp at the current pc (2.5c-1b contrast: ReturnAddress 0x114,
  SPREALIGN 0, resumed at 0x114); level-5 IRQ 39 does not preempt SysTick level 4 and is taken after
  SysTick's body (2.5c-2); firmware-only pend works ("IRQ 39 taken" after RESET, no debugger, 2.5d);
  IRQ 39 taken after the DSB, before the ISB (2.5d-2, one sample).
New facts: ICSR.ISRPREEMPT 0 for a pending enabled IRQ without sufficient priority (0x0043_780F);
  CYCCNT at the first SysTick entry = 0x0001_1F18 in three runs with image 2.5a
  (2.5c-1, 2.5c-1b, 2.5c-2; deterministic from reset; not measured with image 2.5d); entry from (a) to the IRQ handler's first instruction 17 cycles
  (incl. debug restart, inference); SysTick body + transition to IRQ 39 = 59 cycles; IRQ 39 handler +
  return = 41 cycles; size rules for dsb/isb/if-else/strings/FLASH pad.
Debugger: 2 Suspension Timeouts after console-continue free runs; console `interrupt` does not halt;
  leftover process blocks the probe ("0 SWD devices") → end it in Task Manager; IDE Breakpoints view is
  not updated by console `delete`; core at 0x2001_8040 at probe connect (open). End runs halted + Terminate.
Tutor corrections: 2 — (1) "interrupt → SIGINT → Terminate" rule built on one ambiguous sample;
  (2) 2.5c-2 review cited 2.5c-1b for the 48,000-cycle period (it is 2.5c-1).
Weak points this session: rows copied from the wrong earlier run (2.5c-1b: too little copying; 2.5c-2:
  copying nested values into rows the change affects); the latest Grades line not re-read (5 repeats in
  2.5d-2); "Thread baseline 0xFF88" (it is the handler sp; Thread sp 0xFFF0) ×4; back-decode skipped
  (0xFFFF_FFE1, 0x37 vs RETTOBASE 1) ×2 each; EXC_RETURN predicted in a Thread frame's LR slot ×3; sizes
  estimated with "~" (5th time); "no prediction" where the log/objdump gives the value; main pc 0x168 vs
  stop-at-main 0x16E ×3; generic/invented items in compositions (IP0–IP115, shell clear_com3, pointer
  macros, v1.5 header); line-number table never sent; address typos in pastes (0xE000E20); missing
  print/x $pc at a halt.
Strengths: compositions converged each time; discriminator designs (tick + CYCCNT; 5-row C4; 0x216/0x242
  landing bps) worked; C5 barrier reasoning with the right rule IDs; firmware pend worked first build.

## Session 15 (2026-11-03)

### Session-15 intake + image check (2026-11-03)
- learning_log.md: ## Session 14 once (line 1525), last session; session14_log_blocks.md — all 14 blocks
  present exactly once, contiguous, whitespace-normalised diff clean. Nothing missing or duplicated.
- Bench Map read at v53 → republished v54 (intake; Phase 2 chip "2.5c" → "2.6"; two open-question
  items still carried the withdrawn "interrupt → SIGINT → Terminate" rule → replaced by the session-14 rule).
- Sources = session-14 build (line table matches) → no rebuild. .c line 92 wording question → see the
  tutor correction in the 2.6 composition round-1 block.
- New debug launch → stop at main: $pc 0x16e; x/2i 0x242 = nop / b.n 0x242 → image 2.5d in flash.
- objdump -s -j .isr_vector (image 2.5d): word0 0x2001_0000, word1 0x2B5, slots 2–7/11/12/14/16–54 0x309,
  8/9/10/13 = 0, slot 15 0x115, slot 55 (0xDC) 0x14D → inference from the +0x40 shift CONFIRMED.
- Board left halted at main (stop-at-main #1 consumed). GDB-only state: none.

### Theory mid-step: tail-chaining ELI5 (session 15)
- User read DDI0553 p.127 + TRM PDF p.28, asked for an ELI5. Explained: entry = packing a suitcase
  (26 words, sp 0xFFF0 → 0xFF88), return = unpacking; tail-chain = skip unpack + repack when a waiting
  exception beats the priority being returned to (Thread 256 vs level 5 = 0xA0 = 160). RFKXX p.127 1–3
  mapped to our board; IFCGM diagram; ISJSX p.127 (tail-chaining of async exceptions is IMP DEF);
  TRM §2.7.1 PDF p.28 ("The processor supports tail-chaining"); RNMTT p.124 late arrival (mirror case).
  Why 2.5c-2 could not tell: identical frame/sp/EXC_RETURN either way → only time differs.

### 2.6 composition round 1 + SysTick_Handler objdump (session 15, 2026-11-03)
objdump --disassemble=SysTick_Handler (image 2.5d): 0x114 push {r7}; 0x116 add r7,sp,#0; 0x118–0x120
  ++tick (ldr ← 0x144, ldr, adds, ldr ← 0x144, str); 0x122–0x126 reload + cmp.w #500; 0x12A bcc.n 0x13A;
  0x12C–0x130 tick = 0; 0x132–0x138 PTOR ← 0x40000 (literal 0x148); 0x13A nop (join); 0x13C mov sp,r7;
  0x13E ldr.w r7,[sp],#4 (4 B); 0x142 bx lr; literals 0x144 = 0x2000_800C, 0x148 = 0x5009_E04C. 56 B.
Round 1 rejected: SysTick listing not from our .axf (literal 0x150 inside LP_FLEXCOMM4_IRQHandler; no
  epilogue/cmp; bx lr "0x140" = middle of ldr.w); C1 answered the end halt, .c lines 141–142 (= 148–149),
  "no GDB writes" although main's level-0 IRQ 39 is taken before the first SysTick (2.5d-2) and nothing
  re-pends it; C3 bp on bx lr = the instruction under test (step-over, possibly interrupt-masked — inference);
  C4 bp 0x14C timing vs main's own IRQ 39; C5 baselines unnamed, 8-word vs 26-word mismatch; C6 ReturnAddress
  (R, ≥1 instr) discriminates; C7 p/x $eax (x86), no bp for halt (a), C2 write missing. C2 accepted.
Tutor correction: session-14 2.5d block recorded .c line 92 as "main and GDB read the counter."; the built
  file reads "main and GDB reads the counter after the run." (comment only; image unchanged).
Weak point (again): a generic/invented listing used as a source instead of our objdump (session 10, 14).

### 2.6 composition accepted (rounds 1–6, session 15, 2026-11-03)
Question: IRQ 39 level 5 pended while SysTick level 4 is active — tail-chain (T, RFKXX p.127: no unstack,
  no restack, no background instruction) or return-to-Thread + new entry (R)? ISJSX p.127: tail-chaining of
  async exceptions is IMP DEF; TRM §2.7.1 PDF p.28: "The processor supports tail-chaining".
Image 2.5d, GDB-only. main's own level-0 IRQ 39 is taken before the first SysTick (2.5d-2) → nothing pending.
C1 writes at (a) = first SysTick entry 0x114: ISER1 NOT written (bit 7 already 1 from .c line 148, no ICER1);
  IPR9 PRI_N3 set {unsigned char}0xE000E427 = 0xA0 (level 5, D1.2.185 p.1769, log 2.2b); ISPR1
  set {unsigned int}0xE000E204 = 0x00000080. Order irrelevant while halted (no instruction executes).
C3 start (b) = 0x13C (mov sp,r7; both if-paths join at nop 0x13A); bp deleted before continue → no
  single-step (2.5c-1b). Epilogue mov + ldr.w + bx lr (0x13C–0x142) inside Δ(b→c), cost unmeasured.
C4 end (c) = 0x14C, bp set at (b) (after main's IRQ 39 already ran).
C5 rule: Δ(b→c) < 17 → (T). Reason: (R) needs ≥ one 8-word entry (2.5c-1b: 17 cycles incl. one restart;
  26-word lazy frame ≥ 8-word cost — inference) + epilogue (≥ 3, 1 cycle/instr — inference) + an unstack;
  Δ(b→c) holds one restart too. Δ ≥ 17 → undecided (unstack not separable from 41 = 8 unmeasured IRQ 39
  instructions 0x14C–0x15A + shared epilogue 0x15C–0x162 + return).
C6: ReturnAddress discriminates only (R, ≥ 1 main instruction) (RQLHB p.105); R0–R3/R12/sp, live LR, ICSR
  identical under (T) and (R, 0 instr) — evidence log 2.5d-2 (a) and 2.5c-2 (c): LR 0xFFFF_FFE9, ICSR 0x837.
Cross-check: [Δ(a→b) + Δ(b→c)] − 59 (2.5c-2 (a)→(c), one restart) = one extra restart → tests the
  "restart overhead constant" inference. SysTick_Handler image 2.5a vs 2.5d: same 0x114, 56 B, literals
  0x2000_800C / 0x5009_E04C, source 82–88 unchanged since 2.4 → identical code (inference).
Halts: main 0x16E: break *0x114 (#2), continue → (a) 0x114: pc, sp, x/8xw $sp, lr, counter 0x2000_8004,
  ISER1, ISPR1, ICSR, CYCCNT; IPR9 byte ← 0xA0, ISPR1 ← 0x80; read back IPR9 byte, ISPR1, ICSR;
  info breakpoints, delete 2, break *0x13c (#3), continue → (b) 0x13C: pc, sp, CYCCNT; delete 3,
  break *0x14C (#4), continue → (c) 0x14C: pc, sp, CYCCNT, x/8xw $sp, lr, ICSR → Terminate while halted.
  Comparators 1/1/1/1.
Composition errors fixed on the way: generated SysTick listing (literal 0x150, bx lr "0x140" mid-ldr.w);
  C1 lines 141–142 (= 148–149) ×2; "no GDB writes needed"; ISER1 "still needed"; bp on bx lr (instruction
  under test); bp 0x14C at main (main's own IRQ 39) ×2; baselines unnamed / 17 = "entry/exit" / 17 + 41
  (contains R) / symbolic overheads ×4; LR "bit 3 = 0" and ICSR "nesting" in C6; p/x $eax; shell clear_com3
  (again); missing ISPR1 write and CYCCNT read at (a); bp #2 reused at (b); "zero restarts"; "matching
  opcodes" without an opcode dump.
Weak point (new): a later round reintroduced fixes from an earlier round (bp 0x14C at main, shell
  clear_com3) → build each round from the last ACCEPTED version.

### 2.6 tail-chain vs return-then-new-entry (CYCCNT) — session 15, 2026-11-03
Predictions LOCKED (34 graded rows + 5 no-prediction). Score 13.5/34 (B3, C3, D1, D2, D4 ungraded).
Result (raw): main 0x16E → break *0x114 (#2), continue →
  (a) pc 0x114, sp 0x2000_FF68; frame R0 0x6E, R1 0x2000_8010, R2 0x500B_401C, R3 0, R12 4, LR 0x321,
      ReturnAddress 0xF0, RETPSR 0x6910_0000; $lr 0xFFFF_FFE9; counter 1; ISER1 0x80; ISPR1 0; ICSR 0x80F;
      CYCCNT 0x0001_1F18. IPR9 byte ← 0xA0 (reads 0xa0), ISPR1 ← 0x80 (reads 0x80), ICSR 0x0043_780F.
      info breakpoints #2 0x114 (hit 1); delete 2; break *0x13c (#3); continue →
  (b) pc 0x13C, sp 0x2000_FF64, CYCCNT 0x0001_1F42. delete 3; break *0x14C (#4); continue →
  (c) pc 0x14C, sp 0x2000_FF68, CYCCNT 0x0001_1F59; frame identical to (a); $lr 0xFFFF_FFE9; ICSR 0x837.
  Terminate while halted (not confirmed in the paste — confirm at session 16 intake).
Δ(a→b) 0x2A = 42; Δ(b→c) 0x17 = 23; [42 + 23] − 59 (2.5c-2) = 6.
Learned: Δ(b→c) 23 ≥ 17 → locked C5 rule: UNDECIDED. Extra halt/restart ≈ 6 cycles (inference: same
  SysTick path, code identical — inference). Inference chain (restart 6 constant; 1 cycle/instr; 26-word ≥
  8-word): epilogue + transition = 17 net; 8-word entry = 11 net → (R) would need unstack ≤ 3 cycles for
  ≥ 8 words → favours tail-chaining (TRM §2.7.1 PDF p.28), not proven (→ 2.6b). Frame/LR/ICSR identical at
  (a)/(c) (C6 confirmed); ReturnAddress unchanged 0xF0 → excludes (R, ≥ 1 main instruction) (RQLHB p.105).
  First SysTick CYCCNT 0x1_1F18 on image 2.5d too (main up to SYST_CSR store 0x210–0x214 unchanged) → 4 runs.
  SURPRISE: first SysTick (1 ms after enable) interrupted main inside uart4_putc (ReturnAddress 0xF0) while
  "IRQ 39 taken\r\n" was still transmitting (87 µs/char, 8-deep TX FIFO — inference); R0 0x6E = 'n',
  LR slot 0x321 = uart4_puts return after bl uart4_putc (2.5d-2 inference now supported); RETPSR 0x6910_0000
  = Z, C, Q, T, SFPA 1, SPREALIGN 0, IPSR 0; (b) sp 0xFF64 = push {r7} at 0x114.
  [R3 / Thread-sp decode: see the uart4_putc block — tutor correction there.]
Grades: A1 ✅ A2 ❌ (image 2.5d changed main after enable) A3 ❌ (nested 2.5c-1 (c) frame) A4 ½ A5 ❌ A6 ❌
  A7 ½ A8 ❌ (0x321; log 2.5d-2) A9 ❌ A10 ❌ (Q/SFPA, 3rd time) A11 ✅ A12 ✅ A13 ✅ A14 ✅ A15 ❌ (copied
  AFTER-pend value; 2.5c-1 (a) 0x80F) A16 ❌ (no prediction; log 0x1_1F18 deterministic) A17 ✅ A18 ✅
  A19 ❌ (ISRPREEMPT 0 at level 5, 2.5c-2 (b) — repeat of B4) B1 ✅ B2 ❌ (push {r7} at 0x114 ignored) B3 ungr.
  C1 ✅ C2 ❌ (value from A2; reason right) C3 ungr. C4 ❌ C5 ✅ C6 ❌ C7 ❌ C8 ✅ C9 ❌ C10 ❌ C11 ❌
  C12 ❌ (0xFFFF_FFED vs cited 2.5c-2 0xFFFF_FFE9; contradicts A11/C6) C13 ✅ D1/D2/D4 ungr. D3 ½.
Weak points (new): AFTER-write value copied into a BEFORE row (A15); prologue push ignored for sp inside a
  handler (B2); nested-frame values used for a Thread frame (A3–A10). Repeats: Q/SFPA, ISRPREEMPT level 5,
  EXC_RETURN miscopied, "no prediction" with a logged value.
Strengths: composition's one-sided rule gave the honest verdict; D4 cross-check yielded restart cost;
  C6 verdicts confirmed.

### uart4_putc objdump + 2.6 landing decode (session 15, 2026-11-03)
uart4_putc (image 2.5d): 0xE0 push {r7}; 0xE2 sub sp,#12; 0xE4 add r7,sp,#0; 0xE6 mov r3,r0; 0xE8 strb r3,[r7,#7];
  0xEA nop; poll loop 0xEC ldr r3 ← 0x10C (STAT 0x500B_4014), 0xEE ldr r3,[r3], 0xF0 and.w #0x800000 (TDRE),
  0xF4 cmp #0, 0xF6 beq.n 0xEC; 0xF8 ldr r2 ← 0x110 (DATA 0x500B_401C); 0xFA ldrb; 0xFC str; 0xFE nop;
  0x100 adds r7,#12; 0x102 mov sp,r7; 0x104 ldr.w; 0x108 bx lr; 0x10A pad nop; literals 0x10C, 0x110.
2.6 (a) frame decoded: ReturnAddress 0xF0 = after the STAT read (0xEE), before and.w (RQLHB p.105);
  R3 0 = raw STAT (TDRE 0, TC 0 — transmitter busy); Z 1 from the previous cmp; R0 0x6E = 'n' argument;
  R2 = DATA address from the previous character (inference). Thread sp at entry 0xFFD0 (main 0xFFF0 → puts
  −16 (non-leaf shape, not disassembled) → putc push −4, sub −12) → − 0x68 = 0xFF68, aligned → SPREALIGN 0.
Tutor correction: 2.6 review said "R3 0 = STAT & TDRE" — and.w at 0xF0 had not executed; R3 = raw STAT.
Recommendation (tutor, accepted by user): 2.6b before moving on (measure the (R) unstack cost directly).

### 2.6b composition accepted (rounds 1–4, session 15, 2026-11-03)
Purpose: measure epilogue + unstack + 1 restart (plain return, nothing pending) → two-sided rule for 2.6.
Image 2.5d, GDB-only, no writes. Proceed only if at (a): ISPR1 bit 7 = 0, counter shows main's pend taken
  (2.5d-2), ICSR VECTPENDING = 0 and ISRPENDING = 0 (D1.2.126 p.1678–1679); LPUART4 IE bits 0 (2.5b-1);
  SysTick period 48,000 ≫ window.
Start (b) 0x13C, deleted before continue (= 2.6 C3; restart overhead identical — inference).
End = bp at the stacked ReturnAddress read at (a) ($sp+0x18), set at (a): core stays in SysTick_Handler until
  bx lr → no Thread fetch of that address before the landing (precedent 2.5c-1b (d)).
Landing proofs: sp = (a) sp + 0x68 (FType 0 → 26-word extended frame, D1.2.96 p.1628–1629); live xPSR IPSR
  (B3.5 RZFHH p.74, D1.2.142 p.1707); ICSR VECTACTIVE (RETTOBASE UNKNOWN in Thread); live LR = stacked LR
  slot (RNCQN p.118 return procedure); CONTROL_S FPCA = NOT EXC_RETURN.FType (RQRWD p.119, D1.2.13 p.1480).
Rule for 2.6: (R) ⇒ Δ(b→c)_2.6 ≥ Δ_2.6b + 17 − 6 = Δ_2.6b + 11 (restart 6 from 2.6 D4 — inference;
  26-word Thread entry ≥ 8-word 17 — inference); Δ(b→c)_2.6 < Δ_2.6b + 11 ⇒ (T).
Halts: main 0x16E: break *0x114 (#2), continue → (a) 0x114: pc, sp, x/8xw $sp, lr, counter, ISPR1, ICSR,
  CYCCNT, $sp+0x18; delete 2; break *0x13c (#3); break *<RA> (#4); continue → (b) 0x13C: pc, sp, CYCCNT;
  delete 3; continue → landing <RA>: pc, sp, CYCCNT, xpsr, control_s, lr, ICSR → Terminate while halted.
  Comparators 1/2/1/1.
Composition errors fixed: ISPR1 read missing; "no other IRQs enabled" without evidence → ICSR; landing reason
  (RQLHB alone) → Handler-until-bx-lr + precedent; bp timing (a) vs (b); 26-or-8-word frame; "Thread
  baseline" sp; RETPSR rule cited for live xPSR; RETTOBASE in Thread; LR rule unnamed; C5 bound without
  Δ_2.6b and without restart count; values instead of conditions; FType 0 decoded as standard; 26 words = 100 B.

### 2.6b unstack-alone baseline (plain return to Thread) — session 15, 2026-11-03
Predictions LOCKED (29 rows). Score 9/26 (L3, D2, D3 ungraded).
User asked mid-run what "RA" means → explained (ReturnAddress = word at $sp+0x18, 7th of x/8xw).
Result (raw): main 0x16E → break *0x114 (#2), continue →
  (a) pc 0x114, sp 0x2000_FF68; frame 0x6E, 0x2000_8010, 0x500B_401C, 0, 4, 0x321, RA 0xF0, RETPSR 0x6910_0000;
      $lr 0xFFFF_FFE9; counter 1; ISPR1 0; ICSR 0x80F; CYCCNT 0x0001_1F18; $sp+0x18 = 0xF0 → conditions met.
      delete 2; break *0x13c (#3); break *0x000000f0 (#4); continue →
  (b) pc 0x13C, sp 0x2000_FF64, CYCCNT 0x0001_1F42. delete 3; continue →
  landing "Breakpoint 4, 0x000000f0 in uart4_putc (c=110 'n')": pc 0xF0, sp 0x2000_FFD0, CYCCNT 0x0001_1F57,
      xPSR 0x6900_0000, CONTROL_S 0xC, $lr 0x321, ICSR 0. Terminate (not confirmed in the paste).
Δ(a→b) 42 (= 2.6, reproducible); Δ_2.6b (b→landing) 0x15 = 21.
Learned: (R) bound for 2.6 = 21 + 17 − 6 = 32 > 23 → TAIL-CHAINING (T) decided (accepted rule). Without the
  restart-6 inference, (R) would need a restart ≥ 15 cycles. Tail-chain transition ≈ plain return + 2 cycles.
  Closes the 2.5c-2 open question; ISJSX IMP DEF settled for this core, consistent with TRM §2.7.1 PDF p.28.
  Inferences kept: restart constant; 26-word entry ≥ 8-word 17; one sample each.
  Return decoded with RWCGV p.121 (opened): State context popped → LR 0x321 = stacked LR slot (unstack proof);
  APSR/EPSR/IPSR from RETPSR → xPSR 0x6900_0000 (Z C Q T, IPSR 0; SFPA not in xPSR); CONTROL.SFPA ←
  RETPSR.SFPA → CONTROL_S 0xC (SFPA 1, FPCA 1 = NOT FType 0 per RQRWD p.119, nPRIV 0, SPSEL 0); sp 0xFFD0 =
  0xFF68 + 0x68 (Thread sp inside uart4_putc now MEASURED). RFVTL p.112: exception entry, incl. tail-chaining,
  clears CONTROL.SFPA. GDB "c=110 'n'" → R0 0x6E = character argument CONFIRMED. First SysTick CYCCNT
  0x1_1F18 — 5th run.
Grades: A1 ✅ A2 ❌ A3 ❌ A4 ✅ A5 ❌ A6 ❌ A7 ✅ A8 ❌ A9 ½ A10 ❌ A11 ✅ A12 ✅ A13 ½ A14 ❌ (after-pend value
  again) A15 ❌ (2.6 logged) B1 ✅ B2 ❌ (push {r7} again) B3 ❌ (2.6 logged) L1 ✅ L2 ❌ (own C4 said 0xFFD0)
  L3 ungr. L4 ❌ (Q/flags) L5 ❌ (contradicts own FPCA reason; nPRIV 0 = privileged) L6 ❌ (mechanism right,
  value from A8) L7 ✅ D1 ❌ (2.6 = 42) D2/D3 ungr. D4 ❌ ((T); "undecided" not an option).
Weak point (new, TOP): "unchanged from 2.6" rows copied the 2.6 PREDICTIONS, not the 2.6 RESULT line
  (11 rows) → copy from the log block's "Result (raw)" line only.
Repeats: before/after a write; prologue push; "Thread baseline 0xFFF0" (5th); Q lost; value vs own reason.
Strengths: two-sided rule decided the question; landing proofs (sp, LR, CONTROL) worked as composed.
Source refinement: return procedure = RWCGV p.121 (more precise than RNCQN p.118 cited in the composition).

### End-of-Phase-2 core_cm33.h mapping (read-only) — session 15, 2026-11-03
Source: SDK_2.x_FRDM-MCXN236 26.06 package (C:\Users\LENOVO\mcuxpresso\02\SDKPackages\…p2site_26.6.0…)
  → copied to Documents\core_cm33_sdk26.6.h (3245 lines); header NOT in any build. How the SDK was installed:
  not recorded (inference: IDE SDK installer, from the p2site folder name). Copies also inside capstone and
  example projects (frdmmcxn236_led_blinky_peripheral, frdmmcxn236_lpuart_edma_transfer) — not used.
Bases (Select-String paste): SCS_BASE 0xE000E000UL 2038; DWT_BASE 0xE0001000UL 2040; SysTick_BASE = SCS_BASE +
  0x0010 2044; NVIC_BASE + 0x0100 2045; SCB_BASE + 0x0D00 2046; _NS group SCS_BASE_NS 0xE002E000UL 2072–2077.
Members: SysTick_Type CTRL/LOAD/VAL 984/985/986 (0/4/8); SCB_Type ICSR 524 (0x004), SHPR[12] uint8_t 529
  (0x018 → [11] = 0x023 = SHPR3 PRI_15), CPACR 546 (0x088); NVIC_Type ISER[16] 487 (0x000), ISPR 491 (0x100),
  IABR 495 (0x200 → [1] = 0xE000E304), IPR[496] uint8_t 499 (0x300 → [39] = 0xE000E427); DWT_Type CYCCNT 1136.
  All 11 own addresses = base + offset. CTRL; matches 984 (SysTick), 1135 (DWT), 1452 (MPU), 1567 (SAU).
CMSIS vs DDI0553: IABR declared __IOM (R/W) — DDI0553 D1.2.182 RO; ISER/ISPR W1S not expressible (plain __IOM).
Bit macros: SysTick_CTRL_COUNTFLAG 991–992, CLKSOURCE 994–995, TICKINT 997–998, ENABLE 1000–1001; no per-IRQ
  mask — __NVIC_EnableIRQ 2358/2363: ISER[IRQn >> 5] = 1 << (IRQn & 0x1F).
SysTick_Config 3108: LOAD 3115 → NVIC_SetPriority(SysTick_IRQn, (1 << 3) − 1 = 7 → byte 0xE0, lowest) 3116 →
  VAL 3117 → CTRL = 0x7 3118–3120. Ours: RVR 138 → CVR 139 → Hello 142 → PRI_15 level 4 (0x80) 144 → CSR 146.
  Both satisfy IPPGV; both set priority before enable. TZ_SysTick_Config_NS 3137 (SysTick_NS, 3147–3149) —
  second SysTick (RXPCW); _NS functions/bases only for Secure code (__ARM_FEATURE_CMSE == 3).
Errors fixed over 4 rounds: line numbers not from the file (rounds 1–2, incl. bit-macro lines carried over
  after a flag); base macros quoted as literals; IABR1 computed as 0xE000E204 (= ISPR1); SysTick_Config
  "exactly matches" without the NVIC_SetPriority write; own PRI_15 position "before RVR"; level 4 credited to
  2.3b (it is 2.4); _NS group explained as "architectural" instead of the logged PPB _NS-view fact.
Weak point (again, TOP): citations from memory — fixed only once the tool output was pasted. Rule: line
  numbers come from a Select-String / grep paste.

### Phase 2 self-test (paper) — session 15, 2026-11-03: 3.3/5
Q1 0.75: a ✅ 0x60 · b ✅ · c ½ (0x00C3_780F + decode right; source 2.5c-1b (b) not cited) · d ½ (RRKCQ p.93
  not cited). Q2 0.75: a ½ (0x176FF/95,999; IVHDT not named) · b ✅ 0x7 · c ½ (SysTick_Config(96000), level 7;
  line 3116 missing; IPR/SHPR two answers) · d ✅ 5 ON/10 s. Q3 0.8: a ✅ 0xFFF0 → 0xFF88 · b ½ (18 = FP
  context, not "Additional FP context") · c ✅ 0xFFFF_FFE9 decode · d ½ (two RETPSR values; RA right, first
  RETPSR value 0x6910_0000 wrong — board 0x0910_0000) · e ✅ LR slot = thread R14 (0x321).
  Q4 0.5: all 12 values right; no log entries cited (asked). Q5 0.5: a ½ (bound right; "tail-chain 6 cycles"
  confuses the restart cost) · b ½ (RNPDJ p.222 / RWQQB p.268 not named) · c ½ (0; RFVTL p.112 not named).
Improvement: session-14 TOP weak points answered right (Thread vs handler sp, LR slot, EXC_RETURN decode,
  ISRPREEMPT level 3 vs 5, Q/SFPA kept). Weak point (TOP, continuing): citations dropped even when the
  question asks for them.

### Phase 2 self-test GDB check — session 15, 2026-11-03
main 0x16E → break *0x114 (#2) → 1st hit: RA 0xF0 (uart4_putc, = 2.6) → continue (bp kept) → 2nd hit:
  pc 0x114, sp 0x2000_FF88; frame R0 0xA, R1 0x2000_8010, R2 0x500B_401C, R3 0, R12 4, LR 0x321, RA 0x242,
  RETPSR 0x0910_0000; $lr 0xFFFF_FFE9; info breakpoints: hit 2 times.
  IPR9 byte ← 0x60 → reads 0x60; ISPR1 ← 0x80 → ICSR 0x00C3_780F; delete 2; break *0x14C (#3); continue →
  pc 0x14C, sp 0x2000_FF68, $lr 0xFFFF_FFF1, ICSR 0x0000_0037, SHCSR 0x0000_0800. (Terminate not confirmed.)
Confirmed: Q1 a–d (level 3 = 0x60 preempts level 4: ISRPREEMPT 1, nesting EXC_RETURN 0xFFFF_FFF1, RETTOBASE 0,
  SYSTICKACT 1, 8-word frame from aligned 0xFF88 because the bp at the current pc was deleted — 2.5c-1b);
  Q3 a, c, e and RA (2nd SysTick lands in for(;;); LR slot 0x321 = puts' last bl putc).
Q3 d RETPSR first value 0x6910_0000 ❌ (board 0x0910_0000). Self-test stays 3.3/5.
Tutor correction: Z/C = 1 inferred from uart4_puts' final cmp 0,0 — board shows Z = C = 0 at main's for(;;);
  cause open (uart4_puts never disassembled).
New fact: on image 2.5d the 1st SysTick lands in uart4_putc (0xF0), the 2nd in main's for(;;) (0x242).
PHASE 2 CLOSED (self-test 3.3/5, GDB-checked).

### Field Guide document (session 15, 2026-11-03)
User asked for an ELI5 reference of everything learned. Created Claude Docs doc "M33 Field Guide: Phases 0–2
  in Plain Words" — https://claude.ai/artifact/Hgv9YwBtgSqw28xe3czTpQ (doc id 8724fa96-262c-4178-a6a3-5f101e3bf97d,
  body node 4f013e27-65c1). 16 sections: how to use · memory map · booting · register→pin · UART · code size ·
  CYCCNT/SysTick · exceptions/NVIC · frame/EXC_RETURN/return · preempt/wait/tail-chain · barriers · debugger
  rules · own macros vs CMSIS · prediction lessons · quick reference · still open. Written from the
  continuation prompt + session-15 record, not a fresh pass over all logs. Plan: extend at the end of each phase.

### Session 15 pause (2026-11-03 19:09)
Session ended at the user's request after Phase 2 closed. Board: last run ended halted at 0x14C — Terminate
  not confirmed in any session-15 paste (2.6, 2.6b, self-test check) → confirm at session 16 intake; unplug
  before the next session. GDB-only state: none (new session). Image 2.5d in flash (unchanged since session 14).

### Session 15 summary (2026-11-03)
Scores: 2.6 13.5/34; 2.6b 9/26; Phase 2 self-test 3.3/5 (GDB-checked). Compositions: 2.6 (6 rounds),
  2.6b (4 rounds), mapping (4 rounds).
Closed: image 2.5d .isr_vector (+0x40 shift confirmed); tail-chain vs return-then-new-entry → TAIL-CHAIN
  (2.6 Δ 23 vs (R) bound 21 + 17 − 6 = 32); first-SysTick landing in uart4_putc 0xF0 (R0 'n', Thread sp
  0xFFD0 measured); debug restart ≈ 6 cycles (inference); return procedure RWCGV p.121; CMSIS mapping;
  Phase 2.
New facts: Δ(a→b) SysTick 0x114 → 0x13C = 42 (twice); epilogue → tail-chained IRQ 23; epilogue → plain return
  21; first SysTick CYCCNT 0x1_1F18 in 5 runs (images 2.5a + 2.5d); 2nd SysTick lands in for(;;); landing
  xPSR 0x6900_0000 / CONTROL_S 0xC / LR 0x321; level 3 preempts (0xFFFF_FFF1, ICSR 0x37, SHCSR 0x800).
Tutor corrections: 3 — .c line 92 wording in the session-14 log; "R3 = STAT & TDRE" (raw STAT); Z/C = 1 at
  main's for(;;) (board Z = C = 0).
Weak points this session: copying own earlier PREDICTIONS instead of RESULTS (11 rows, 2.6b); after-write values
  in before rows (2.6 A15, 2.6b A14); prologue push ignored (B2 twice); "Thread baseline 0xFFF0" (5th);
  Q/SFPA lost (3rd); generated listings and line numbers not from our files (SysTick listing, header lines
  ×2); fixed errors reintroduced in later composition rounds; symbolic rules ×4; citations missing when asked
  (self-test). Improvement: self-test values right on all session-14 TOP items.
Strengths: compositions converged; one-sided then two-sided cycle rule; landing proofs; D4 restart cross-check.

## Session 16 (2026-11-03 / 2026-11-04)

### Session-16 intake + image check (2026-11-03)
- learning_log.md: ## Session 15 once (line 1760), last session; session15_log_blocks.md — all 14 blocks
  present exactly once, contiguous, whitespace-normalised diff clean. Nothing missing or duplicated.
- Bench Map read at v60 → republished v61 (intake), v62 (image + Z/C + 3.0 issued).
- Sources = session-14 build → no rebuild.
- Terminate/unplug: last session-15 run Terminated + board unplugged (user, 2026-11-04 10:49);
  session-16 pause Terminate while halted at main went through cleanly, then unplugged (user).
- New debug launch → stop at main: $pc 0x16e; x/2i 0x242 = nop / b.n 0x242 → image 2.5d in flash.
- objdump --disassemble=uart4_puts (image 2.5d): 0x30C push {r7,lr}; 0x30E sub sp,#8; 0x310 add r7,sp,#0;
  0x312 str r0,[r7,#4]; 0x314 b.n 0x326; body 0x316–0x324 (ldr, ldrb, mov r0,r3, bl 0xE0 at 0x31C, ldr,
  adds r3,#1, str); test 0x326 ldr, 0x328 ldrb, 0x32A cmp r3,#0, 0x32C bne.n 0x316; 0x32E nop; 0x330 nop;
  0x332 adds r7,#8 (0x3708); 0x334 mov sp,r7; 0x336 pop {r7,pc}. 44 B, no literals.
- Z/C open question CLOSED: 0x3708 = ADD (immediate) T2, setflags = !InITBlock() (DDI0553 C2.4.5 p.537) →
  last flag setter before main's for(;;) = adds r7,#8: 0x2000_FFE0 + 8 = 0x2000_FFE8 → N Z C V = 0 →
  RETPSR 0x0910_0000 (2nd SysTick from for(;;), session 15) explained. main after bl: b.n / nop only.
- puts frame = push 8 + sub 8 = −16 (now objdump, was "not disassembled") → putc entry sp 0xFFE0 − 4 − 12 =
  0xFFD0 = 2.6b landing sp. bl uart4_putc at 0x31C → return 0x320|1 = 0x321 = stacked LR slot (2.5d-2/2.6
  inference now CONFIRMED by objdump).
- Tutor corrections: (1) session 15 "Z = C = 1 from uart4_puts' final cmp" — missed the flag-setting -O0
  epilogue adds. (2) Log/prompt cite CCR bit 9 RES1 as D1.2.9 p.1472 → it is p.1473; bit 0 RES1 p.1474.

### Session 16 pause (2026-11-03 22:40)
Paused at the user's request after 3.0 was issued (F1–F9), before predictions. Board halted at
  stop-at-main 0x16E → Terminate while halted, then unplug (confirmed at resume). GDB-only state:
  none. Image 2.5d in flash. Bench Map v63. Resumed 2026-11-04 10:49 (Bench Map v64).

### 3.0 fault-register audit (read-only, stop-at-main 0x16E) — session 16, 2026-11-04
Predictions LOCKED (9 rows; F5/F6 "no prediction"). Score 5/7 (F5, F6 ungraded).
Result (raw): $pc 0x16e; CCR 0xE000ED14 0x0000_0201; SHCSR 0xE000ED24 0; CFSR 0xE000ED28 0; HFSR 0xE000ED2C 0;
  MMFAR 0xE000ED34 0x2000_FFFC; BFAR 0xE000ED38 0x2000_FFFC; msplim_s 0x0; psplim_s 0x0.
Decode: CCR bits 9 (p.1473) and 0 (p.1474) RES1, DIV_0_TRP 4 = 0, UNALIGN_TRP 3 = 0 (D1.2.9 p.1474).
  SHCSR SECUREFAULTENA 19 / USGFAULTENA 18 (p.1837), BUSFAULTENA 17 / MEMFAULTENA 16 (p.1838) all 0 →
  configurable faults escalate to HardFault ("When disabled … escalate to HardFault"). CFSR (D1.2.11 p.1477)
  MMFARVALID 7 / BFARVALID 15 = 0 → MMFAR/BFAR contents not valid (D1.2.166 p.1739, D1.2.6 p.1466; TRM
  Table 3-1 PDF p.31: no reset value). MSPLIM D1.2.177 p.1757, PSPLIM D1.2.218 p.1814: 0 = no limit.
  F9 (paper): DIV_0_TRP 0 → SDIV divisor 0 → result 0, no trap (C2.4.177 p.841; E2.1.234 p.2023
  IntegerZeroDivideTrappingEnabled() = CCR.DIV_0_TRP == '1').
Grades: F1 ✅ F2 ½ F3 ½ F4 ½ (reset value + own code; boot ROM not addressed; log 1b.4b had CFSR/HFSR/SHCSR 0
  measured at for(;;)) F5 ungr. F6 ungr. F7 ✅ (1a.5a at-main value) F8 ½ (reset value; ROM not addressed;
  no earlier PSPLIM read) F9 ✅ (N).
New open question: MMFAR = BFAR = 0x2000_FFFC — shared register (DDI0553 allows it) or same latched address?
  0x2000_FFFC = top stack word (inference: main's push {r7,lr} lr slot, or a ROM leftover). Test idea: GDB-write
  one, read the other (optional).
Weak point (again): Warm-reset value used as the at-main value — the boot ROM runs after the reset (4 rows).
Strengths: all 7 values right; F5/F6 "no prediction" correctly justified by the UNKNOWN reset rule; F9 option
  answered with the right rule and page.

### 3.1a build (composition + build predictions) — session 16, 2026-11-04
Composition accepted: .c header line 14 "3.1a: …"; line 65 volatile uint32_t g_div_result; lines 161–163
  volatile uint32_t numerator = 100u; volatile uint32_t divisor = 0u; g_div_result = numerator / divisor;
  (after the if/else 155–159, blank 160, before for(;;) 165). C2 first round gave "after line 58" (= NVIC
  macro; g_zero was line 63) → fixed. C3 cited UDIV; operation is C2.4.260 p.972 (SDIV C2.4.177 p.841).
  Saved file diffed against 2.5d: 4 insertions only.
Tutor correction: line table sent before the saved file was off by +1 from main on (main 101 → 100,
  ISER1/ISPR1 151/152 → 150/151, dsb/isb 153/154 → 152/153, if/else 156–160 → 155–159).
Build predictions LOCKED (10 rows; B4 addendum 900 → 904 before build). Score 8/10.
Result (raw): Clean build 0/0; FLASH 896 B, RAMB 20 B; text 891 data 4 bss 16 dec 911. .isr_vector 0x00–0xDF;
  .text 0xE0 size 0x29B (ends 0x37A); .data VMA 0x2000_8000 LMA 0x37C; .bss 0x2000_8004 size 0x10 (LMA 0x380).
  Symbols: g_init 0x2000_8000, g_lpflexcomm4_irq_count 0x2000_8004, g_zero 0x2000_8008, g_div_result
  0x2000_800C, tick.0 0x2000_8010 (SysTick literal 0x144 = 0x2000_8010). main 0x168: push {r7,lr}; sub sp,#16;
  add r7,sp,#0; stop-at-main 0x16E; f at [r7,#12] (0x17A/0x17C/0x184); … if/else 0x22E–0x23C (no join nop);
  0x240 movs r3,#100; 0x242 str [r7,#8]; 0x244 movs r3,#0; 0x246 str [r7,#4]; 0x248 ldr r2,[r7,#8]; 0x24A
  ldr r3,[r7,#4]; 0x24C udiv r3,r2,r3 (fbb2 f3f3); 0x250 ldr r2 ← 0x2C4 (0x2000_800C); 0x252 str r3,[r2];
  for(;;) nop 0x254 / b.n 0x256; literals 0x258–0x2C4 (28, no pad). uart4_puts 0x320 (bl at 0x206/0x234/
  0x23C). Strings 0x34C / 0x354 / 0x364. SysTick_Handler 0x114–0x14B unchanged except literal 0x144.
Grades: B1 ❌ (899; "loads/stores 12" = 8; missed −2 join nop and −2 pool pad) B2 ✅ B3 ✅ B4 ❌ (904; rule right,
  value from B1) B5 ✅ B6 ✅ B7 ✅ B8 ✅ B9 ✅ (objdump; board-checked 3.1a) B10 ✅.
Rule updates (objdump, one sample): -O0 if/else join nop only when nothing follows the if/else; pool pad
  only when code ends ≡ 2 mod 4 (the 2.5d "same parity" wording was a special case).
INVALID from now on: for(;;) 0x242, uart4_puts 0x30C, tick 0x2000_800C, Thread sp in main's loop 0x2000_FFF0
  (now 0x2000_FFE8), Reset 0x2B4 / Default 0x308, strings 0x338/0x340/0x350.
Weak point (again): sizes — over-counted a group ("loads/stores 12") instead of per instruction; layout
  side effects (join nop, pool alignment) not checked.
Strengths: all addresses (B5/B6), frame size, sp, stop-at-main and the instruction choice right; B6 spotted
  that tick.0 moves.

### 3.1a divide by zero, DIV_0_TRP 0 (board) — session 16, 2026-11-04
Predictions LOCKED (12 rows; addendum before launch: P3 0x2000_FFE0 → 0x2000_FFE8, P12 reason → adds
  Z 1 C 1 T 1, value 0x6100_0000). Score 7/12.
Result (raw): launch → $pc 0x16e; x/2i 0x254 = nop / b.n 0x254 → image 3.1a. break *0x24C (#2), break *0x254
  (#3), continue → (a) pc 0x24C: r2 0x64, r3 0, sp 0x2000_FFE8, [sp+4] 0, [sp+8] 0x64, [sp+12] 0x4040_0000,
  g_div_result 0. delete 2; continue → (b) pc 0x254: r3 0, g_div_result 0, CFSR 0, HFSR 0 (read twice;
  xPSR first missing → re-read at the same halt: pc 0x254, xPSR 0x4900_0000).
Learned: UDIV by zero with CCR.DIV_0_TRP 0 → result 0, no fault recorded (C2.4.260 p.972; E2.1.234 p.2023)
  → 3.0 F9 (N) confirmed on hardware. udiv r3, r2, r3 = Rd, Rn (dividend r2 0x64), Rm (divisor r3 0).
  main frame (image 3.1a): sp 0x2000_FFE8 (B9 confirmed); [sp+4] divisor, [sp+8] numerator, [sp+12] f 3.0f.
  xPSR 0x4900_0000 = Z (movs r3,#0 at 0x244, MOV imm T1 C2.4.119 p.741–742: carry kept) + C 0 (from puts'
  adds r7,#8 at 0x346: 0x2000_FFD8 + 8, no carry) + Q + T.
Grades: P1 ❌ P2 ❌ (operands swapped; listing 0x248/0x24A) P3 ✅ P4 ½ (divisor written at 0x246, not
  unwritten) P5 ✅ P6 ❌ (f at [r7,#12]; g_div_result address is in the literal pool 0x2C4) P7 ✅ P8 ½
  (UDIV p.841 → p.972) P9 ✅ P10 ✅ P11 ✅ P12 ❌ (movs at 0x240/0x244 skipped; adds gave Z/C 1 against the
  logged N Z C V 0; Q dropped — 4th time).
Weak points (new): register roles read from the C source instead of the objdump (which ldr loads which
  slot; Rn vs Rm); a stack slot named without checking the listing's [r7,#n] users. Repeats: Q lost; a
  decode already in the log (adds → NZCV 0) contradicted; value vs own reason (P3, P12 before addendum).
Strengths: P3 sp and P7–P11 fault-state rows right; addendum discipline (both value/reason mismatches fixed
  before launch).

### 3.1b composition accepted (rounds 1–2) + image 3.1a vector table — session 16, 2026-11-04
C1 Terminate while halted → Remove All / Remove All Terminated → new launch → stop-at-main 0x16E; CCR write
  + bp while halted (order irrelevant). C2 set {unsigned int}0xE000ED14 = 0x00000211 (0x201 measured 3.0 +
  DIV_0_TRP bit 4; D1.2.9 p.1471/1473/1474). C3 nothing before continue (evidence 2.5b-2 ISER1 GDB write took
  effect on continue; mechanism + extension to CCR = inferences). C4 slot 3 offset 0x0C (RCMTC p.80, RWPRT
  p.141), escalation D1.2.233 p.1838, .S line 19 plain .word Default_Handler; bp from objdump. C5 reads:
  pc, sp, lr, xpsr, x/8xw $sp, SHCSR, HFSR, CFSR (xPSR IPSR = only read that names the exception).
Round 1 errors fixed: two options in C1 (Restart or re-launch; bp Default or udiv); C3 cited 2.2a/2.2b
  read-backs (no continue) + unlabelled mechanism; C4 "weak alias" for slot 3 + arm-none-eabi-objdump not on
  PATH; C5 predicted values inside the composition, no command list.
objdump (image 3.1a): Default_Handler 0x31C (-t); .isr_vector word0 0x2001_0000, word1 0x2C9 (Reset_Handler
  0x2C8 — inference CONFIRMED), slots 2–7/11/12/14/16–54 0x31D, 8/9/10/13 = 0, slot 15 0x115, slot 55 0x14D.
  bp for 3.1b: break *0x31C (two sources agree).
UFSR DIVBYZERO = bit 9 (D1.2.270 p.1897) = CFSR bit 25.

### 3.1b DIV_0_TRP 1, UsageFault disabled → escalated HardFault — session 16, 2026-11-04
Predictions LOCKED (16 rows; addenda before the set command: Q3 reason → Thread sp 0xFFE8 (value kept
  0x2000_FF88), Q5 → 0x6900_0003 Z C Q T IPSR 3, Q8 → 0x2000_800C, Q14 reason → SYSTICKACT). Score 6/16.
Result (raw): launch → $pc 0x16e; x/2i 0x254 nop / b.n → image 3.1a. set {unsigned int}0xE000ED14 = 0x00000211
  → reads 0x211. break *0x31C (#2), continue → "Program received signal SIGSTOP, Stopped (signal).
  Default_Handler () at startup_m33.S:117" (not "Breakpoint 2"). pc 0x31C, sp 0x2000_FF80, lr 0xFFFF_FFE9,
  xPSR 0x4900_0003; frame R0 0xA, R1 0x2000_8014, R2 0x64, R3 0, R12 4, LR 0x335, RA 0x24C, RETPSR
  0x4910_0000; SHCSR 0x4, HFSR 0x4000_0000, CFSR 0x0200_0000.
Learned: CCR.DIV_0_TRP 1 → udiv by zero → UFSR.DIVBYZERO (CFSR bit 25, D1.2.270 p.1897); USGFAULTENA 0 →
  escalated to HardFault: HFSR.FORCED (p.1671), IPSR 3, SHCSR.HARDFAULTACT (p.1842). RA 0x24C = the faulting
  udiv (synchronous; = 1b.4a/1c). GDB CCR write at stop-at-main took effect on continue (C3 inference
  supported, one sample). Frame sp 0xFFE8 → 0xFF80 (26 words; FType 0). R1 0x2000_8014 = __bss_end__ of
  image 3.1a (Reset_Handler bss loop, .S 100–106; 2.5d 0x2000_8010 same mechanism — inference). LR slot 0x335
  = puts' bl uart4_putc return (puts 0x320 + 0x14 | 1): pop {r7,pc} does not restore LR (stale-LR inference
  CONFIRMED on two images: 0x321, 0x335). RETPSR 0x4910_0000 = Z + Q + T + SFPA (D1.2.221 p.1817).
SIGSTOP (inference): DEMCR 0x011007F0 (logged at main) = TRCENA 24 + SDME 20 + VC_HARDERR 10 … VC_MMERR 4
  (DDI0553 D1.2.37 p.1522–1527; VC_HARDERR p.1525 "Halting debug trap on HardFault enabled") → halt on
  HardFault entry by vector catch, reported by GDB as SIGSTOP. Closes "DEMCR bit 20 unverified" on paper
  (bit 20 = SDME, p.1523).
At the fault halt (ungraded): DEMCR 0xE000EDFC 0x011007F0 (VC_HARDERR 10 set; also VC_CHKERR 6, D1.2.37
  p.1527 "UsageFault … alignment check error or divide-by-zero trap"); DFSR 0xE000ED30 0 — even HALTED/BKPT
  0 although halted (W1C, D1.2.38 p.1529 → inference: the debugger clears DFSR after reading the halt cause)
  → DFSR cannot discriminate. SIGSTOP = vector catch stays an inference; test: rerun without the bp.
Grades: Q1 ✅ Q2 ✅ Q3 ❌ (value kept 0xFFF0-based; own reason gave 0xFF80) Q4 ✅ Q5 ❌ (C 1; 3.1a measured
  0x4900_0000 — repeat of P12) Q6 ❌ (0xA: puts mov r0,r3 last char '\n') Q7 ❌ (bss loop end) Q8 ❌ (dividend
  0x64 at the fault; 3.1a P1) Q9 ½ (divisor, not "zero before result") Q10 ½ (no source; logged R12 4) Q11 ❌
  (0x2E1 = image 2.5a) Q12 ❌ (udiv 0x24C; 0x24A = ldr) Q13 ❌ (copied 0x0910_0000; Z) Q14 ❌ (Thread → no
  SYSTICKACT) Q15 ✅ Q16 ✅.
Weak points (repeats, TOP): frame values copied from older images/contexts (Q3/Q11/Q13/Q14); the closest
  measured run (3.1a) not used (Q5/Q8); value vs own reason (Q3, Q12). New: R0/R1 not traced to the last
  writer (puts mov r0; Reset_Handler bss loop r1).
Strengths: fault-status rows Q15/Q16, CCR value, vector-slot reasoning, EXC_RETURN all right; addenda fixed
  three value/reason mismatches before the run.

### 3.1c composition accepted (rounds 1–3, option G) — session 16, 2026-11-04
Decision: USGFAULTENA by GDB now (G); C enables + barriers later (3.1d, proposed) — one new variable per step
  (2.5b → 2.5d pattern).
C1 void UsageFault_Handler(void) { for (;;) {} } after LP_FLEXCOMM4_IRQHandler; never returns (3.1b RA 0x24C =
  faulting udiv → a return would re-fault). C2 .S line 22 slot 6 → .word UsageFault_Handler; after line 125
  .weak / .thumb_set UsageFault_Handler, Default_Handler (absent strong def → slot 6 = Default_Handler; 2.5a
  precedent). C3 SHCSR RMW set {unsigned int}0xE000ED24 = {unsigned int}0xE000ED24 | 0x00040000 (D1.2.233
  p.1836 RMW recommendation; full 32-bit decode, pages p.1836–1842). C4 CCR 0x211 (GDB writes lost on reset;
  0x201 from 3.0 + bit 4). C5 at stop-at-main (pc from new objdump): C4 + C3 + bp at the UsageFault_Handler
  symbol → reads pc/sp/lr/xpsr/frame/SHCSR/HFSR/CFSR; arrival = pc = symbol, IPSR 6, USGFAULTACT bit 3 (p.1842);
  SIGSTOP possible (VC_CHKERR). C6 .c line 15 "3.1c: UsageFault handler and vector slot 6 override"; .S line 6
  " * 3.1c: UsageFault vector override to UsageFault_Handler*/".
Errors fixed: file names with "_3" suffix; C2 line 20 (= MemManage) → 22; C3 D1.2.33 → D1.2.233, no decode
  table, plain write against the p.1836 RMW recommendation, 9 wrong field pages, missing bits 6/9/20/21/31:22;
  C5 bp 0x31C (= Default_Handler) in round 2 after a correct placeholder in round 1; C6 no text (r1), "3.1b"
  label and a .S line outside the comment (r2); pre-computed line shifts (main 98 → 99) dropped.
Weak point (again): a later round reintroduced an error (C5 bp address) — build from the last accepted item.

### 3.1c build — session 16, 2026-11-04
Saved files diffed: .c +line 15 header (stray word "before" — comment only), line 62 comment .S 100–107,
  UsageFault_Handler lines 101–105 (blank 100, main 107); .S line 6 header (*/ moved), line 23 slot 6 →
  UsageFault_Handler, lines 128–130 weak pair. First send: .c unchanged + .S slot 6 not edited → caught by diff.
Build predictions LOCKED (D1–D8). Score 1/8.
Result (raw): Clean build 0/0; FLASH 904 B, RAMB 20 B; text 899 data 4 bss 16 dec 919. Symbols: uart4_putc 0xE0
  (0x34), main 0x168 (0x160), Reset_Handler 0x2C8, Default_Handler 0x31C, uart4_puts 0x320 (0x2C),
  UsageFault_Handler 0x34C (8 B: 0x34C push {r7}; 0x34E add r7,sp,#0; 0x350 nop; 0x352 b.n 0x350).
  .isr_vector: slot 6 (0x18) = 0x34D; all other slots as image 3.1a (word1 0x2C9, Default 0x31D, 15 0x115,
  55 0x14D). main listing identical to 3.1a except string literals 0x2A4 = 0x354, 0x2BC = 0x35C, 0x2C0 = 0x36C.
  .text ends 0x462; .data LMA 0x464 (899 + 1 pad + 4 = 904).
Grades: D1 ❌ (base 2.5d 871 instead of 3.1a 891) D2 ❌ (rule right, value from D1) D3 ½ (value; listed sub sp +
  padding instead of add r7 / nop / b.n) D4 ❌ D5 ❌ D6 ½ (reason contradicts own D4/D5) D7 ❌ D8 ❌.
Confirmed (objdump -h source\frdmmcxn236_m33_scratch.o): .text.uart4_putc / SysTick_Handler /
  LP_FLEXCOMM4_IRQHandler / main Algn 2**2; .text.uart4_puts / UsageFault_Handler Algn 2**1 →
  --sort-section=alignment: 4-aligned first, then 2-aligned, source order within a group (MEASURED).
  startup_m33.o .text Algn 2**2, size 0x58 → 0x2C8 + 0x58 = 0x320 = uart4_puts (MEASURED; order within the
  4-aligned group = link order: frdmmcxn236_m33_scratch.o then startup_m33.o).
  All image-3.1a main addresses remain valid (stop-at-main 0x16E, udiv 0x24C, for(;;) 0x254, Default 0x31C).
Weak points: base value from an older image (2.5d instead of 3.1a); source order assumed despite the
  --sort-section hint and the puts precedent; a reason that contradicts the same message's other rows.

### 3.1c USGFAULTENA 1 + own UsageFault_Handler (slot 6), DIV_0_TRP 1 — session 16, 2026-11-04
Predictions LOCKED (18 rows). Score 8/18.
Result (raw): launch → $pc 0x16e; x/2i 0x34C = push {r7} / add r7,sp,#0 → image 3.1c. set CCR 0x211; SHCSR RMW
  |0x00040000 → SHCSR 0x0004_0000, CCR 0x211. break *0x34C (#2), continue → "Program received signal SIGSTOP,
  Stopped (signal). UsageFault_Handler () at …:102". pc 0x34C, sp 0x2000_FF80, lr 0xFFFF_FFE9, xPSR 0x4900_0006;
  frame R0 0xA, R1 0x2000_8014, R2 0x64, R3 0, R12 4, LR 0x335, RA 0x24C, RETPSR 0x4910_0000; SHCSR 0x0004_0008,
  HFSR 0, CFSR 0x0200_0000.
Learned: USGFAULTENA 1 → the divide-by-zero UsageFault is taken directly as exception 6 (IPSR 6, SHCSR
  USGFAULTACT bit 3 p.1842, HFSR 0 — no FORCED) → both sides of D1.2.233 p.1838 measured (3.1b vs 3.1c). Frame,
  sp, EXC_RETURN identical to 3.1b (same udiv, same Thread state); only exception number + SHCSR/HFSR differ.
  CFSR DIVBYZERO set either way. SIGSTOP again at the handler's first instruction (2nd sample; DEMCR VC_CHKERR
  bit 6 — inference: vector catch, not our bp).
Grades: E1 ✅ E2 ✅ E3 ❌ ((B); VC_CHKERR note) E4 ✅ E5 ❌ E6 ✅ E7 ❌ (Z) E8 ❌ E9 ❌ E10 ❌ E11 ✅ E12 ✅
  E13 ❌ E14 ❌ E15 ❌ E16 ❌ (USGFAULTENA from own E1 dropped) E17 ✅ E18 ✅.
Weak point (TOP, repeat of session 15): "unchanged from 3.1b" rows copied the 3.1b PREDICTIONS, not the 3.1b
  Result line (E5, E8, E9, E10, E13, E14, E15). Fix: keep the previous Result (raw) line open while predicting.
  Also: own earlier row (E1) not carried into a later row (E16).
Strengths: method ("does this step's change touch this value?") right; exception-number, HFSR and CFSR rows
  right; RMW write + read-back as composed.
Board: Terminate while halted at 0x34C → confirm at session-17 intake.

### Session 16 pause / end (2026-11-04 18:48)
Session ended at the user's request after 3.1c was graded; 3.1d (proposed) not yet issued. Image 3.1c in flash
  (sources = saved 3.1c .c/.S; .c line 15 may still carry the stray word "before" — comment only). GDB-only
  state: none. Terminate after the 3.1c run not confirmed in a paste → confirm at session 17 intake. Bench Map v66.

### Session 16 summary (2026-11-03 / 2026-11-04)
Scores: 3.0 5/7; 3.1a build 8/10, board 7/12; 3.1b 6/16; 3.1c build 1/8, board 8/18. Compositions: 3.1a (2 rounds),
  3.1b (2 rounds), 3.1c (3 rounds + 2 saved-file rounds).
Closed: Z/C at main's for(;;) (puts' flag-setting -O0 epilogue adds); puts −16 frame + stale-LR mechanism
  (pop {r7,pc} keeps LR; 0x321 / 0x335); divide by zero three ways (trap off → 0; trap + UsageFault disabled →
  HardFault FORCED; trap + enabled → own UsageFault handler, no FORCED); section placement by
  --sort-section=alignment (measured from .o Algn); DEMCR bit 20 = SDME; Terminate after session-15/16-pause runs.
New facts: CCR 0x201 / SHCSR 0 / CFSR 0 / HFSR 0 / MSPLIM_S 0 / PSPLIM_S 0 at stop-at-main; MMFAR = BFAR = 0x2000_FFFC
  (not valid); image 3.1a/3.1c addresses (stop-at-main 0x16E, udiv 0x24C, for(;;) 0x254, Thread sp 0x2000_FFE8,
  Reset 0x2C8, Default 0x31C, puts 0x320, UsageFault_Handler 0x34C, tick.0 0x2000_8010, g_div_result 0x2000_800C);
  synchronous-fault frame from main (sp 0xFF80, RA 0x24C, RETPSR 0x4910_0000, R1 = __bss_end__ 0x2000_8014).
Tutor corrections: 3 — Z/C from puts' final cmp (session 15); CCR bit 9 page p.1472 → p.1473; 3.1a pre-save line
  table off by +1 from main on.
Weak points this session: copying own earlier PREDICTIONS instead of RESULTS (TOP, 3.1c 7 rows); values from older
  images/contexts (2.5d/2.5a frame values, 0xFFF0 sp, 871 text base); register roles from C source instead of
  objdump (operand order); boot ROM ignored for at-main values (3.0); sizes by group instead of per instruction;
  a later composition round reintroduced a fixed error; value vs own reason (caught by Lock flags 7×).
Strengths: fault-status rows (CFSR/HFSR) right every run; addenda discipline; method "does this change touch this
  value?" stated correctly; vector-slot reasoning; composition loops converged and caught 3 file errors by diff.

### Session-17 intake (2026-11-04)
learning_log.md (2,247 lines) ends with the session-16 summary exactly once; 137 "###" headings, no
  duplicates; all session-16 blocks (3.0, 3.1a build/board, 3.1b composition/run, 3.1c composition/
  build/run, pause 18:48, summary) present once. No session16_log_blocks.md attached → no diff.
Saved sources = continuation prompt: .c 174 lines (UsageFault_Handler 101–105, division 168–170,
  for(;;) 172–173); line 15 "3.1c: UsageFault handler and vector slot 6 override" — stray "before"
  gone (comment only; image unaffected per session-13 rebuild check). .S 130 lines (slot 6 line 23,
  weak pair 129–130). .ld unchanged (45 lines by wc; last line has no newline).
Bench Map v68 (intake).

### Session 17 pause (2026-11-04 22:54)
Paused after intake, before the launch check. Image 3.1c in flash; GDB-only state none; no rebuild.
  Open: Terminate after the 3.1c run (halted at 0x34C) + unplug — not answered. Resume: answer that →
  new launch → print/x $pc (expect 0x16e) + x/2i 0x34C → 3.1d composition. Bench Map v69.

### Session 17 launch check (2026-11-05 11:24)
New launch → print/x $pc 0x16e; x/2i 0x34C = push {r7} / add r7,sp,#0 <UsageFault_Handler> → image
  3.1c in flash, no rebuild. Probe connected normally. (Terminate after the 3.1c run never explicitly
  answered; no leftover-process symptoms.) Bench Map v70.
3.1d composition issued (C1 macros CCR 0xE000ED14 D1.2.9 p.1471/1474, SHCSR 0xE000ED24 D1.2.233
  p.1836/1837, CFSR 0xE000ED28 D1.2.11 p.1477 · C2 CCR write form · C3 SHCSR RMW · C4 placement +
  barriers RSJQJ/RNPDJ p.222, RWQQB p.268 · C5 g_cfsr in handler · C6 UART from handler yes/no ·
  C7 header lines · C8 run plan). Addresses re-checked in DDI0553 (pdftotext) this session; also
  HFSR 0xE000ED2C (D1.2.123 p.1671).

### 3.1d composition round 1 — session 17, 2026-11-05
Accepted: C2 plain write 0x211 (3.0 measured 0x201 + DIV_0_TRP bit 4, D1.2.9 p.1474); C3 SHCSR RMW
  |USGFAULTENA (D1.2.233 p.1836/1837); C4 order CCR → SHCSR and DSB + ISB; C5 name/type/volatile;
  C6 "no UART from the handler"; C7 .S unchanged.
Fix in round 2: C1 exact line (53 = SYST_CSR_COUNTFLAG); C4 exact line (151 Hello vs 162–166 if/else —
  two places), RNPDJ misattributed (completion = RSJQJ/RBMLS; RNPDJ = DSB alone not enough; CSE:
  RHMNM p.222, RWQQB p.268), "pipeline flush" unsourced; C5 reason "asynchronous" (UsageFault here is
  synchronous, RA = udiv 0x24C) + "read by main" (handler never returns), W1C clear destroys the C8
  cross-check, raw 0xE000ED28u instead of REG32(SCB_CFSR), no exact lines; C6 hedged reason, "printed
  by main" impossible, UsageFault "low-priority" (SHPR1 = 0 at main → priority 0); C7 new header line =
  16 (not 15), no leading "* "; C8 bp at main's for(;;) unreachable, bp-1 "yes" contradicts its own
  reason, CCR/SHCSR/HFSR/CFSR reads missing, discrimination test identical for vector catch and bp,
  two termination options.

### 3.1d composition round 2 — session 17, 2026-11-05
Accepted: C4 placement after the if/else (before pre-edit line 168; up-to-else addresses unchanged),
  DSB + ISB reasoning; C5 complete (volatile reason: synchronous fault, handler parks, GDB the only
  reader; no CFSR clear — C8 cross-check; REG32(SCB_CFSR); global after g_div_result); C8 two bps
  (handler entry + handler park loop), stop-line discriminator, HFSR 0xE000ED2C (D1.2.123 p.1671),
  terminate at park bp.
Fix in round 3: C1 line 58 = NVIC_ISPR1 (not ISPR1_IRQ39_SET, which is 60) → start line wrong; mask
  macros accepted in round 1 dropped; C2 "nothing before writes CCR" clause owed; C4 RBMLS p.268 (not
  p.222), "fetch" not in RWQQB; C6 "UART unreachable" false; C7 still line 15 with "* "; C8 no halt-1
  reads, x/8xw $sp at the park loop ignores the handler prologue push.

### 3.1d composition accepted (rounds 1–3) — session 17, 2026-11-05
C1 macros after NVIC_ISPR1_IRQ39_SET (pre-edit 62–66 → post-edit 63–67; blank line kept before the IRQ-
  counter global): SCB_CCR 0xE000ED14u (D1.2.9 p.1471), SCB_CCR_DIV_0_TRP_Msk (1u << 4) (p.1474),
  SCB_SHCSR 0xE000ED24u (D1.2.233 p.1836), SCB_SHCSR_USGFAULTENA_Msk (1u << 18) (p.1837), SCB_CFSR
  0xE000ED28u (D1.2.11 p.1477). C2 REG32(SCB_CCR) = 0x00000211u (3.0 measured 0x201 + bit 4; no writer
  before the line: main, SysTick_Handler, LP_FLEXCOMM4_IRQHandler). C3 SHCSR RMW |USGFAULTENA (p.1836).
  C4 after the if/else, before the division: CCR → SHCSR → dsb (RSJQJ p.222 / RBMLS p.268) → isb
  (RNPDJ / RHMNM p.222, RWQQB p.268 quoted verbatim). C5 volatile uint32_t g_cfsr after g_div_result;
  handler: g_cfsr = REG32(SCB_CFSR); for(;;) — no W1C clear (keeps the live-CFSR cross-check). C6 no
  UART from the handler (one variable per step; GDB read is the evidence). C7 .c header line 16
  "3.1d: Self-setup of DIV_0_TRP and USGFAULTENA in C with CFSR logging", */ → 17; .S unchanged.
  C8 no GDB writes; halt 1 bp handler entry: GDB stop line (SIGSTOP vs Breakpoint N), pc, g_cfsr;
  halt 2 bp handler park loop: pc, sp, lr, xpsr, g_cfsr, x/1wx CCR / SHCSR / HFSR 0xE000ED2C / CFSR,
  x/8xw $sp+<prologue bytes from the new objdump>; Terminate while halted at halt 2.
Errors fixed across rounds: approximate lines ("around"); line 58 content; masks dropped then
  restored; "=" in #define; #defne; RNPDJ cited for completion; RBMLS page p.222 → p.268;
  "fetch"/"pipeline flush" unsourced; "asynchronous" UsageFault; "read by main"; W1C clear vs C8
  cross-check; raw address instead of macro; UsageFault "low-priority" (SHPR1 0); "UART
  unreachable"; header line 15 / "* " / embedded */ (would close the header early → stray */ =
  compile error); bp at main's unreachable for(;;); invented "info stop"; non-leaf "sub sp,#8" for a
  leaf handler.
Weak points (repeats): fixes not carried to the next round (C7 ×2); accepted parts dropped (C1 masks);
  line content from memory; invented command; function shape copied from another function.

### 3.1d saved-file checks (rounds 1–3) — session 17, 2026-11-05
Round 1: only C1 (macros 63–67) + C7 (header 16) applied; C2–C5 missing; line 66 comment source "…".
Round 2: g_cfsr line 74, handler store line 111, CCR write line 177 added; C3 SHCSR RMW + C4 dsb/isb
  still missing (without C3 → HardFault escalation like 3.1b, both handler bps never hit); no line table.
Round 3 ACCEPTED (189 lines): header 16 (*/ 17); macros 63–67; IRQ-counter global 69; g_init 71, g_zero
  72, g_div_result 73, g_cfsr 74; putc 76–83; puts 85–91; SysTick 93–99; LP_FLEXCOMM4 104–107;
  UsageFault_Handler 109–114 (store 111, for(;;) 112–113); main 116–189: IRQ-39 dsb/isb 168/169 (old
  comment "RSJQJ/RNPDJ p.222" kept), if/else 171–175, CCR = 0x211 line 177 (comment: D1.2.9 p.1474,
  3.0 0x201 + DIV_0_TRP, no other writer), SHCSR RMW 178, dsb 179, isb 180, blank 181–182, numerator
  183, divisor 184, division 185, for(;;) 187–188. .S unchanged (130 lines). Comment-only fix owed:
  line 179 "RBMLS p.222" → "p.268" (reintroduced; fix status before the build NOT confirmed).
  User line table too coarse ("177 to 189") → full table by tutor.
Weak point (repeat of 3.1c): saved file ≠ composition for 2 rounds — diff caught it before any build.

### 3.1d build — session 17, 2026-11-05
Predictions LOCKED (D1–D12; addenda D8 → 26 (from 24), D9 → 0x330, D10 wording "up"). Score 5/12.
Result (raw): Clean 0/0; FLASH 956 B, RAMB 24 B; text 951 data 4 bss 20 dec 975. .text 0x2D7 @0xE0
  (ends 0x3B6); .data LMA 0x3B8. .o Algn: putc / SysTick / LP_FLEXCOMM4 / UsageFault_Handler / main
  2**2, puts 2**1 (UsageFault_Handler 0x18 now 4-aligned: literal pool). Symbols: uart4_putc 0xE0,
  SysTick_Handler 0x114, UsageFault_Handler 0x168 (0x18), main 0x180 (0x184), Reset_Handler 0x304,
  Default_Handler 0x358, uart4_puts 0x35C (0x2C); g_div_result 0x2000_800C, g_cfsr 0x2000_8010,
  tick.0 0x2000_8014, __bss_end__ 0x2000_8018. UsageFault_Handler: 0x168 push {r7}; 0x16A add
  r7,sp,#0; 0x16C ldr r3,[pc,#8] (0x178 = 0xE000_ED28); 0x16E ldr r3,[r3]; 0x170 ldr r2,[pc,#8]
  (0x17C = 0x2000_8010); 0x172 str r3,[r2]; 0x174 nop; 0x176 b.n 0x174. main: prologue 0x180–0x184
  (push {r7,lr}; sub sp,#16; add r7) → stop-at-main 0x186; IRQ-39 dsb/isb 0x23A/0x23E; if/else
  0x242–0x254 (ldr counter 0x242, cmp 0x246, beq 0x248, then 0x24A/0x24C, b.n 0x250, else
  0x252/0x254); CCR 0x258 ldr / 0x25A movw r2,#0x211 / 0x25E str; SHCSR 0x260 ldr r3 / 0x262 ldr
  [r3] / 0x264 ldr r2 (same literal 0x2FC) / 0x266 orr.w #0x40000 / 0x26A str; dsb 0x26C; isb 0x270;
  0x274 movs r3,#100; 0x276 str [r7,#8]; 0x278 movs r3,#0; 0x27A str [r7,#4]; 0x27C ldr r2,[r7,#8];
  0x27E ldr r3,[r7,#4]; 0x280 udiv r3,r2,r3; 0x284 ldr r2 ← 0x300 (0x2000_800C); 0x286 str; for(;;)
  nop 0x288 / b.n 0x28A; literals 0x28C–0x300 (30 words; strings 0x388 / 0x390 / 0x3A0). .isr_vector:
  word0 0x2001_0000, word1 0x305, slots 2–5/7/11/12/14/16–54 0x359, slot 6 0x169, 8/9/10/13 0,
  slot 15 0x115, slot 55 0x14D.
Learned: a literal pool makes a function 4-aligned → sorted into the 4-aligned group in SOURCE
  order (handler before main, main +0x18 → stop-at-main 0x186). New main code 28 B before the udiv
  (+8 B literals after the code). Function-local static (tick.0) moves after the new global again.
Grades: D1 ✅ D2 ✅ D3 ✅ D4 ✅ D5 ✅ D6 ❌ (base = 3.1c tick.0 0x8010, not g_div_result 0x800C)
  D7 ❌ (alignment group right; source order within the group ignored) D8 ❌ (addendum 24 → 26:
  ldr-literal 4 B, sub sp,#8, nop missing) D9 ❌ (0x174) D10 ❌ (0x280: main +0x18, code 28 not 36)
  D11 ❌ (0x186) D12 ❌ (0x169).
Weak points: placement within the group (logged source-order rule); non-leaf shape for a leaf
  (repeat of C8 same hour); logged size rules overridden (ldr-literal 2 B, for(;;) nop + b.n);
  addendum made a right value wrong; base from another symbol of the older image (D6).
Strengths: D1 per-function split (main +36 = 28 code + 8 literals, handler +16) and D4 pad exact.

### 3.1d DIV_0_TRP + USGFAULTENA set in C, handler records CFSR — session 17, 2026-11-05
Predictions LOCKED (H1–H20; addenda 1–5: H2 → 0x168, H4 → 0x174, H19 → 0x280; others reasons only).
  Score 11.5/20.
Result (raw): launch → $pc 0x186; x/2i 0x168 push {r7} / add r7,sp,#0 → image 3.1d. break *0x168
  (#2, line 110), break *0x174 (#3, line 112). continue → "Program received signal SIGSTOP, Stopped
  (signal). UsageFault_Handler () at …:110": pc 0x168, g_cfsr 0. continue → "Breakpoint 3,
  UsageFault_Handler () at …:112": pc 0x174, sp 0x2000_FF7C, lr 0xFFFF_FFE9, xPSR 0x4900_0006,
  g_cfsr 0x0200_0000, CCR 0x211, SHCSR 0x0004_0008, HFSR 0, CFSR 0x0200_0000; x/8xw $sp+4
  @0x2000_FF80: R0 0xA, R1 0x2000_8018, R2 0x64, R3 0, R12 4, LR 0x371, RA 0x280, RETPSR 0x4910_0000.
Learned: firmware-only setup (CCR movw 0x211 + SHCSR RMW + DSB + ISB, 0x258–0x273) arms the trap for
  the udiv at 0x280 → UsageFault taken directly (IPSR 6, HFSR 0, USGFAULTACT); g_cfsr = live CFSR =
  DIVBYZERO → cause recorded without GDB. Entry sp 0x2000_FF80 (Thread 0xFFE8 − 0x68) → 0x2000_FF7C
  after push {r7}. R1 = __bss_end__ 0x2000_8018 (3rd image), LR slot 0x371 = puts 0x35C + 0x14 | 1
  (stale LR, 3rd image), R2 = dividend 0x64 (ldr r2,[r7,#8] 0x27C), R3 0 (ldr r3,[r7,#4] 0x27E).
  xPSR/RETPSR Z from movs r3,#0 0x278, C 0 from puts' adds. Same run: SIGSTOP at 0x168 (bp #2 there)
  vs "Breakpoint 3" at 0x174.
Grades: H1 ❌ (logged SIGSTOP-with-bp note; = 3.1c E3) H2 ✅ H3 ✅ H4 ✅ H5 ❌ (0xFF88 = old base; prologue)
  H6 ✅ H7 ❌ (Z) H8 ✅ H9 ✅ H10 ✅ H11 ✅ H12 ✅ H13 ❌ (0xA puts mov r0) H14 ❌ (__bss_end__, in own H3)
  H15 ❌ (dividend; Lock flag) H16 ✅ H17 ½ (no source) H18 ❌ (0x371; 0x2E1 = image 2.5a) H19 ✅ H20 ❌ (Z).
Weak points (repeats): logged notes not used (H1); handler sp vs prologue + old base (H5); Z dropped
  (H7/H20, 3rd step); last writers not traced, even when in own row / Lock flag (H13–H15/H18);
  addenda reword reasons without re-deriving values (5 addenda, 1 value change; Lock flagged
  invented listing lines "movs r0,#100" / "movs r1,#0", a wrong IPSR citation D1.2.19 p.1481 =
  Dn FP register, and a measurement "in this build" before any run).
Strengths: fault-status rows H8–H12 all right; H19/H16 from the listing; composition → saved-file
  → build loop caught 4 missing pieces before any run.
Board: Terminate at 0x174 confirmed; board unplugged. User chose 3.1e (time: no edit/build) over 3.2.

### 3.1e composition accepted (rounds 1–2) — session 17, 2026-11-05
E1 bp only *0x174 (safety net vs a free run into the park loop; none at 0x168). E2 at the first halt:
  stop line, pc, DEMCR 0xE000EDFC (D1.2.37 p.1522; VC_CHKERR bit 6 p.1527 — read live, not from older
  sessions), g_cfsr. E3 (1) 0x168 + SIGSTOP + VC_CHKERR set → SUPPORTS vector catch (debugger-set DEMCR
  still inference); (2) 0x174 + "Breakpoint N" → the 0x168 halt needed our bp (mechanism open);
  (3) other pc / no halt → unexpected; recover Debug view → Thread #1 → Suspend. E4 Terminate at the
  first halt. Round-1 fixes: DEMCR read added, third case added, "proving" → "supports".

### 3.1e run 1 VOID — session 17, 2026-11-05
Predictions LOCKED: P1 (B), P2 0x174, P3 DEMCR 0x011007F0 (addendum reason: debugger sets it at
  connect the same way every session; no log entry named), P4 g_cfsr 0x0200_0000.
Launch → "Temporary breakpoint 3, main ()"; break *0x174 → "Note: breakpoint 1 also set at pc 0x174"
  → Breakpoint 4. continue → SIGSTOP at 0x168. info breakpoints: #1 0x174 (keep, line 112), #2 0x168
  (keep, line 110), #4 0x174 → the 3.1d console bps (*0x168, *0x174) survived Terminate + unplug + new
  launch and were re-installed before stop-at-main. Halt at 0x168 had bp #2 under it = 3.1d
  conditions → not graded, E3 not applied. (Whether Remove All was pressed before run 1: asked; reply
  "Yes" ambiguous — confirm at session-18 intake.)
Tooling (new): console `break` bps persist across debug launches in this IDE → Breakpoints view
  Remove All (view empty) before EVERY launch; stop-at-main must say "Temporary breakpoint 1"; run
  `info breakpoints` after setting bps.

### 3.1e handler-entry halt without a bp at 0x168 — session 17, 2026-11-05
Score 0.5/4 (run 2).
Result (raw, run 2): launch → "Temporary breakpoint 1, main ()", $pc 0x186; x/2i 0x168 push {r7} / add
  r7,sp,#0 → image 3.1d. break *0x174 → Breakpoint 2 (no "also set" note); info breakpoints: only #2
  0x174. continue → "Program received signal SIGSTOP, Stopped (signal). UsageFault_Handler () at
  …:110": pc 0x168, DEMCR 0xE000EDFC 0x011007F0, g_cfsr 0.
Learned: with NO bp at the handler entry, the divide-by-zero UsageFault still halts at 0x168 →
  E3 case 1: vector catch (DEMCR VC_CHKERR bit 6, D1.2.37 p.1527 "UsageFault … divide-by-zero trap"),
  read live this session. With 3.1d (same image: "Breakpoint 3" at 0x174): our bps report
  "Breakpoint N"; vector-caught fault entries report SIGSTOP whether or not a bp is there. Closes the
  session-16 open question (supported; debugger as DEMCR writer still an inference). g_cfsr 0 at
  0x168 (store at 0x172 not run). Practical: a bp at a fault handler's first instruction is redundant
  while VC_* is set.
Grades: P1 ❌ (logged FAULT HALTS note, 3rd miss) P2 ❌ (0x168) P3 ½ (value right; no log entry) P4 ❌
  (method right — derived from P2; P2 wrong).
Board: Terminate (halted at 0x168) confirmed; board unplugged. GDB-only state none. Image 3.1d in flash.

### Session 17 end (2026-11-05 15:07)
Session ended at the user's request after 3.1e; continuation in a new chat (session 18). Image 3.1d in
  flash (sources = saved 3.1d .c 189 lines / .S 130 / .ld 45 by wc). GDB-only state none. Breakpoints
  view: user to confirm EMPTY before the next launch. Next: session-18 intake → 3.2 UNALIGN_TRP
  (proposed). Bench Map v76.

### Session 17 summary (2026-11-04 / 2026-11-05)
Scores: 3.1d build 5/12, board 11.5/20; 3.1e 0.5/4 (run 1 void). Compositions: 3.1d (3 rounds + 3
  saved-file rounds), 3.1e (2 rounds).
Closed: firmware-only fault setup (CCR 0x211 by movw + SHCSR RMW + DSB + ISB) arms the divide-by-zero
  trap; UsageFault handler records CFSR in g_cfsr (= live CFSR 0x0200_0000); SIGSTOP at fault-handler
  entry = debugger vector catch (no bp there, DEMCR 0x011007F0 VC_CHKERR live) vs "Breakpoint N" for
  our bps; placement of a function with literals (4-aligned group, source order → handler 0x168
  before main 0x180, stop-at-main 0x186); console bps persist across launches; Terminate after the
  3.1c, 3.1d and 3.1e runs.
New facts: image 3.1d map (see 3.1d build block); entry sp from main 0x2000_FF80, 0x2000_FF7C after the
  handler's push {r7}; frame R1 = __bss_end__ 0x2000_8018, LR slot 0x371, RA 0x280, RETPSR 0x4910_0000.
Tutor corrections: none on chip facts. Process note: in round 1 of C4 the tutor table wrote
  "RSJQJ / RBMLS p.268" ambiguously; the user's comment then read "RBMLS p.222" — the page is p.268.
Weak points this session: logged notes not used before predicting (FAULT HALTS — 3 misses: 3.1c E3,
  3.1d H1, 3.1e P1/P2); placement inside an alignment group (source order); leaf vs non-leaf function
  shape (sub sp,#8 — composition C8, build D8/D9, board H5); logged size rules overridden (ldr-literal
  2 B, for(;;) nop + b.n); addenda that reword reasons without re-deriving values (H: 5 addenda, 1 value
  change; D8: right value made wrong); register last writers (R0 puts mov r0, R1 __bss_end__, R2
  dividend, LR stale puts bl return); Z flag (H7/H20); base values from another symbol / older image
  (D6, H5, H18 0x2E1); saved file ≠ composition (2 rounds); fixes not carried between rounds; invented
  command ("info stop") and invented listing lines.
Strengths: fault-status rows right in every run (H8–H12); D1 size split and D4 pad exact; listing
  reading once started (H16, H19); composition/diff loop caught every file error before a build;
  3.1e decision rule with three cases.

### Session-18 intake (2026-11-05 15:18)
learning_log.md (2,463 lines) ends with the session-17 summary exactly once (line 2440); 151 "###"
  headings, no duplicates. session17_log_blocks.md (215 lines, 14 blocks): each heading once in the
  log; whole file present verbatim once, contiguous at the end → nothing missing or duplicated.
Saved sources = continuation prompt: .c 189 lines (UsageFault_Handler 109–114, store 111; CCR 177,
  SHCSR RMW 178, dsb 179, isb 180; division 183–185); line 179 reads "RSJQJ p.222 / RBMLS p.268"
  (fix present in the saved file). Line 168 comment "RSJQJ/RNPDJ p.222" still cosmetic. .S 130 lines
  (slot 6 line 23, weak pair 129–130). .ld 45 lines (wc). Bench Map v77 (intake; stale "3.1c done →
  3.1d" headline corrected to "3.1a–3.1e done → 3.2").

### Session 18 launch check (2026-11-05 18:45)
Remove All → new launch → "Temporary breakpoint 1, main () at …:118"; info breakpoints: none;
  print/x $pc → $2 = 0x186; x/2i 0x168 = push {r7} / add r7,sp,#0 <UsageFault_Handler> → image 3.1d
  in flash, no rebuild. No persisted console bps this launch.
3.2 composition issued (C0 trap-off first? · C1 target address · C2 access instruction/size ·
  C3 fate of the division · C4 CCR value + decode · C5 SHCSR · C6 handler record · C7 macros/header
  lines · C8 run plan). Sources opened (pdftotext): CCR UNALIGN_TRP bit 3 D1.2.9 p.1474 (0 = LDR/LDRH/
  STR/STRH unaligned permitted; 1 = any unaligned → UNALIGNED UsageFault; multiples/exclusives always
  fault; banked); B7.6 p.228 RCWNS (always-faulting list incl. LDRD/STRD, LDM/STM, PUSH/POP multiple,
  exclusives), RMHCM (UNALIGN_TRP 1: LDR{T}/STR{T} non-word, LDR{S}H{T}/STRH{T}/TBH non-halfword),
  RWCVX (Device accesses always aligned), RRNDS (synchronous UNALIGNED UsageFault), RLPVP; UFSR
  UNALIGNED bit 8 D1.2.270 p.1898 (sticky, Warm reset 0); DEMCR VC_CHKERR bit 6 D1.2.37 p.1527
  ("alignment check error or divide-by-zero trap"). Bench Map v78.

### Session 18 intake answers (2026-11-05 18:49)
(a) Breakpoints view empty at launch → closed. (b) Remove All WAS pressed before 3.1e run 1 → the IDE
  view's Remove All did not clear the persisted console bps in session 17; in session 18 3.1e run 2's
  console bp *0x174 did not persist — cause of the difference open; rule kept: info breakpoints after
  every launch. (c) saved .c line 179 = "RSJQJ p.222 / RBMLS p.268"; timing vs the 3.1d build unknown
  — comment only, image unaffected (session-13 rebuild check) → closed. (d) first GDB print is always
  $2 → $1 consumed at launch by the IDE (inference) → normal. Bench Map v79.

### 3.2 composition round 1 — session 18, 2026-11-05
Scope fixed: this composition = 3.2a (trap OFF); 3.2b composed after 3.2a results.
Accepted: C0 trap-OFF first (3.2a); C2 word LOAD via a volatile pointer; C3 remove the division;
  C5 keep SHCSR RMW |USGFAULTENA; C6 keep g_cfsr = REG32(SCB_CFSR); C7 .S unchanged.
Fix in round 2: C0 proof method + base = 3.0 measured CCR (not reset value); C1 "such as/e.g." (one
  address), &g_zero + 1 = +4 bytes (pointer arithmetic on unsigned int *) → aligned, 0x2000_8005 =
  inside g_lpflexcomm4_irq_count (g_zero 0x2000_8008 in 3.1d), memory type from DDI0553 B8.1 RFQSD
  p.265 not RM Table 16/17, word load spans two objects — name both + why known, address relative to
  a symbol; C2 g_bss_array not in our file, result in a local, "guarantees" unsourced → objdump; C3
  "or comment out" (delete rule) + fate of numerator / divisor / g_div_result / DIV_0_TRP mask; C4 two
  values → one for 3.2a; C5 citation + dsb/isb; C6 predicted values in a composition; C7 no line
  numbers/text, line 168 undecided; C8 bp at handler entry unreachable in 3.2a (free run → Suspend
  timeout risk) and redundant under vector catch → bp after the load + exact read list.
New source opened: DDI0553 B8.1 RFQSD p.265 (default system address map). Bench Map v80.

### 3.2a composition round 2 — session 18, 2026-11-05
Accepted: C1 address = byte offset +1 from g_zero via a byte-pointer cast, Normal memory per B8.1
  RFQSD p.265 (MPU never enabled by our code); C2 g_unaligned_val = *(volatile uint32_t *)((uint8_t *)
  &g_zero + 1) into a new volatile global; C3 delete numerator / divisor / g_div_result /
  SCB_CCR_DIV_0_TRP_Msk; C4 keep the CCR write at 0x201 (3.0 measured base); C5 SHCSR RMW + dsb/isb
  kept; C6 unchanged; C7 UNALIGN_TRP mask in the old mask slot (unused), .S unchanged; C8 no handler
  bp, bp at main's for(;;) (objdump address), Terminate.
Fix in round 3: g_zero ≠ 0 at the load (main line 118 at the time: g_zero = g_init) and next object ≠
  g_div_result (deleted in C3); predicted value ("0") in a composition; .S bss loop = lines 101–107;
  "D1.2.8" = BPIALL; "e.g." in a decision; C2 placement; C4 new CCR comment; C7 header must ADD a line
  (keep 16), no embedded "/*" (-Wall → -Wcomment), */ moves; line 168 = 2.5d IRQ-39 dsb; "around line
  74"; per-item line table; C8 x/ type unsigned char, dump from &g_zero covering both objects, print/x.
Sources opened: B7.5 Endianness p.225 (ICTVV figure); AIRCR ENDIANNESS bit 15 D1.2.3 p.1459 (0 =
  little-endian; AIRCR 0xFA05_0000 measured log 2.1). Bench Map v81.

### 3.2a composition accepted (rounds 1–3) — session 18, 2026-11-05
C0 trap OFF first; proof = new volatile global g_unaligned_val read by GDB; base = 3.0 measured CCR
  0x201. C1 (volatile uint32_t *)((unsigned char *)&g_zero + 1); Normal memory per DDI0553 B8.1 RFQSD
  p.265 (MPU never enabled by our code), RLPVP p.228; the 4 bytes span g_zero (last writer main
  g_zero = g_init) and g_cfsr (next .bss object by definition order after deleting g_div_result;
  zeroed by Reset_Handler .S 101–107; written only by UsageFault_Handler). C2 load in main after the
  isb, replacing the division (objdump to confirm one LDR). C3 delete numerator, divisor,
  g_div_result, SCB_CCR_DIV_0_TRP_Msk. C4 keep the CCR write = 0x201 (bits 9, 0 RES1 p.1473/p.1474;
  DIV_0_TRP 0; UNALIGN_TRP 0). C5 SHCSR RMW + dsb/isb kept (D1.2.233 p.1837–1838; 3.1b/3.1c). C6
  handler unchanged. C7 header line 17 + */ 18; SCB_CCR_UNALIGN_TRP_Msk (1u << 3) (unused);
  g_unaligned_val after g_cfsr; line 168 untouched; .S unchanged. C8 no handler bp; bp at main's
  for(;;), info breakpoints, pc, print/x g_unaligned_val, x/1wx CCR 0xE000ED14 / CFSR 0xE000ED28 /
  HFSR 0xE000ED2C, x/16xb &g_zero; Terminate at the halt.
Errors fixed across rounds: "such as/e.g." (one address); &g_zero + 1 = +4 bytes on unsigned int *;
  0x2000_8005 inside the IRQ counter; RM memory map for an Arm memory type; undefined g_bss_array;
  "or comment out"; two CCR values; bp at an unreachable handler and redundant under vector catch;
  g_zero assumed 0; g_div_result as neighbour after deleting it; predicted value in a composition;
  .S lines 100–106; "D1.2.8" = BPIALL; header text with embedded */ and /*; line 168 relabelled
  "3.2a"; "around"/"~" line numbers; post-edit table ignoring the +1 header shift.
Weak points (repeats): embedded comment delimiters (3.1d C7 repeat); line numbers not re-derived
  after an insertion; predicted values inside a composition.

### 3.2a saved-file checks (rounds 1–2) — session 18, 2026-11-05
Round 1 (185 lines): load line (C2) missing — the image would not perform the access; stray ")" in
  the CCR comment; no line table; blank line moved (cosmetic).
Round 2 ACCEPTED (187 lines): header 17 "3.2a: Unaligned word access with UNALIGN_TRP = 0", */ 18;
  SCB_CCR 64, SCB_CCR_UNALIGN_TRP_Msk (1u << 3) 65, SCB_SHCSR 66, USGFAULTENA mask 67, SCB_CFSR 68;
  g_lpflexcomm4_irq_count 70, g_init 72, g_zero 73, g_cfsr 75, g_unaligned_val 76; putc 77–84; puts
  86–92; SysTick 94–100; LP_FLEXCOMM4 105–108; UsageFault_Handler 110–115 (store 112, for(;;) 113–114);
  main 117–187: g_zero = g_init 119, CCR = 0x00000201u 178, SHCSR RMW 179, dsb 180, isb 181,
  g_unaligned_val = *(volatile uint32_t *)((unsigned char *)&g_zero + 1) 183, for(;;) 185–186. .S 130
  / .ld 45 unchanged. Line table by tutor (user table not sent). Cosmetic, left: line 70 ".S lines
  100–107", line 169 old citation.
Weak point (repeat): saved file ≠ composition on the first send (core load line dropped); line
  table not sent twice.

### 3.2a build — session 18, 2026-11-06
Predictions LOCKED (B1–B14; Lock flag B14 reason 0x34C vs own B8 → addendum B14 → 0x169, value
  re-derived). Score 9.5/14.
Result (raw): Clean 0/0; FLASH 948 B, RAMB 24 B; text 943 data 4 bss 20 dec 967. .text 0x2CF @0xE0
  (ends 0x3AF); .data LMA 0x3B0. .o Algn: putc / SysTick / LP_FLEXCOMM4 / UsageFault_Handler / main
  2**2, puts 2**1. Symbols: SysTick_Handler 0x114, LP_FLEXCOMM4_IRQHandler 0x14C, UsageFault_Handler
  0x168 (0x18, unchanged; literal 0x17C now 0x2000_800C), main 0x180 (0x17C), Reset_Handler 0x2FC,
  Default_Handler 0x350, uart4_puts 0x354 (bl target); g_init 0x2000_8000, irq count 0x8004, g_zero
  0x8008, g_cfsr 0x800C, g_unaligned_val 0x8010, tick.0 0x8014, __bss_end__ 0x8018. main: push {r7,lr};
  sub sp,#8; add r7,sp,#0 → stop-at-main 0x186; f at [r7,#4] (0x192); IRQ-39 dsb/isb 0x23A/0x23E;
  if/else 0x242–0x254; CCR 0x258 ldr / 0x25A movw r2,#0x201 / 0x25E str; SHCSR 0x260–0x26A (literal
  0x2F0 shared); dsb 0x26C; isb 0x270; 0x274 ldr r3 ← 0x2F4 (0x2000_8009); 0x276 ldr r3,[r3,#0]
  (unaligned LDR); 0x278 ldr r2 ← 0x2F8 (0x2000_8010); 0x27A str r3,[r2,#0]; for(;;) nop 0x27C / b.n
  0x27E; literals 0x280–0x2F8 (31 words). Strings 0x380 / 0x388 / 0x398. .isr_vector: word0
  0x2001_0000, word1 0x2FD, slots 2–5/7/11/12/14/16–54 0x351, slot 6 0x169, 8/9/10/13 0, slot 15
  0x115, slot 55 0x14D.
Learned: GCC folds &g_zero + 1 into one literal (0x2000_8009) at -O0 — no add. The load = 8 B code
  + 2 literals; deleting the division removed 20 B + 1 literal (net −8). Deleting two locals shrinks
  main's frame sub sp,#16 → #8 (Thread sp in main becomes 0x2000_FFF0).
Grades: B1 ❌ (−6; real −8) B2 ✅ B3 ✅ B4 ❌ (pad rule: 943 + 4 + 1) B5 ✅ B6 ✅ B7 ✅ B8 ✅ B9 ✅
  B10 ❌ (copied 16; own edit deleted two locals) B11 ✅ B12 ½ (instruction right; "add 1" reason —
  folded literal) B13 ❌ (0x27C; cascade of B1) B14 ✅ (addendum).
Weak points (repeats): "unchanged" rows not checked against own edit (B10); logged size rules
  overridden (ldr-literal 2 B; FLASH pad rule). Strengths: placement rows B6–B9/B11/B14 all right.

### 3.2a unaligned LDR with UNALIGN_TRP = 0 — session 18, 2026-11-06
Predictions LOCKED (R1–R13; Lock flags R3/R10/R11/R13; addenda: R3 → 0x0012_3456, R10 → 0x2000_FFE8;
  R11 / R13 reasons re-worded twice, values kept). Score 8.5/13.
Result (raw): launch "Temporary breakpoint 1, main () at …:119"; break *0x27C → Breakpoint 2 (line
  185); info breakpoints: only #2. continue → "Breakpoint 2, main () at ../source/
  frdmmcxn236_m33_scratch.c:185": pc 0x27C, g_unaligned_val 0x123456, g_zero 0x12345678, g_cfsr 0,
  CCR 0x201, SHCSR 0x0004_0000, CFSR 0, HFSR 0; x/16xb &g_zero: 78 56 34 12 | 00 00 00 00 | 56 34 12
  00 | 01 00 00 00 (tick.0 = 1); sp 0x2000_FFF0, r2 0x2000_8010, r3 0x0012_3456, xPSR 0x0900_0000.
Learned: with UNALIGN_TRP 0, the LDR at 0x276 from 0x2000_8009 performs the access (RLPVP p.228; CCR
  D1.2.9 p.1474) — bytes 0x8009–0x800C (56 34 12 | 00) assembled little-endian (B7.5 p.225,
  AIRCR.ENDIANNESS 0) = 0x0012_3456; no UNALIGNED flag, no fault. Thread sp in main = 0x2000_FFF0 on
  image 3.2a. xPSR Q + T only: last flag setter = uart4_puts' adds r7,#8 (via bl 0x24C); NOP
  C2.4.130 p.770 does nothing. One SysTick before the halt (tick 1 — timing inference).
Grades: R1 ½ (file/line) R2 ✅ R3 ✅ R4 ½ (line 118 → 119) R5 ✅ R6 ½ (177 → 178) R7 ½ (178 → 179, no
  base) R8 ✅ R9 ✅ R10 ❌ (sub sp,#16 vs measured B10 #8) R11 ❌ (value not re-derived, 3 addenda)
  R12 ✅ R13 ❌ (3.1a Z copied; its movs deleted; nop named as flag setter).
Weak points (repeats): addenda re-word reasons without re-deriving values (R11 ×3); values from an
  older image / older step (R10 frame, R13 Z); line numbers not re-counted after the header insert.
Strengths: R3 derivation (bytes + objects + endianness, cited); fault-status rows R5/R8/R9 right.
Board: Terminate at 0x27C confirmed (user).

### 3.2b composition accepted (rounds 1–2) — session 18, 2026-11-06
D1 post-edit line 179 REG32(SCB_CCR) = 0x00000209u; comment "D1.2.9 p.1474: 3.2a measured 0x201 +
  UNALIGN_TRP = 1"; bits 9/0 RES1 (p.1473/p.1474), DIV_0_TRP 0 (no division left), UNALIGN_TRP 1
  (p.1474). D2 SCB_CCR_UNALIGN_TRP_Msk kept unused; edited lines 18, 19, 179 only. D3 header line 18,
  */ 19 (text sent twice with a leading "* "; plain in the file). D4 no bp at 0x168 (vector catch),
  own hardware bp *0x174. D5 halt 1 0x168: stop line, pc, CFSR/HFSR/SHCSR/CCR, g_cfsr,
  g_unaligned_val, x/8xw $sp; halt 2 0x174: same + x/8xw $sp+4 (push {r7} at 0x168). D6 Terminate
  at 0x174.
Round-1 fixes: line 177 → 179 (CCR was 178 in 3.2a, +1 header); comment base; bit-4 reason; one D2
  option; "software" → hardware bp; predicted values removed from the read list; halt-2 frame offset
  +4.
Weak points (repeats): line numbers not re-derived after an insert (3rd); predicted values in a
  composition (2nd this session); header "* " format (3rd).

### 3.2b saved-file check — session 18, 2026-11-06
Round 1 ACCEPTED (188 lines; diff vs 3.2a = the 3 agreed edits): header line 18 "3.2b: Unaligned word
  access with UNALIGN_TRP = 1" (plain text), */ 19; CCR line 179 = 0x00000209u. Post-edit: macros
  65–69; irq count 71, g_init 73, g_zero 74, g_cfsr 76, g_unaligned_val 77; UsageFault_Handler 111–116
  (store 113, for(;;) 114–115); main 118–188 (g_zero = g_init 120, CCR 179, SHCSR 180, dsb 181, isb
  182, load 184, for(;;) 186–187). .S / .ld unchanged. Line table by tutor (user table not sent —
  3rd time).

### 3.2b build — session 18, 2026-11-06
Predictions LOCKED (E1–E10, no Lock flags). Score 8.5/10.
Result (raw): Clean 0/0; FLASH 948 B, RAMB 24 B; text 943 data 4 bss 20 dec 967 — identical to 3.2a.
  main 0x180 (0x17C): CCR 0x258 ldr r3 ← 0x2EC / 0x25A movw r2,#521 (0x209) / 0x25E str; SHCSR
  0x260–0x26A; dsb 0x26C; isb 0x270; 0x274 ldr r3 ← 0x2F4 (0x2000_8009); 0x276 ldr r3,[r3,#0]; 0x278
  ldr r2 ← 0x2F8 (0x2000_8010); 0x27A str; for(;;) nop 0x27C / b.n 0x27E. UsageFault_Handler 0x168
  (park nop 0x174 / b.n 0x176, literals 0x178 CFSR / 0x17C g_cfsr 0x2000_800C). Symbols as 3.2a.
  .isr_vector identical to 3.2a (slot 6 0x169).
Learned: changing a movw immediate (0x201 → 0x209) changes no size or address.
Grades: E1–E4 ✅ E5 ❌ (0x258 = the CCR ldr; movw 0x25A) E6 ✅ E7 ✅ E8 ½ (reason cited the 3.1c map,
  handler 0x34C there) E9 ✅ E10 ✅.

### 3.2b unaligned LDR with UNALIGN_TRP = 1 — session 18, 2026-11-06
Predictions LOCKED (H1–H23; Lock flag H9 arithmetic → addendum H9 → 0x2000_FF88, H21 → 0x2000_FF84).
  Score 17.5/23.
Result (raw): launch "Temporary breakpoint 1, main () at …:120", $pc 0x186; break *0x174 →
  Breakpoint 2 (line 114); info breakpoints: only #2. continue → "Program received signal SIGSTOP,
  Stopped (signal). UsageFault_Handler () at …:112": pc 0x168, CFSR 0x0100_0000, HFSR 0, SHCSR
  0x0004_0008, CCR 0x209, g_cfsr 0, g_unaligned_val 0, sp 0x2000_FF88; frame R0 0xA, R1 0x2000_8018,
  R2 0xE000_ED24, R3 0x2000_8009, R12 4, LR 0x369, RA 0x276, RETPSR 0x0910_0000. continue →
  "Breakpoint 2, UsageFault_Handler () at …:114": pc 0x174, g_cfsr 0x0100_0000, CFSR 0x0100_0000,
  sp 0x2000_FF84, lr 0xFFFF_FFE9, xPSR 0x0900_0006; x/8xw $sp+4 @0x2000_FF88 = same frame.
Learned: CCR.UNALIGN_TRP 1 (0x209, D1.2.9 p.1474; RMHCM p.228) → the LDR at 0x276 from 0x2000_8009
  raises UsageFault directly (USGFAULTENA set; IPSR 6, HFSR 0); CFSR = UFSR.UNALIGNED bit 8 =
  0x0100_0000 (D1.2.270 p.1898); synchronous → ReturnAddress = the faulting LDR 0x276 (RRNDS p.228);
  the store at 0x27A never ran → g_unaligned_val 0; vector catch VC_CHKERR covers the alignment check
  (D1.2.37 p.1527) — SIGSTOP at 0x168 (5th run). Entry from Thread sp 0x2000_FFF0 → 0x2000_FF88
  (26 words, FPCA 1), 0xFF84 after push {r7}. Frame R2 = 0xE000_ED24 (last writer ldr r2 at 0x264,
  SHCSR RMW), LR slot 0x369 (puts 0x354 + 0x14 | 1), RETPSR 0x0910_0000 (N Z C V 0 from puts' adds
  r7,#8; Q, T, SFPA).
Grades: H1 ✅ H2 ✅ H3 ✅ H4 ✅ H5 ✅ H6 ½ (line 178 → 179) H7 ✅ H8 ✅ H9 ✅ H10 ✅ H11 ✅ H12 ❌
  (stopped at movw 0x25A; ldr r2 0x264 later) H13 ✅ H14 ✅ H15 ❌ (3.1d 0x371 copied; puts moved
  to 0x354) H16 ✅ H17 ❌ (Z copied from 3.1d; movs deleted — repeat of 3.2a R13) H18 ❌ (bp #2 per
  own info breakpoints; file/line) H19 ✅ H20 ✅ H21 ✅ H22 ✅ H23 ❌ (Z).
Weak points (repeats): "copied from 3.1d" rows not checked against this step's own edits (LR slot,
  Z — 2nd time in one day); register last writer stopped one writer early (R2). Strengths: FAULT
  HALTS note applied (H1 right after 3 misses); fault-status rows all right; sp arithmetic fixed when
  flagged.
3.2 (UNALIGN_TRP) CLOSED. Open: Terminate at 0x174 — not confirmed.

### Session 18 end (2026-11-06 16:33)
Session ended at the user's request after 3.2b; continuation in a new chat (session 19). Image 3.2b in
  flash (sources = saved 3.2b .c 188 lines / .S 130 / .ld 45 by wc). GDB-only state none. Terminate
  after the 3.2b run (halted at 0x174): NOT confirmed — ask at session-19 intake. Next: session-19
  intake → launch check (pc 0x186, x/2i 0x25A) → 3.3 MSPLIM_S / STKOF (proposed). Bench Map v100.

### Session 18 summary (2026-11-05 / 2026-11-06)
Scores: 3.2a build 9.5/14, board 8.5/13; 3.2b build 8.5/10, board 17.5/23. Compositions: 3.2a
  (3 rounds + 2 saved-file rounds), 3.2b (2 rounds + 1 saved-file round).
Closed: unaligned word LDR from Normal memory (0x2000_8009) with UNALIGN_TRP 0 completes (value
  0x0012_3456, little-endian, spans two .bss objects) and with UNALIGN_TRP 1 raises an UNALIGNED
  UsageFault (CFSR 0x0100_0000, RA = the LDR, destination never written); vector catch also covers the
  alignment check; intake questions (Remove All pressed before 3.1e run 1; line-179 comment; $2).
New facts: image 3.2a/3.2b map (see build blocks); Thread sp in main 0x2000_FFF0 (sub sp,#8); fault
  entry sp 0x2000_FF88; frame R2 0xE000_ED24, LR slot 0x369, RETPSR 0x0910_0000; GCC folds constant
  address arithmetic into one literal at -O0.
Tutor corrections: none on chip facts.
Weak points this session: rows copied from an older image without checking this step's edits
  (frame after deleting locals, Z after deleting movs, LR slot after puts moved — 5 rows); register
  last writer stopped early (H12); addenda changing reasons but not values (R11 ×3); line numbers off
  by one after header inserts (3×); size counting (removed literals, new literals, FLASH pad); asked
  instruction vs neighbour (E5); compositions with predicted values (2×), hedged options, header
  "* "/"/*" format (3×); saved file missing the core line (3.2a round 1); line tables not sent (3×).
Strengths: FAULT HALTS applied (3.2b H1); all fault-status rows right in both steps; placement rows
  right; endianness derivation (3.2a R3); arithmetic fixed when flagged (H9/H21).

### Session 19 intake (2026-11-06 17:01)
learning_log.md (2,695 lines) ends with the session-18 summary exactly once (line 2677); 166 "###"
  headings, no duplicates. session18_log_blocks.md (231 lines, 15 blocks): each heading once in the
  log; whole file present verbatim once, contiguous at the end (from line 2465) → nothing missing or
  duplicated.
Saved sources = continuation prompt: .c 188 lines (header 3.2a 17 / 3.2b 18 / */ 19; macros 65–69;
  g_zero 74, g_cfsr 76, g_unaligned_val 77; UsageFault_Handler 111); .S 130 (slot 6 line 23, weak pair
  129–130); .ld 45 (wc). Bench Map v100 read (headline current) → v101 (intake entry, trail, footer).
Asked: (a) 3.2b Terminate at 0x174 + unplug; (b) Breakpoints view empty.

### Session 19 launch check + 3.3 issued — 2026-11-06 17:36
Intake answers: (a) 3.2b run Terminated at 0x174 + board unplugged: yes; (b) Breakpoints view empty:
  yes. Launch: "Temporary breakpoint 1, main () at ../source/frdmmcxn236_m33_scratch.c:120";
  info breakpoints none; print/x $pc → $2 = 0x186; x/2i 0x25A = movw r2,#521 @ 0x209 / str r2,[r3,#0]
  → image 3.2b in flash, no rebuild.
3.3 (STKOF via MSPLIM_S) sources opened (pdftotext): B3.21 p.115–117 RXQDS, IKDPG, RTCXN, RDKSR,
  RZLZG (entry violation → STKOF, SP = limit, no pushes below), RGGRH, RBRLT (MSR to SP/limit not
  checked), IBJHX, IRRDX, RQFPF, IZKSV (limit above SP → next SP-modifying instruction faults), IDSJN,
  RQMRP, RBRCX; B3.8 RMQVJ p.79; B3.19 RVNSK p.108; B3.24 ILBGQ/RNMTT/RMRTR/RGDNT p.124 (derived
  exceptions, escalation/lockup); B3.33 RVKTX/RQSSB/RGJJG p.148; MSPLIM D1.2.177 p.1757 (LIMIT 31:3,
  Warm reset 0, banked); CCR STKOFHFNMIGN bit 10 p.1473; UFSR STKOF bit 4 p.1898; MRS C2.4.125 p.755 /
  MSR (register) C2.4.126 p.760–762 (SYSm 00001010 MSPLIM; Secure → MSPLIM_S.LIMIT = R[n][31:3];
  Rn 13/15 UNPREDICTABLE); DEMCR VC_INTERR bit 9 p.1526 ("stack violations and context stacking"),
  VC_CHKERR bit 6 p.1527 (alignment + divide-by-zero only). Composition C0–C8 issued. Bench Map v102.

### 3.3 composition round 1 — session 19, 2026-11-06 19:00
Accepted: C0 delete the 3.2b load line + CCR back to 0x00000201u (3.0 measured base); C5 g_cfsr =
  REG32(SCB_CFSR) unchanged; C6 header text "3.3: Stack limit checking with MSPLIM".
Fix in round 2: C0 CCR comment text + fate of g_unaligned_val / SCB_CCR_UNALIGN_TRP_Msk; C1 operand
  "limit" undefined (C local → main's frame changes, Thread sp 0xFFF0 no longer valid), empty clobber
  ": )", barrier "per architectural rules" unsourced, placement after SYST_CSR = 0x7 (SysTick entry is
  a checked frame creation, RDKSR p.115); C2 no value + "e.g."; C3 two options; C4 restates the
  question; C6 macros unnamed; C7 "entry or park loop"; C8 halts per read + exact frame-dump command.
Method given with different numbers (sp 0x2000_A010, L 0x2000_A008, push of 12 B). Bench Map v103.

### 3.3 composition round 2 — session 19, 2026-11-06 19:38
Accepted: C0 delete load + g_unaligned_val + SCB_CCR_UNALIGN_TRP_Msk, CCR 0x201; C1 __asm__ volatile
  ("msr msplim, %0" : : "r" (0x2000FFE0)); no barrier (untested, no rule opened); after UART init,
  before SYST_RVR; C5; C6 macros none; C7 no bp at 0x168 + bp at park loop (provisional); C8 provisional.
Fix in round 3: C2 reason contradicts IKDPG (sub sp,#8 lands ON L) + RZLZG (entry rule) cited for an
  instruction; C3 "(or sub sp,#8)"; C4 no analysis; C6 header "* " (4th); C0 exact comment. Bench Map v104.

### 3.3 composition round 3 — session 19, 2026-11-06 22:13
Accepted: C0 comment "D1.2.9 p.1474: 3.0 measured 0x201; UNALIGN_TRP = 0"; C2 L = 0x2000_FFE0 (puts
  push {r7,lr} → 0xFFE8, sub sp,#8 → 0xFFE0 = L allowed, putc push {r7} → 0xFFDC < L); C3 putc push
  {r7} at 0xE0; C6 header plain.
Fix in round 4: puts "0x30C" = image 2.5d (INVALID); C4 FPCA 0 in putc contradicts 3.2b 26-word entry;
  RZLZG for the instruction again; RVKTX read as unconditional lockup; RGDNT not done; handler push
  {r7} not walked; C7/C8 not reconciled. Bench Map v105.

### 3.3 composition round 4 — session 19, 2026-11-06 23:10
Accepted: C2 (puts address from the 3.3 objdump); C3; C4 steps 1–4 (FPCA 1 → 26 words; IBJHX/RBRCX,
  SP not written = inference; entry from 0xFFE0 below L → RZLZG SP = L; RGDNT derived 0 < preempted
  256 → taken; RVKTX conditions none); C6.
New sources opened: RGNVS p.143 (synchronous exception at ≤ execution priority → HardFault, else
  Lockup), RDQRR p.143 (escalated → HFSR.FORCED), RTKCW p.143, RVGMR p.147, IRKJB p.146.
Fix in round 5: C3 listing source; C4 step 5 escalation uncited; step 6 HardFault entry not walked;
  C7 dropped VC_INTERR halt, 0x0C = vector slot not code, "or"; C8 predicted values + "or", no
  Lockup fallback. Bench Map v106.

### 3.3 composition round 5 — session 19, 2026-11-06 23:16
Accepted: C3 source (image 2.5d uart4_putc listing, log line 1866); C4 step 5 handler push {r7} at
  SP = L → 0xFFDC < L; step 6 HardFault entry FPCA 0 → 8 words from L → 0xFFC0 < L → RZLZG;
  STKOFHFNMIGN 0 in 0x201 (IRRDX p.116, p.1473); C7 bp at Default_Handler; C8 no-stop fallback.
Fix in round 6: RVKTX quote "…the processor locks up" INVENTED (not on p.148; real sentence: "the
  point of PE lockup is when, after the exception to be taken has been chosen, the handler for that
  exception is entered"); RGNVS applied to the derived exception (rule = RGDNT); step-6 label;
  C7 bp 0x168 reverts round 2 + logged "redundant" rule; C8 x/8xw $sp at SP = L; lockup PC typed
  0xE000_FFFE (RGJJG 0xEFFFFFFE) + predicted value. Bench Map v107.

### 3.3 composition round 6 — session 19, 2026-11-07 00:26
Accepted: C4 step 6.1–6.2 frame; step 6.4 real RVKTX sentence, "Secure HardFault already active
  during its own entry" unresolved = inference; C7 no bp 0x168 + one hw bp at Default_Handler; C8
  lockup read print/x $pc vs RGJJG p.148 + Suspend fallback.
Fix in round 7: step 5 RGNVS numbers; step 6.1 inference sourced to RZLZG (3rd misuse); step 6.3
  derived exception named HardFault (it is the STKOF UsageFault), no numbers; outcome; C8 halt-1 read
  list missing; dump range vs own numbers. Bench Map v108.

### 3.3 composition accepted (rounds 1–7) — session 19, 2026-11-07 11:47
C0 delete load line + g_unaligned_val + SCB_CCR_UNALIGN_TRP_Msk; CCR 0x00000201u "D1.2.9 p.1474: 3.0
  measured 0x201; UNALIGN_TRP = 0". C1 __asm__ volatile ("msr msplim, %0" : : "r" (0x2000FFE0)); no
  barrier (untested, no rule opened); after UART CTRL, before SYST_RVR. C2 L = 0x2000_FFE0. C3 trigger
  putc push {r7} 0xE0. C4 (inference where marked): instruction violation IBJHX p.116 / RBRCX p.117, SP
  not written (inference); UsageFault entry from 0xFFE0, FPCA 1 → 26 words → below L → RZLZG SP = L;
  RGDNT derived 0 < preempted 256 → taken; RVKTX conditions none; handler push {r7} at SP = L →
  0xFFDC < L; RGNVS UsageFault 0 = execution 0 → HardFault; HardFault entry from L, FPCA 0 → 8 words →
  0xFFC0 < L → RZLZG; RGDNT derived STKOF UsageFault 0 = preempted 0 → HardFault or Lockup; RVKTX
  timing unresolved → outcome HardFault entered = inference; STKOFHFNMIGN 0. Handler/.S unchanged. C5
  g_cfsr kept. C6 header "3.3: Stack limit checking with MSPLIM", no macros. C7 no bp 0x168 (VC_INTERR
  p.1526, DEMCR 0x011007F0); one hw bp at Default_Handler. C8 halt 1 reads + first would-be-frame dump
  → continue; halt 2 reads + x/8xw 0x2000_FFC0; no stop → Suspend + recovery, print/x $pc vs RGJJG
  p.148; Terminate while halted.
Errors fixed across rounds: items restating the question; "or"/"e.g." in decisions; C1 operand from a
  C local; RZLZG used for instruction violations (3×); IKDPG contradiction; puts 0x30C (2.5d); FPCA 0
  in putc; RVKTX read as unconditional; INVENTED RVKTX quotation; RGNVS vs RGDNT scope; derived
  exception named HardFault; comparisons without numbers; 0x0C vector slot as a handler address; bp
  0x168 re-added; predicted values in C8; frame dumps at $sp when SP = L (2×); header "* " (4th).
Bench Map v109.

### 3.3 saved-file check (rounds 1–2) — session 19, 2026-11-07 12:28
Round 1 (191 lines): mask line 67 kept; g_unaligned_val and load commented out instead of deleted;
  no line table; halt-1 dump not sent.
Round 2 ACCEPTED (188 lines; diff vs 3.2b = agreed edits): header 19, */ 20; macros 66–69; irq count
  71, g_init 73, g_zero 74, g_cfsr 76; tick 96; UsageFault_Handler 111–116 (store 113); main 118–188:
  CTRL 154, msr msplim 156, SYST_RVR 160, Hello 164, CCR 181, SHCSR 182, dsb 183, isb 184, for(;;)
  186–187. User line table: 6 rows wrong → tutor table.
Tutor correction: composition C6 said header line 20 / */ 21 — wrong: the new history line takes the
  old */ line 19, */ moves to 20 (user's file right). The continuation prompt's "header history line
  20" was also wrong.

### 3.3 C8 halt-1 dump + line table — session 19, 2026-11-07 12:32–13:00
Halt-1 dump sent 5×: 8-word range from L (2×), 0x2000_F800 (504 words) / slot +0x1F8, then ACCEPTED
  x/26xw 0x2000_FF78 (0x2000_FF78–0x2000_FFDF = 0x68 B below 0x2000_FFE0), RA slot 0x2000_FF90. Halt 2
  x/8xw 0x2000_FFC0, RA slot 0x2000_FFD8. Line table: 14 of 16 rows wrong on resend, then ACCEPTED from
  Select-String (12:40). Bench Map v113.

### 3.3 build — session 19, 2026-11-07 13:13
Predictions LOCKED (E1–E14, addendum 13:10; Lock flags E6 no source, E11 value vs own reason).
  Score 7.5/14.
Result (raw): Clean 0/0; FLASH 944 B, RAMB 20 B; text 939 data 4 bss 16 dec 959. .text 0x2CB @0xE0
  (ends 0x3AB); .data LMA 0x3AC. Symbols: uart4_putc 0xE0, SysTick_Handler 0x114, LP_FLEXCOMM4 0x14C,
  UsageFault_Handler 0x168, main 0x180 (0x178), Reset_Handler 0x2F8, Default_Handler 0x34C,
  uart4_puts 0x350; g_cfsr 0x2000_800C, tick.0 0x8010, __bss_end__ 0x8014. main: 0x20E ldr r3 ←
  0x2C4 (0x2000_FFE0); 0x210 msr MSPLIM, r3; bl puts 0x224; CCR 0x25E–0x264; SHCSR 0x266–0x270; for(;;)
  nop 0x27A; pad nop 0x27E. .isr_vector: word1 0x2F9, Default 0x34D, slot 6 0x169, 15 0x115, 55 0x14D.
Learned: net code −6 plus a NEW 2 B pool pad → main −4 → everything after main −4. msr MSPLIM = f383
  880a (4 B).
Grades: E1 ½ (base 945 vs 943; pad missed) E2–E5 ✅ E6 ❌ E7 ❌ (0x186 = stop-at-main) E8 ❌ (0x10C vs
  unchanged 0x168) E9 ✅ E10 ❌ E11 ❌ E12 ❌ E13 ✅ E14 ✅.
TUTOR CORRECTION: composition C4 accepted with "UsageFault enabled" at the trigger, but the SHCSR RMW
  (line 182) ran after uart4_puts("Hello") (line 164) → USGFAULTENA not set when putc's push faults.
  Program order not checked at acceptance. User chose (B): move CCR/SHCSR/dsb/isb before the msr.

### 3.3 (B) saved-file check + build — session 19, 2026-11-07 14:01–14:06
First send byte-identical (move not applied). Second send ACCEPTED (188 lines): CCR 156, SHCSR 157,
  dsb 158, isb 159, msr 161, SYST_RVR 165, Hello 169, PRI_15 171, SYST_CSR 173, ISER1 175, ISPR1 176,
  dsb 177, isb 178, if/else 180–184, for(;;) 186–187.
Build predictions LOCKED (R1–R8; Lock flags R3 no source, R4 store vs movw). Score 0/8.
Result (raw): Clean 0/0; FLASH 944, RAMB 20; text 939 / 4 / 16 — identical; all symbols identical to
  the 3.3 build. main: CCR 0x20E ldr / 0x210 movw r2,#513 / 0x214 str; SHCSR RMW 0x216–0x220; dsb
  0x222; isb 0x226; 0x22A ldr r3 ← 0x2CC (0x2000_FFE0); 0x22C msr MSPLIM, r3; SYST_RVR 0x230; 0x23E
  ldr r0 ← 0x37C; 0x240 bl uart4_puts (return 0x244); if/else 0x264–0x276; join nop 0x27A; for(;;)
  nop 0x27C / b.n 0x27E; literals 0x280–0x2F4.
Learned: moving a block keeps size; pool reordered; pad nop gone, join nop appears.
Grades: R1–R8 ❌ (all copied 3.2a/3.2b values: 945, 950, 272, 0x350 …).

### 3.3 STKOF via MSPLIM_S — session 19, 2026-11-07 14:30
Predictions LOCKED (H1–H23; addendum 14:22 supersedes 14:17; Lock flags H3/H17 value vs own reason,
  H18/H19 swapped — graded by named register). Score 12/23.
Result (raw): launch "Temporary breakpoint 1, main () at …:120", $2 = 0x186; break *0x34C →
  Breakpoint 2 (startup_m33.S:118, hw); info breakpoints: only #2. continue → "Program received
  signal SIGSTOP, Stopped (signal). UsageFault_Handler () at …:112": pc 0x168, CFSR 0x0010_0000, HFSR
  0, SHCSR 0x0004_0008, CCR 0x201, g_cfsr 0, msplim_s 0x2000_FFE0, sp 0x2000_FFE0, lr 0xFFFF_FFE9,
  xpsr 0x2900_0006; x/26xw 0x2000FF78: all 0. continue → "Program received signal SIGSTOP …
  Default_Handler () at ../source/startup_m33.S:118": pc 0x34C, CFSR 0x0010_0000, HFSR 0x4000_0000,
  SHCSR 0x0004_000C, CCR 0x201, g_cfsr 0, msplim_s 0x2000_FFE0, sp 0x2000_FFE0, lr 0xFFFF_FFF1, xpsr
  0x2900_0003; x/26xw 0x2000FFC0: 0xFFC0–0xFFDF 0; 0xFFE4 0x37C, 0xFFE8 0x2000_FFF0, 0xFFEC 0x245;
  0xFFF4 0x4040_0000, 0xFFFC 0x333; 0x2001_0000+ 0.
Learned: STKOF (UFSR bit 4 = CFSR 0x0010_0000) from putc push {r7} 0xE0 is vector-caught (VC_INTERR
  p.1526): SIGSTOP at 0x168. Entry stacking below L not performed, SP = L (RZLZG) — 26-word frame never
  written → handler could not return (inference). UsageFault taken (IPSR 6, HFSR 0, EXC_RETURN
  0xFFFF_FFE9). Handler push {r7} at SP = L → STKOF at priority 0 = execution 0 → HardFault (RGNVS /
  RDQRR p.143): FORCED, SHCSR 0x4000C, IPSR 3, EXC_RETURN 0xFFFF_FFF1, SP still L, nothing below L;
  VC_HARDERR SIGSTOP at 0x34C (bp #2 there → SIGSTOP, not "Breakpoint 2"); NO lockup (measured; no
  DDI0553 sentence found that predicts it). g_cfsr 0 (handler body never ran). CFSR sticky. xPSR C = 1
  from puts' cmp r3,#0 at 0x36E (r3 'H'); Q, T. Above L intact: puts frame (0x37C, r7 0x2000_FFF0, LR
  0x245), main f 3.0f at 0xFFF4, 0x333 at 0xFFFC (main's stacked LR — inference).
Grades: H1 ✅ H2 ✅ H3 ❌ (addendum moved right 0x0010_0000 → 0x0100_0000) H4 ✅ H5 ✅ H6 ½ H7 ✅ H8 ✅
  H9 ❌ (own RZLZG) H10 ✅ H11 ❌ (Z copied) H12 ❌ H13 ✅ H14 ❌ (0x350 vs 0x34C) H15 ❌ H16 ½ (D1.2.122)
  H17 ❌ H18 ✅ H19 ❌ (handler body never ran) H20 ❌ H21 ❌ (Handler EXC_RETURN) H22 ❌ H23 ✅.
Weak points (repeats): predictions contradicting own accepted composition (4 rows); addendum changing
  a right value to wrong (H3); Z copied (4th); value vs own reason (H17); objdump value not copied
  (H14); Thread EXC_RETURN in a Handler entry (H21).
Board: Terminate at 0x34C confirmed (user). 3.3 CLOSED. Bench Map v119.

### Session 19 end (2026-11-07 14:43)
Session ended at the user's request after 3.3; continuation in a new chat (session 20). Image 3.3 (B)
  in flash (.c 188 / .S 130 / .ld 45): traps on every run before "Hello" (STKOF → 0x168 → HardFault
  0x34C). GDB-only state none. Terminate after the 3.3 run confirmed. Next: session-20 intake →
  launch check (pc 0x186, x/2i 0x22A) → 3.4 MMFARVALID/BFARVALID + real BusFault (proposed).

### Session 19 summary (2026-11-06 / 2026-11-07)
Scores: 3.3 build 7.5/14, (B) build 0/8, board 12/23. Compositions: 3.3 (7 rounds + C8 dump 5 sends +
  2 saved-file rounds + B move 2 sends).
Closed: STKOF via MSPLIM_S (vector-caught by VC_INTERR; SP = limit, frame not written; handler push
  escalates to HardFault FORCED; no lockup); "is STKOF vector-caught?" (yes); intake questions.
New facts: msr MSPLIM encoding f383 880a; image 3.3 map (see build blocks); STKOF CFSR 0x0010_0000;
  HardFault from a UsageFault handler: SHCSR 0x0004_000C, LR 0xFFFF_FFF1.
Tutor corrections: header line 20 → 19 (composition C6); composition C4 accepted without checking
  program order (SHCSR RMW after the trigger) → option B rebuild.
Weak points this session: INVENTED quotation (RVKTX); rules outside scope (RZLZG 3×, RGNVS);
  analysis stopping one step early; frame size not carried (8 vs 26 words); hex arithmetic not
  back-checked; line tables typed not grepped (5 sends); saved file ≠ agreed edit on first send (2×);
  "unchanged" rows copied from older images despite the named source (R1–R8, E1 base); board rows
  contradicting own accepted analysis; Z copied (4th); addendum turning right into wrong (H3).
Strengths: SP walk vs limit (C2) right; FPCA/frame-size reasoning (C4 step 1); vector-catch halts
  right; MSPLIM value; fault-enable/status rows; RZLZG used right for H23.

### Session 20 intake (2026-11-07 14:58)
learning_log.md (2,893 lines, 182 "###" headings, no duplicates) ends with the session-19 summary
  exactly once (line 2878). session19_log_blocks.md (197 lines, 16 blocks): each heading once in the
  log; whole file present verbatim once, contiguous at the end (from line 2697) → nothing missing or
  duplicated. Saved sources = continuation prompt: .c 188 (header 3.3 19 / */ 20; macros 66–69;
  g_cfsr 76; UsageFault_Handler 111–116; CCR 156, SHCSR 157, dsb 158, isb 159, msr 161, SYST_RVR 165,
  Hello 169); .S 130 (slot 6 line 23, weak pair 129–130); .ld 45 (wc). Bench Map read in full (footer
  v120 vs prompt v119 — numbering only) → v121; 3.3 score rows added (missing from the table).

### Session 20 launch check + 3.4 issued — 2026-11-07 21:19
Launch: "Temporary breakpoint 1, main () at ../source/frdmmcxn236_m33_scratch.c:120"; info breakpoints
  none; $2 = 0x186; x/2i 0x22A = ldr r3,[pc,#160] (0x2cc) / msr MSPLIM, r3 → image 3.3 (B), no rebuild.
3.4 sources opened (pdftotext): BFAR D1.2.6 p.1466; BFSR D1.2.7 p.1467–1469 (BFARVALID 7, LSPERR 5,
  STKERR 4, UNSTKERR 3, IMPRECISERR 2, PRECISERR 1 → BFAR written + BFARVALID set, IBUSERR 0);
  MMFARVALID bit 7 p.1740; ITRJJ p.83; RXMRH/RDDJJ/RFLDT/RTSCP p.88; RXPWN/RGBKY p.89; IKJPM p.90;
  BUSFAULTENA bit 17 p.1838; VC_BUSERR bit 8 p.1526; RDWKP p.146; INHFZ p.143; AIRCR.IESB p.1460;
  TRM §1.4.1 PDF p.13 (loads and stores support precise bus errors); RM 50.5.5 p.1862 (LPUART access
  outside valid map → bus error; RO write "can cause"), p.389 eDMA, p.1923 SAI, p.43 RAME2/E3. No RM
  sentence for a CPU access to a gated PORT (log 1e.3a GDB only).
New doc discrepancy: TRM Table 3-3 PDF p.39 "UNALIGN_TRP … fixed at 1" vs measured 3.2a (0 → no fault).
Composition C0–C9 issued. Bench Map v122.

### 3.4 composition round 1 — session 20, 2026-11-07 21:55
Accepted: C0 delete the msr msplim statement; C2 a load; C3 BUSFAULTENA in C by SHCSR RMW + dsb + isb;
  C4 handler records CFSR, BFAR only when BFARVALID; C6 header text (plain).
Fix in round 2: C0 file name (main.c) + line 161; C1 RM p.1862 sentence is LPUART-only — 0x400F_F000 =
  Table 16 p.41 "Reserved" (0x4 NS alias; we run Secure, peripherals 0x5…), no opened sentence says
  Reserved → bus error, "why clocked" missing; C2 volatile C local (main's frame), precise argued from
  RDDJJ/IKJPM (neither says a load is precise), predicted outcome inside a decision; C3 lines vs trigger,
  existing line-157 RMW + barriers 158/159; C4 g_cfsr redefined (line 76), BFARVALID "bit 7" tested on a
  CFSR word (BFSR = CFSR 15:8, D1.2.11 p.1477), no park/return decision, no lines; C5 vector.S →
  startup_m33.S, slot 5 line 22, .set vs .thumb_set, no lines/header; C6 SCB_SHCSR/SCB_CFSR exist
  (67/69), block prefix, BFARVALID mask position, no lines; C7 DEMCR 0xE000EDFC (not ED20/ED2C), bp on a
  source line, halts not ordered; C8 not per halt, no pc/sp/lr/xpsr/frame, no precise proof, print of
  uint8_t; C9 "or", Terminate ≠ halt.
Bench Map v123.

### 3.4 composition round 2 — session 20, 2026-11-07 22:26
Accepted: C0 delete .c line 161; C3 SCB_SHCSR_BUSFAULTENA_Msk ORed into the line-157 RMW, dsb/isb
  158/159 serve it; C4 logic (reuse g_cfsr; BFARVALID = CFSR bit 15 since BFSR = CFSR 15:8; BFAR only
  when set, else g_bfar 0; park for(;;)); C5 slot 5 line 22 ".word BusFault_Handler /* 0x14 5 BusFault */"
  + .thumb_set form; C6 SCB_BFAR 0xE000ED38u (p.1466), SCB_CFSR_BFARVALID_Msk (1u << 15); C7 DEMCR
  0xE000EDFC (D1.2.37 p.1522), bp addresses from objdump.
Fix in round 3: C1 STAT = RW in the LPUART map (RM p.1862; R-only: VERID 0h, PARAM 4h, DATARO 30h) → RO
  sentence n/a; "can cause" hedge; clock lines 115–121 → 134–137; C2 "global or raw" (2 options),
  trigger line not placed; C4 g_bfar_valid writer missing, lines ignore own inserts; C5 weak pair
  115–116 = inside Default_Handler (113–118), .S header text/line missing; C6 BUSFAULTENA mask undefined
  (used in C3), header/*/ lines missing; C7 bp at handler entry (redundant with VC_BUSERR, before the
  work), store bp missing from halt order, stop-line types; C8 not per halt, HFSR dropped, $sp frame only
  at entry, precise proof = RA slot +0x18 vs objdump; C9 Terminate = IDE button at the park bp.
Bench Map v124.

### 3.4 composition round 3 — session 20, 2026-11-07 22:44
Accepted: C0; C1 target LPUART4 DATARO 0x500B_4030 (map 30h "R", RM 50.5.5.1 p.1862), hedge + no-fault
  meaning, clocks 134–137; C2 store 0xFFFFFFFF, no local, after the barriers; C3; C4 logic (CFSR bit 15;
  g_bfar/g_bfar_valid set in both branches; park); C5 slot 5 line 22; C6 BUSFAULTENA (1u<<17) p.1838,
  SCB_BFAR 0xE000ED38u p.1466, BFARVALID (1u<<15); C7 halt order store bp → SIGSTOP entry (VC_BUSERR) →
  park bp; C8 entry reads + RA slot +0x18 vs objdump, park reads.
Fix in round 4: C1 quoted sentence not the RM's wording (real p.1862 NOTE: "Writing to a read-only (RO)
  register or reading a write-only (WO) register can cause bus errors."), "Table 50-2" unopened, no-op =
  inference; C2 raw address in REG32 → LPUART4_DATARO macro; C4 handler source position (105–113 = LP
  handler), line numbers inconsistent → Select-String; C5 weak pair position, .S header text + */; C6
  header line 3 / */ 5 = comment closes early → compile error (3.4 line after the 3.3 line), mask comment
  + D1.2.11 p.1477, DATARO macro; C7 bp numbers #2/#3; C8 no halt-1 baseline reads, stop lines; C9 "or
  disconnect", IDE Terminate button.
Bench Map v125.

### Paused 2026-11-08 00:09 (session 20)
3.4 composition paused after round 3 (round-3 accepted items stand; round 4 owed: C1 exact RM quote +
  50.5.5.1 + no-op = inference; C2/C6 LPUART4_DATARO macro; C6 header after the 3.3 line, */ +1, mask
  comment + D1.2.11 p.1477; C4 handler source position; C5 weak-pair position + .S header text/*/;
  C7 bps #2/#3; C8 halt-1 baseline reads + stop lines; C9 IDE Terminate at bp #3).
Files not edited; image 3.3 (B) in flash; GDB-only state none.
Open: Terminate after the 21:19 launch check (halted at main) — not confirmed.
Resume: confirm Terminate + unplug → round 4 → edit .c/.S → saved files + Select-String table → diff.
Bench Map v126.

### Resumed 2026-11-09 16:36 (session 20)
Asked: Terminate after the 2026-11-07 21:19 launch check + unplug? Next: 3.4 composition round 4.
Bench Map v127.

### 3.4 composition accepted (rounds 1–4) — session 20, 2026-11-09 17:12
C0 delete .c line 161 (msr msplim). C1 target LPUART4 DATARO 0x500B_4030 (map 30h "R", RM 50.5.5.1
  p.1862); NOTE quoted exactly ("Writing to a read-only (RO) register or reading a write-only (WO)
  register can cause bus errors."); no-fault run = no-op (inference); clocks/resets before the trigger.
C2 REG32(LPUART4_DATARO) = 0xFFFFFFFF right after the isb; precise per TRM §1.4.1 PDF p.13. C3
  SCB_SHCSR_BUSFAULTENA_Msk ORed into the line-157 RMW; dsb/isb 158/159. C4 BusFault_Handler after
  UsageFault_Handler, before main: g_cfsr = CFSR; if CFSR bit 15 (BFARVALID; BFSR = CFSR 15:8, D1.2.11
  p.1477) → g_bfar = BFAR, g_bfar_valid 1, else 0 / 0; park for(;;). C5 slot 5 line 22; weak pair +
  .thumb_set. C6 header after the 3.3 line, */ +1; LPUART4_DATARO, SCB_SHCSR_BUSFAULTENA_Msk (1u<<17)
  p.1838, SCB_BFAR 0xE000ED38u p.1466, SCB_CFSR_BFARVALID_Msk (1u<<15). C7 bp #2 store → SIGSTOP at
  entry (VC_BUSERR) → bp #3 park. C8 halt-1 baseline (pc, CFSR, HFSR, SHCSR, MMFAR, BFAR); halt 2 pc sp lr
  xpsr + x/8xw $sp, RA +0x18 vs objdump; halt 3 SCS regs + globals + pc. C9 IDE Terminate at bp #3.
Carried into the file edit: g_bfar_valid writes restored (dropped in round 4); globals after g_cfsr;
  weak pair after the UsageFault pair + comment; .S header new " * 3.4 …" line, */ moved from line 6;
  DATARO comment "RM Table 50-2" → RM 50.5.5.1 p.1862 (2nd time); stop lines from the log ("Breakpoint
  N, …", "Program received signal SIGSTOP, Stopped (signal)."); halt-3 print/x $pc.
Errors fixed across rounds: wrong file names (main.c, vector.S); citation outside its scope (LPUART
  sentence for 0x400F_F000); RW STAT taken as RO; paraphrase in quotes; C local; "or" (4×); BFARVALID bit
  7 on a CFSR word; duplicate g_cfsr/SCB macros; weak pair inside Default_Handler; header at line 3 (comment
  closes early); DEMCR 0xE000ED20/2C; bp at handler entry; bp numbers; no halt-1 baseline.
Bench Map v128.

### 3.4 saved-file check (rounds 1–4) — session 20, 2026-11-09 17:17–19:16
Terminate after the 2026-11-07 21:19 launch check + unplug: CONFIRMED (user, 17:17).
Round 1 byte-identical to the session-start 3.3 (B) sources (md5 f0643f53… / 24f4bcbe…) → no edit
  applied (first send unchanged: 3.1c, 3.3 B, now 3.4). Round 2: SCB_BFAR = 0xE000ED28u (CFSR address),
  handler/trigger/RMW absent, msr commented out instead of deleted, slot 5 "Bus_Handler" (undefined),
  UsageFault weak pair duplicated, .S header unchanged. Round 3: RMW without BUSFAULTENA (2nd), handler =
  UsageFault copy, duplicate pair (2nd), BusFault pair comment "UsageFault" + .set, mask comment (2nd).
Round 4 ACCEPTED (.c 212 / .S 137; diff vs 3.3 (B) = agreed edits only): .c header 20 / */ 21; DATARO
  49; BUSFAULTENA_Msk 71, SCB_BFAR 0xE000ED38u 72, BFARVALID_Msk (1u<<15) 73 (D1.2.11 p.1477); g_cfsr 80,
  g_bfar 81, g_bfar_valid uint8_t 82; UsageFault_Handler 117–122; BusFault_Handler 125–140 (test 128,
  park 138–139); main 142; RMW 181; dsb 182, isb 183; trigger 185; SYST_RVR 189; Hello 193; for(;;) 210.
  .S header 7; slot 5 line 23; BusFault weak pair 134–136 (.thumb_set). Cosmetic: blank lines .c
  123–124, .S 132–133. Line table by grep of the sent files (user Select-String never sent, 4×).
Bench Map v129–v132.

### 3.4 build predictions — session 20, 2026-11-09 19:26
Predictions LOCKED (P1–P16). Lock flags: no value (P3, P4, P6, P7, P8, P10, P11, P14, P15, P16);
  "unchanged" without the 3.3 (B) value (P4, P6); ranges (P2, P5); "or" (P9, P12); P1 reason not a
  source; wrong file names "_2" (P4, P6, P8).
TUTOR CORRECTION (19:50): the Lock message said "no addendum" and "range can't score" — protocol:
  addendum accepted before running; ranges/symbolic = ungraded; "or" = first value graded. The build had
  already run at 19:48 → addendum chance lost through the tutor's error (grades stand).
Tool path (19:50): nm call failed (not on PATH); the tutor's command had a "Debug\" prefix and no $od
  although the rule was logged → corrected: $tb = …\tools\bin; $od / $nm = "$tb\arm-none-eabi-….exe";
  run from Debug without a path prefix. Bench Map v133–v134.

### 3.4 build — session 20, 2026-11-09 19:48 (graded 19:59)
Result (raw): Clean 0/0; FLASH 1028 B, RAMB 28 B; text 1023 data 4 bss 24. .text 0x31F @0xE0; .data LMA
  0x400; .bss 0x18 @0x2000_8004. Symbols: uart4_putc 0xE0, SysTick 0x114, LP_FLEXCOMM4 0x14C, UsageFault
  0x168, BusFault_Handler 0x180 (0x50 B), main 0x1D0, Reset 0x34C, Default 0x3A0, uart4_puts 0x3A4;
  g_cfsr 0x2000_800C, g_bfar 0x8010, tick.0 0x8014, g_bfar_valid 0x8018, __bss_end__ 0x801C.
  .isr_vector: word1 0x34D, Default 0x3A1, slot 5 0x181, 6 0x169, 15 0x115, 55 0x14D. BusFault_Handler:
  push {r7} 0x180; ldr CFSR 0x184–0x186 → str g_cfsr 0x18A; reload g_cfsr 0x18C; and.w r3,#0x8000 0x190,
  cmp 0x194, beq.n 0x196; BFAR ldr 0x198–0x19A → str g_bfar 0x19E; strb 1 0x1A4; else str 0 0x1AC, strb
  0 0x1B2; park nop 0x1B6 / b.n 0x1B8; literals 0x1BC–0x1CC. main: SHCSR orr.w #0x60000 0x26C, str 0x270;
  dsb 0x272; isb 0x276; ldr r3 ← 0x320 (0x500B_4030) 0x27A; mov.w r2,#0xFFFFFFFF 0x27C; str r2,[r3] 0x280;
  SYST_RVR 0x282; bl uart4_puts 0x292; join nop 0x2CC; for(;;) 0x2CE / b.n 0x2D0; pad nop 0x2D2; literals
  0x2D4–0x348. msr MSPLIM absent.
Learned: bss +8 (1 B global + ALIGN(4) end); --sort-section=alignment puts tick.0 between g_bfar and
  g_bfar_valid (inference); main +4 net + pool pad nop → code after main +0x54; 0xFFFFFFFF = mov.w
  modified immediate (4 B); masks merged to orr.w #0x60000; -O0 volatile re-read of g_cfsr.
Grades: P1 ✅ P2 ❌ P3 ½ P4 ✅ P5 ½ P6 ❌ P7 ❌ P8 — P9 ❌ P10 — P11 ½ P12 ❌ P13 ✅ P14 — P15 — P16 —.
  Score 4.5/11 graded. Board: bp #2 0x280 (trigger str), bp #3 0x1B6 (park nop). Bench Map v135.

### 3.4 board predictions — session 20, 2026-11-09 22:29–22:34
Predictions LOCKED (B1–B14), addendum 22:31 (B1/B3/B6 $pc 0x0000xxxx; B2 SHCSR 0x0002_0000; B4 $sp
  0x2000_FFCC; B5 {0,0,0,0,0, 0x0000xxxx, 0x0000xxxx, 0x0100_0000}; B9 SHCSR 0x000A_0000; B11 MMFAR 0;
  B14 0x10), B2 confirmed 22:34. Lock flags: 0x0000xxxx symbolic → ungraded (B1, B3, B6 pc; B5 LR + RA);
  B2 value vs own reason (both enables named, one bit in value).

### 3.4 board run 1 — session 20, 2026-11-09 22:46–22:50
Launch: "Temporary breakpoint 1, main () at ../source/frdmmcxn236_m33_scratch.c:144", pc 0x1D6; bp #2
  0x280 (line 185), bp #3 0x1B6 (line 138), "automatically using hardware breakpoints".
SLIP: reads shifted one halt. At main (0x1D6, before continue): CFSR 0, HFSR 0, SHCSR 0, MMFAR
  0x2000_FFFC, BFAR 0x2000_FFFC. At bp #2 "Breakpoint 2, 0x00000280 in main () at …:185": pc 0x280, sp
  0x2000_FFF0, lr 0x387, xpsr 0x2900_0000, x/8xw $sp: 0, 0x4040_0000, 0, 0x387, then 0x2001_0000+ 0.
  At "Program received signal SIGSTOP, Stopped (signal). BusFault_Handler () at …:126": pc 0x180, sp
  0x2000_FF88, SHCSR 0x0006_0002, CFSR 0x0000_8200, HFSR 0, MMFAR 0x500B_4030, BFAR 0x500B_4030, g_cfsr
  0, g_bfar 0, g_bfar_valid 0 (handler body not yet run); then (22:50, same halt) lr 0xFFFF_FFE9; xpsr
  0x2900_0005; x/8xw 0x2000_FF88: 0x404, 0x2000_801C, 0xFFFF_FFFF, 0x500B_4030, 0x4, 0x387, 0x280,
  0x2910_0000. continue → "Breakpoint 3, 0x000001b6 in BusFault_Handler () at …:138": pc 0x1B6, sp
  0x2000_FF84, SHCSR 0x0006_0002, CFSR 0x0000_8200, HFSR 0, MMFAR 0x500B_4030, BFAR 0x500B_4030, g_cfsr
  0x8200, g_bfar 0x500B_4030, g_bfar_valid 0x1. UART: no "Hello".
Learned: RO write to LPUART4 DATARO → precise BusFault (RM "can cause" happened); PRECISERR + BFARVALID;
  RA 0x280 = the str; handler took the BFARVALID branch; BUSFAULTENA → no escalation (HFSR 0); SHCSR
  BUSFAULTACT bit 1 (p.1842); 26-word frame (0xFFF0 − 0xFF88 = 0x68, FPCA 1), EXC_RETURN 0xFFFF_FFE9,
  IPSR 5; stacked R2/R3 = trigger value/address; R0 0x404 / R1 0x2000_801C = Reset_Handler leftovers
  (inference); stacked xPSR bit 20 = SFPA (RETPSR D1.2.221 p.1818, p.101). 3.0 open question SETTLED:
  MMFAR reads = BFAR in both states (0x2000_FFFC before, 0x500B_4030 after) with MMFARVALID 0 → shared
  (RXPWN/RGBKY p.89 IMP DEF; inference). Handler prologue push {r7} = 4 B.

### 3.4 board run 2 — session 20, 2026-11-09 22:55
Launch "Temporary breakpoint 3, main () at …:144": run-1 bps kept by the IDE (#1 0x1B6, #2 0x280;
  Breakpoints view not emptied). At "Breakpoint 2, 0x00000280 in main () at …:185": CFSR 0, HFSR 0,
  SHCSR 0x0006_0000, MMFAR 0x0000_0320, BFAR 0x0000_0320.
Learned: both enables set before the trigger (C3 confirmed). With BFARVALID 0 the shared FAR reads
  the address of a recent data access (0x320 = literal of ldr at 0x27A; 0x2000_FFFC at main) — D1.2.6
  UNKNOWN → inference, NEW OPEN QUESTION. Shows why BFAR is used only with BFARVALID.
Grades: B1 ❌ B2 ❌ (CFSR, HFSR right; SHCSR, MMFAR, BFAR wrong) B3 ❌ B4 ❌ B5 ❌ (RA ungraded) B6 ❌
  B7 ✅ B8 ✅ B9 ❌ B10 ✅ B11 ❌ B12 ✅ B13 ✅ B14 ❌. Final 3.4 board 5/14.
Board: Terminate (halted at 0x280, run 2) + unplug CONFIRMED (user, 23:32). 3.4 CLOSED. Bench Map v138.

### Session 20 end (2026-11-09 23:32)
Session ended at the user's request after 3.4; continuation in a new chat (session 21). Image 3.4 in
  flash (.c 212 / .S 137 / .ld 45): faults on every run before "Hello" (RO store to LPUART4 DATARO at
  0x280 → precise BusFault → BusFault_Handler records CFSR/BFAR → parks at 0x1B6). GDB-only state none.
  Breakpoints view may still hold 0x1B6 / 0x280 — Remove All at the next launch. Next: session-21
  intake → launch check (pc 0x1D6, x/3i 0x27A) → 3.5 MemManage via MPU (proposed).

### Session 20 summary (2026-11-07 / 2026-11-09)
Scores: 3.4 build 4.5/11 (5 ungraded), board 5/14. Compositions: 4 rounds + 4 saved-file rounds.
Closed: real precise BusFault (RO write to LPUART4 DATARO, RA = faulting str 0x280); handler checks
  BFARVALID (CFSR bit 15) before using BFAR; 3.0 open question MMFAR = BFAR (shared; inference);
  Terminate after the 11-07 launch check and after the 3.4 runs (confirmed).
New facts: BUSFAULTACT bit 1 (p.1842); stacked xPSR bit 20 = SFPA (D1.2.221 p.1818); bss +8 for a
  1-byte global (ALIGN(4)); 0xFFFFFFFF via mov.w modified immediate; LPUART map: STAT RW, DATARO R (30h).
Tutor corrections: 19:26 Lock "no addendum"/"range can't score" (protocol: addendum before run; ranges
  ungraded); 19:50 tool command ignored the logged $od rule.
Open: FAR content with VALID 0 tracks a recent access address; TRM Table 3-3 "UNALIGN_TRP fixed at 1"
  vs measured.
Weak points: paraphrase in quotes (C1); citation outside its scope; RW register taken as RO; saved files
  ≠ agreed edits (4 sends; byte-identical first send again); Select-String never sent; reads shifted one
  halt; stop-line texts invented ("Thread 1 hit", SIGTRAP); handler prologue/stack size guessed; frame
  size (8 vs 26) and EXC_RETURN (FFF9 vs FFE9) not carried from 3.3; SHCSR value vs own reason.
Strengths: BFARVALID = CFSR bit 15 decode; CFSR 0x8200, BFAR, globals, HFSR 0, no "Hello" all right;
  RA-slot precise-proof method; P4 placement (functions before the insert unchanged).

### Session 21 intake (2026-11-10 09:37)
learning_log.md (3,103 lines, 198 "###" headings, no duplicates) ends with the session-20 summary
  exactly once (line 3087). session20_log_blocks.md (209 lines, 16 blocks): each heading once in the
  log; whole file present verbatim once, contiguous at the end (from line 2895) → nothing missing or
  duplicated. Saved sources = continuation prompt: .c 212 (header 3.4 20 / */ 21; DATARO 49; macros
  67–73; g_cfsr 80, g_bfar 81, g_bfar_valid 82; UsageFault_Handler 117–122; BusFault_Handler 125–140;
  CCR 180, SHCSR RMW 181, dsb 182, isb 183, trigger 185, SYST_RVR 189, Hello 193); .S 137 (header 1–7;
  slot 5 line 23, slot 6 24; Default_Handler 114–119; BusFault pair 134–136); .ld 45 (wc). md5 .c
  4f9d9bcb…, .S 96a5989c…, .ld 83f60f7f…. Bench Map read in full (footer v139 vs prompt v138 —
  numbering only) → v140; 3.4 row added to Phase 3 (missing). Asked: Breakpoints view EMPTY?
  Next: launch check ("Temporary breakpoint 1", pc 0x1D6, x/3i 0x27A) → 3.5 citations → composition.

### Session 21 launch check + 3.5 issued — 2026-11-10 10:12
Launch: "Temporary breakpoint 1, main () at ../source/frdmmcxn236_m33_scratch.c:144"; info breakpoints
  none; $2 = 0x1d6; x/3i 0x27A = ldr r3,[pc,#164] (0x320) / mov.w r2,#4294967295 / str r2,[r3,#0]
  → image 3.4, no rebuild.
3.5 sources opened (pdftotext): MMFAR D1.2.166 p.1739 (0xE000ED34, banked); MMFSR D1.2.167 p.1740–1742
  (MMFARVALID 7, MLSPERR 5, MSTKERR 4, MUNSTKERR 3, DACCVIOL 1 + MMFAR update, IACCVIOL 0); MPU_CTRL
  D1.2.168 p.1743–1744 (0xE000ED94; PRIVDEFENA 2, HFNMIENA 1, ENABLE 0); MPU_MAIR0 D1.2.169 p.1745
  (0xE000EDC0); MAIR_ATTR D1.2.165 p.1737–1738; MPU_RBAR D1.2.171 p.1747–1748 (0xE000ED9C); MPU_RLAR
  D1.2.173 p.1751–1752 (0xE000EDA0); MPU_RNR D1.2.175 p.1755 (0xE000ED98); MPU_TYPE D1.2.176 p.1756
  (0xE000ED90, DREGION 15:8); B10.1 p.281–283 (RJVCN, IGLXD, RZLHD, RDNXT, RHBBJ, RVCTC, RLLLP, RRHSF,
  RKMTF, RMKJC); B3.12 RXMRH p.88; B3.11 p.85 (MemManage banked); RVTTN p.317 (DAP not MPU-checked);
  MEMFAULTENA 16 p.1838, MEMFAULTACT 0 p.1842; VC_MMERR 4 p.1528; TRM §4.1 PDF p.44 + Table 4-3
  PDF p.45–46; RM 2.5.1 Table 4 p.23 ("eight unified protection regions").
New doc discrepancy: RM Table 4 p.23 "MPU mismatches and permission violations invoke the HardFault
  handler" vs TRM §4.1 PDF p.44 "invoke the MemManage handler" (D1.2.233 p.1838: HardFault only when
  MEMFAULTENA 0).
Composition C0–C10 issued. Asked: Terminate after the launch check? Bench Map v141.

### 3.5 composition round 1 — session 21, 2026-11-10 10:52
Accepted: C0 delete .c line 185, keep BusFault_Handler / BUSFAULTENA / .S slot 5 + pair; C2 32-bit
  store, privileged (log 1b.4b CONTROL_S 0xC nPRIV 0), RLLLP bullet 2; C3 RNR 0, BASE 0x0100_0400,
  SH 00, AP 0b10, XN 1; C6 MEMFAULTENA (1u<<16) p.1838 in the line-181 RMW; C7 .c header text;
  C9 slot 4 line 22 text.
Fix in round 2: C1/C3/C8 block 0x2000_8000–801F also holds g_init, irq count, g_zero, g_cfsr,
  g_bfar, g_bfar_valid → handler's g_cfsr store lands in the RO region (RLLLP p.282 → RGNVS p.143);
  new globals move the .bss map (3.4 address stale); tick.0 not 32-byte aligned; C3 LIMIT 0x0100_0401
  = 0x2000_803F, PXN RES0 on v8.0-M (p.1752), pages 1747/1748/1751/1752, RBAR/RLAR words missing;
  C4 0x44 = Non-cacheable vs "Write-Back" label, p.1745; C5 PRIVDEFENA 0 → stack/RAM/peripherals in
  no region (RLLLP bullet 3), "or", region 1 inside C5 with 2 AP values, HFNMIENA unjustified, no
  PRIVDEFENA row/CTRL word; C2 raw pointer (decision A), p.281 → 282; C7 MPU_* prefix, SCB_MMFAR
  missing, pages, mask needs D1.2.11 p.1477; lines 266/48/184/86–92/99–106 wrong (addresses vs
  lines); DATARO "Table 50-2" (3rd time); C8 g_cfsr store + else branch; C9 pair position + .S
  header; C10 bp numbers, stop lines, park read list, Terminate method.
Bench Map v142.

### 3.5 composition round 2 — session 21, 2026-11-10 11:32
Terminate after the 10:12 launch check: CONFIRMED (user).
Accepted: C0 (RMW line 181, DATARO line 49 RM 50.5.5.1 p.1863); C3 RBAR 0x2000_8045 / RLAR 0x2000_8041
  (BASE = LIMIT field 0x0100_0402, AP 0b10, XN 1, PXN 0 RES0, AttrIndx 0, EN 1) — conditional on a
  0x2000_8040–805F target block; C4 Attr0 0x44 Normal Non-cacheable; C6; C7 MPU_CTRL/RNR/RBAR/RLAR/
  MAIR0 + SCB_MMFAR + MMFARVALID mask (D1.2.11 p.1477), header after line 20; C10 read lists +
  IDE Terminate at bp #3.
Fix in round 3: C1 4-byte .bss global cannot be assumed at 0x2000_8040 (alignment-sort + source
  order → next to g_cfsr/g_bfar) — mechanism with source, or an address no object owns; C5 unchanged
  (PRIVDEFENA 0 with only region 0, regions named that don't exist, HFNMIENA reason, no PRIVDEFENA
  row / CTRL word); asm ("dsb" : : "memory") = clobber in the input slot (file: :::); C2 "via macro"
  vs pointer cast; C7 LPUART4_DATARO duplicate (line 49); C8 g_cfsr duplicate (line 80), store not
  stated, post-edit g_cfsr address, "= 0 → .bss" = inference; C9 line 7 must lose */, " * " prefix,
  pair comment line; C10 stop lines (2nd), trigger bp #2.
Bench Map v143.

### 3.5 composition round 3 — session 21, 2026-11-10 11:54
Accepted: C0; C1 raw unowned RAMB address 0x2000_8040 via MPU_TARGET_ADDR (RAMB .ld line 10; above
  .bss, below stack min 0x2000_FF84 measured 3.4); C2 REG32(MPU_TARGET_ADDR) = 0xDEADBEEFu after the
  MPU barriers, privileged, RLLLP bullet 2 p.282; C3 RNR 0, RBAR 0x2000_8045, RLAR 0x2000_8041,
  after lines 181–183; C4 Attr0 0x44; C5 PRIVDEFENA 1 + access classes (background / RVCTC / RHBBJ),
  order RNR→RBAR→RLAR→MAIR0→CTRL, dsb/isb ::: form; C6; C7; C8 (g_cfsr reused, both branches,
  g_mmfar / g_mmfar_valid; .bss = inference); C9 slot 4 line 22 + pair with comment; C10 halts,
  stop lines, read lists, IDE Terminate at bp #3.
Owed (round 4): C1 post-edit __bss_end__ as a number; C5 HFNMIENA reason tied to the step (3rd,
  RRHSF p.282) + composed MPU_CTRL word.
Carried into the file edit: C3 LIMIT p.1511 → p.1751 (fields p.1752); C7 MPU_TARGET_ADDR line +
  comment (IGLXD p.281); C9 .S header " * " prefix, one */ position.
Bench Map v144.

### 3.5 composition round 4 — session 21, 2026-11-10 12:14
C1 ACCEPTED: post-edit __bss_end__ ≤ 0x2000_8024 < 0x2000_8040 in any placement → target unowned.
  Flag: arithmetic added onto 0x801C, which includes the 3 pad bytes after g_bfar_valid (0x8018) —
  redo per object for the build predictions.
C5: MPU_CTRL 0x0000_0007 back-decodes to the stated bits. HFNMIENA still open (4th): reason
  (handlers at priority 0 stay MPU-checked) is true for any HFNMIENA value — the bit acts only at
  negative requested priority (RRHSF p.282; D1.2.168 p.1744); back-decode "MPU checking during
  exception handlers" wrong. Owed: one value + reason naming its effect in 3.5, and the CTRL word.
Bench Map v145.

### 3.5 composition accepted (rounds 1–5) — session 21, 2026-11-10 13:59
C0 delete .c line 185 (3.4 trigger); keep BusFault_Handler, BUSFAULTENA, DATARO line 49 (RM 50.5.5.1
  p.1863), .S slot 5 + pair. C1 MPU_TARGET_ADDR 0x2000_8040 (unowned RAMB: post-edit __bss_end__ ≤
  0x2000_8024, stack min 0x2000_FF84). C2 REG32(MPU_TARGET_ADDR) = 0xDEADBEEFu after the MPU
  barriers; privileged (1b.4b); RLLLP bullet 2 p.282. C3 RNR 0, RBAR 0x2000_8045 (BASE 0x0100_0402,
  SH 00, AP 0b10, XN 1), RLAR 0x2000_8041 (LIMIT → 0x2000_805F, PXN 0 RES0, AttrIndx 0, EN 1). C4
  MAIR0 Attr0 0x44 Normal Non-cacheable. C5 MPU_CTRL 0x0000_0005 (PRIVDEFENA 1, HFNMIENA 0 — no
  effect at priority 0 without FAULTMASK, RRHSF p.282 / D1.2.168 p.1744; ENABLE 1); order
  RNR→RBAR→RLAR→MAIR0→CTRL, then dsb/isb (::: form). C6 MEMFAULTENA (1u<<16) in the line-181 RMW.
  C7 MPU_* / SCB_MMFAR / masks / MPU_TARGET_ADDR; .c header after line 20. C8 MemManage_Handler
  after BusFault_Handler: g_cfsr = CFSR; MMFARVALID (CFSR bit 7) → g_mmfar/g_mmfar_valid, else 0/0;
  park. C9 .S header line 8 + */, slot 4 MemManage_Handler, pair after BusFault pair. C10 #1 temp
  → bp #2 trigger → SIGSTOP (VC_MMERR) → bp #3 park; read lists; IDE Terminate at #3.
Errors fixed across rounds: target block shared with g_cfsr/g_bfar/g_init (handler self-fault);
  PRIVDEFENA 0 with one region; LIMIT 0x0100_0401 (= 803F); PXN on v8.0-M; 0x44 mislabelled
  Write-Back; SCB_MPU_* prefix; wrong pages (1477/1478/1511/1512/1475); "or" (2×); asm clobber in
  the input slot; duplicate DATARO / g_cfsr; "Table 50-2" (3rd); HFNMIENA reason (4 rounds);
  addresses used as line numbers.
Bench Map v146.

### 3.5 saved-file check rounds 1–2 — session 21, 2026-11-10 14:05–14:22
TUTOR CORRECTION (14:05): the 13:59 Select-String commands used .\source\… and .\startup\… paths;
  both files are in source\ (log: "../source/startup_m33.S:118") → run from source\ with
  .\frdmmcxn236_m33_scratch.c and .\startup_m33.S.
Round 1 (14:06, user Select-String, first ever paste): .c no match for 3\.5:/MPU_/SCB_MMFAR/
  MEMFAULTENA/MMFARVALID/g_mmfar/MemManage_Handler/DEADBEEF; trigger DATARO still line 185; main 142;
  .S line 7 ends */, slot 4 line 22 Default_Handler, BusFault pair last → files on disk = 3.4
  sources, no edit applied (same pattern as session 20 first send). .S pattern '\*/' matched every
  vector comment → replaced by '^ \* 3\.' / '^\s*\*/'.
Round 2 (14:22; files; diff vs 3.4): .S correct — header line 7 / 8 "3.5: MemManage via the MPU*/",
  slot 4 line 23 MemManage_Handler, pair 139–141 with comment; no newline at EOF. .c correct: macros
  76–84, g_mmfar 94 / g_mmfar_valid 95 (g_cfsr not redefined), MemManage_Handler 155–170, MPU writes
  215–219 (RNR 0, RBAR 0x2000_8045, RLAR 0x2000_8041, MAIR0 0x44, CTRL 0x5), DATARO 50.
  Wrong: header 21 "… after line 20." (instruction text copied); RMW 211 lacks MEMFAULTENA (edit 5);
  no dsb/isb after MPU_CTRL (edit 7); line 222 stray "." → compile error; line 224 trigger
  commented out instead of deleted (2nd session); MPU writes without decode comments (edit 6).
Bench Map v147.

### 3.5 saved-file check round 3 — session 21, 2026-11-10 14:29 (ACCEPTED)
User Select-String: header 21 "3.5: MemManage via the MPU"; DATARO macro 50 only (3.4 trigger deleted);
  MPU_* 76–80, MEMFAULTENA_Msk 82, MPU_TARGET_ADDR 84; MemManage_Handler 155; main 172; RMW 211 with
  USGFAULTENA|BUSFAULTENA|MEMFAULTENA; dsb 212 / isb 213; MPU RNR 215, RBAR 216, RLAR 217, MAIR0 218,
  CTRL 219; dsb 221 / isb 222; trigger 224 REG32(MPU_TARGET_ADDR) = 0xDEADBEEFu.
Cosmetic (not blocking): MPU writes without decode comments; .S EOF newline unconfirmed. Lines outside
  the pattern verified by the 14:22 diff.
First session-20/21 send where the user's own Select-String paste = agreed edits.
Build predictions P1–P14 issued. Bench Map v148.

### 3.5 sources frozen — session 21, 2026-11-10 14:49
Files sent; diff vs 14:22 = header 21 fixed, RMW 211 + MEMFAULTENA, decode comments 215–219, dsb 221 /
  isb 222, stray "." gone (224), commented 3.4 trigger deleted. Diff vs 3.4 (B) = agreed edits only.
  .c 252 lines md5 2a3ecfb0…; .S 142 lines md5 7ecc766b… (line 141 now ends CRLF; line 142 = 4 spaces,
  no EOF newline). Sources frozen for 3.5. Awaiting predictions P1–P14.

### 3.5 build predictions — session 21, 2026-11-10 14:58 (lock check)
P1 0/0; P2 0x44B / 0x4 / 0x20; P3 0x2000_8020; P4 g_cfsr 0x8008, g_bfar 0x800C, g_mmfar 0x8010, tick.0
  0x8014, g_bfar_valid 0x8018, g_mmfar_valid 0x8019; P5 0xE0 / 0x114 / 0x14C / 0x168 / 0x180; P6
  0x1D0, 0x50 B; P7 0x220; P8 0x39C / 0x3F0; P9 0x1D1; P10 and.w r3,#0x80; P11 #0x70000; P12 ldr, ldr,
  movs, movs; P13 mov.w, ldr, str; P14 bp #2 0x2A8, bp #3 0x210.
Lock flags: P2 bss vs P3 end inconsistent; P2 text +0x4C < P6 handler 0x50 + MPU code; P7/P8 shift
  ignores main growth claimed in P14; P4 no per-object derivation; P1/P12/P13 reasons not sources;
  P13 operand mapping unclear; file names "_3" (session 20: "_2") and lines 180/184 (= 211/224).
Addendum allowed before the build. Build commands issued (size, -h, nm -n -S, -s .isr_vector,
  --disassemble MemManage_Handler / main); $sz = "$tb\arm-none-eabi-size.exe" added.

### 3.5 build predictions LOCKED — session 21, 2026-11-10 15:12 (addendum accepted)
P1 0/0; P2 text 1139 / data 4 / bss 32; P3 __bss_end__ 0x2000_8024; P4 g_cfsr 0x800C, g_bfar 0x8010,
  tick.0 0x8014, g_bfar_valid 0x8018, g_mmfar 0x801C, g_mmfar_valid 0x8020; P5 0xE0 / 0x114 / 0x14C /
  0x168 / 0x180 (3.4); P6 MemManage_Handler 0x1D0, 0x50 B; P7 main 0x220; P8 Reset 0x3AC, Default
  0x400; P9 slot 4 0x1D1; P10 and.w r3,#0x80; P11 orr.w #0x70000; P12 ldr literal (RBAR, RLAR),
  mov.w (0x44, 0x5; "or movs" ungraded); P13 mov.w ← 0xDEADBEEF, ldr ← 0x2000_8040, str; P14 bp #2
  0x2A8, bp #3 0x210.
Lock flags (recorded, grades stand): P4 value vs own rule (1-byte before 4-byte); P2 +0x74 vs P8
  +0x60; P12 "or" → mov.w graded; P9 line 22 → 23; P14 "estimated" = graded.

### 3.5 build — session 21, 2026-11-10 15:12 (graded 15:13)
Result: 0/0; FLASH 1176 B, RAMB 32 B; text 1171 data 4 bss 28. .text 0x3B3 @0xE0; .data LMA 0x494;
  .bss 0x1C @0x2000_8004. Symbols: uart4_putc 0xE0, SysTick 0x114, LP_FLEXCOMM4 0x14C, UsageFault
  0x168, BusFault 0x180 (0x50), MemManage_Handler 0x1D0 (0x50), main 0x220 (0x1C0), Reset 0x3E0,
  Default 0x434, uart4_puts 0x438; g_cfsr 0x800C, g_bfar 0x8010, g_mmfar 0x8014, tick.0 0x8018,
  g_bfar_valid 0x801C, g_mmfar_valid 0x801D, __bss_end__ 0x8020. .isr_vector slot 4 0x1D1, 5 0x181,
  6 0x169, Default 0x435. MemManage_Handler: push {r7}; CFSR → g_cfsr 0x1DA; and.w r3,#0x80 0x1E0;
  MMFAR ldr 0x1E8–0x1EA → str g_mmfar 0x1EE; strb 1 0x1F4; else 0x1F8–0x202; park nop 0x206 / b.n
  0x208. main: orr.w #0x70000 0x2BC; dsb 0x2C2 isb 0x2C6; RNR movs #0 0x2CC; RBAR ldr ← 0x2000_8045
  0x2D2; RLAR ldr ← 0x2000_8041 0x2D8; MAIR0 movs #0x44 0x2DE; CTRL movs #5 0x2E4; dsb 0x2E8 isb
  0x2EC; ldr r3 ← 0x2000_8040 0x2F0; ldr r2 ← 0xDEADBEEF 0x2F2; str r2,[r3] 0x2F4.
Learned: 4-aligned group in source order (g_mmfar before tick.0), 1-byte objects after, ALIGN(4) →
  bss 0x1C (3.4 pad absorbed g_mmfar_valid); 0xDEADBEEF not a modified immediate → literal;
  small immediates → movs; main +0x44 (5×6 + 8 − 2 + 32); text +0x94 → code after main +0x94.
Grades: P1 ✅ P2 ❌ P3 ❌ P4 ❌ P5 ✅ P6 ✅ P7 ✅ P8 ❌ P9 ✅ P10 ✅ P11 ✅ P12 ½ P13 ½ P14 ❌ → 8/14.
  Board: bp #2 0x2F4 (trigger str), bp #3 0x206 (park nop). Board predictions B1–B15 issued.
  Bench Map v149.

### 3.5 board predictions — session 21, 2026-11-10 15:45 (lock check)
B1 pc 0x220; B2 MPU_TYPE 0x800, MPU_CTRL 0, CFSR 0, HFSR 0, SHCSR 0x0001_0000, MMFAR 0x2000_FFFC,
  BFAR 0x2000_FFFC; B3 r2 0x2000_8040, r3 0xDEADBEEF; B4 0x1D0 MemManage_Handler; B5 sp 0x2000_FF88;
  B6 lr 0xFFFF_FFE9; B7 xpsr 0x0900_0034; B8 {0xDEADBEEF, 0x2000_8018, 0x500B_4030, 0x1, 0x4, 0x387,
  0x2F4, 0x0100_0000}; B9 CFSR 0x82; B10 MMFAR 0x2000_8040, BFAR 0x2000_8040; B11 SHCSR 0x0001_0001,
  HFSR 0; B12 g_cfsr 0x82, g_mmfar 0x2000_8040, g_mmfar_valid 1; B13 MPU_CTRL 5, sp 0x2000_FF84;
  B14 x/xw 0x20008040 = 0; B15 no "Hello".
Lock flags: B2 reason vs bp #2 after CTRL 0x2E4 + barriers; B2/B11 SHCSR vs own P11 #0x70000; B2
  source D1.2.8 = BPIALL (HFSR D1.2.123 p.1671); B3 vs objdump 0x2F0/0x2F2; B6 reason "non-float"
  vs own B5 FP frame; B7 IPSR 0x34 vs reason "4"; B8 R2/R3 vs own B3 + stacked xPSR vs 3.4 SFPA
  bit 20; B1 symbol vs stop pc (3.4: 0x1D0 / 0x1D6); file names "_3" (2nd this session).
Addendum allowed before Debug. Bench Map v150.

### 3.5 board predictions LOCKED — session 21, 2026-11-10 16:15 (addendum accepted)
B1 pc 0x1D6; B2 MPU_TYPE 0x800, MPU_CTRL 5, CFSR 0, HFSR 0, SHCSR 0x0007_0001, MMFAR 0x2000_FFFC, BFAR
  0x2000_FFFC; B3 r2 0xDEADBEEF, r3 0x2000_8040; B4 0x1D0 MemManage_Handler; B5 sp 0x2000_FF88; B6
  lr 0xFFFF_FFE9; B7 xpsr 0x2910_0004; B8 {0xDEADBEEF, 0x2000_8040, 0x2F4, 0, 0x4, 0x387, 0x2F4,
  0x2910_0000}; B9 CFSR 0x82; B10 MMFAR 0x2000_8040, BFAR 0x2000_8040; B11 SHCSR 0x0007_0001, HFSR 0;
  B12 g_cfsr 0x82, g_mmfar 0x2000_8040, g_mmfar_valid 1; B13 MPU_CTRL 5, sp 0x2000_FF84 (15:45); B14
  0x20008040 = 0 (15:45); B15 no "Hello" (15:45).
Lock flags (recorded): B1 3.4 stop pc vs 3.5 main 0x220; B2 MEMFAULTACT set before trigger vs reason;
  B6 reason self-contradictory (FType 0 = extended); B7 bit 20 in live xPSR vs 3.4 entry 0x2900_0005;
  B8 value/address in R0/R1 slots vs own reason R2/R3.

### 3.5 board run — session 21, 2026-11-10 16:23 (graded)
Launch: "Temporary breakpoint 1, main () at ../source/frdmmcxn236_m33_scratch.c:174", pc 0x226;
  bp #2 0x2F4 (line 224), bp #3 0x206 (line 168), "automatically using hardware breakpoints".
At "Breakpoint 2, 0x000002f4 in main () at …:224": MPU_TYPE 0x0000_0800, MPU_CTRL 5, CFSR 0, HFSR 0,
  SHCSR 0x0007_0000, MMFAR 0x0000_03B4, BFAR 0x0000_03B4, r2 0xDEADBEEF, r3 0x2000_8040.
At "Program received signal SIGSTOP, Stopped (signal). MemManage_Handler () at …:156": pc 0x1D0, sp
  0x2000_FF88, lr 0xFFFF_FFE9, xpsr 0x2900_0004; x/8xw $sp: 0x498, 0x2000_8020, 0xDEADBEEF,
  0x2000_8040, 0x4, 0x41B, 0x2F4, 0x2910_0000; CFSR 0x82, MMFAR 0x2000_8040, BFAR 0x2000_8040, SHCSR
  0x0007_0001, HFSR 0.
At "Breakpoint 3, 0x00000206 in MemManage_Handler () at …:168": g_cfsr 0x82, g_mmfar 0x2000_8040,
  g_mmfar_valid 0x1, MPU_CTRL 5, sp 0x2000_FF84, [0x2000_8040] 0. UART empty.
Learned: privileged store to an AP=RO region → precise MemManage (DACCVIOL + MMFARVALID; RA 0x2F4 =
  the str; RLLLP p.282); MEMFAULTENA → HFSR 0; MEMFAULTACT bit 0 at entry; MPU_TYPE DREGION 8 (Secure,
  measured; RM Table 4 "eight" confirmed); MMFAR = BFAR with BFARVALID 0 → shared (2nd sample;
  inference); VALID-0 FAR = last literal address (0x3B4 ← ldr 0x2F2; 3.4 0x320 ← ldr 0x27A; 2
  samples, inference); stacked R0/R1 = Reset_Handler leftovers (__data_load__ end 0x498,
  __bss_end__ 0x2000_8020; 3.4 0x404 / 0x801C) — inference strengthened; stacked LR 0x41B = Reset
  bl-main return (+0x3A, as 3.4); live xPSR no bit 20, stacked RETPSR SFPA bit 20 (as 3.4); frame
  size and EXC_RETURN carried from 3.4 (session-20 weak point fixed).
Open: [0x2000_8040] = 0 does not prove suppression (unowned RAM, no pre-trigger read).
Grades: B1 ❌ B2 ½ B3 ✅ B4 ✅ B5 ✅ B6 ✅ B7 ❌ B8 ❌ B9 ✅ B10 ✅ B11 ✅ B12 ✅ B13 ✅ B14 ✅ B15 ✅
  → 11.5/15. Asked: Terminate at bp #3 + unplug? Next: (a) suppression re-check / (b)–(d) optional /
  (e) Phase 4. Bench Map v151.

### 3.5a issued — session 21, 2026-11-10 16:42
User choice: (a) suppression re-check, then (e) Phase 4.
3.5a (same image, no rebuild): at bp #2 GDB writes 0x12345678 to 0x2000_8040 (DAP not MPU-checked,
  RVTTN p.317), continue → bp #3 reads the target: pattern = store suppressed, 0xDEADBEEF = written.
  GDB-only state: one write. Predictions A1–A4 asked (A1 pre-write value, A2 readback, A3 at bp #3,
  A4 CFSR/MMFAR at bp #3).
Terminate at bp #3 after the 16:23 run CONFIRMED (user, 16:44). Breakpoints → Remove All before
  relaunch; unplug before A1 (power-off premise).

### 3.5a predictions — session 21, 2026-11-10 16:48 (lock check)
A1 0x0000_0000; A2 0xCAFEBABE; A3 0xCAFEBABE; A4 CFSR 0x82, MMFAR 0x2000_8040.
Lock flags: A2/A3 pattern 0xCAFEBABE vs issued set command 0x12345678 → user to pick (i) CAFEBABE
  command or (ii) addendum 0x12345678; A1 reason circular (assumes suppression under test) and
  "zeroed upon launch" unsourced (SRAM power-up content not in any opened doc).

### 3.5a predictions LOCKED — session 21, 2026-11-10 16:49 (addendum accepted)
A1 0x0000_0000 ("or undefined" ungraded; SRAM power-up content not in any opened doc); A2 0x1234_5678
  (DAP write, RVTTN p.317); A3 0x1234_5678 (store suppressed); A4 CFSR 0x82, MMFAR 0x2000_8040.

### 3.5a store-suppression check — session 21, 2026-11-10 16:52 (graded)
Same 3.5 image, no rebuild. Launch "Temporary breakpoint 1, main () at …:174"; bp #2 0x2F4 (224),
  bp #3 0x206 (168). At "Breakpoint 2, 0x000002f4 in main () at …:224": x/xw 0x20008040 = 0;
  set {unsigned int}0x20008040 = 0x12345678; readback 0x1234_5678. "Program received signal SIGSTOP,
  Stopped (signal). MemManage_Handler () at …:156" → continue. At "Breakpoint 3, 0x00000206 in
  MemManage_Handler () at …:168": [0x2000_8040] 0x1234_5678, CFSR 0x82, MMFAR 0x2000_8040.
SETTLED: MPU-faulting store did not write memory (pattern survived; same precise DACCVIOL fault).
  DAP write with region 0 AP=RO succeeded (RVTTN p.317). A1 = 0 after unplug (2nd sample; power-up
  content still undefined by docs). GDB-only state: one write (lost at power-off).
Grades: A1 ✅ A2 ✅ A3 ✅ A4 ✅ → 4/4. Phase 3 core complete (optional (b)–(d) remain listed).
Bench Map v152.

### Session 21 end (2026-11-10 16:54)
Session ended at the user's request after 3.5a; continuation in a new chat (session 22). Terminate at
  bp #3 after the 3.5a run + board unplugged: CONFIRMED (user, 16:54). Image 3.5 in flash (.c 252 /
  .S 142 / .ld 45): faults on every run before "Hello" (privileged store to MPU region 0 AP=RO at
  0x2F4 → precise MemManage → MemManage_Handler records CFSR/MMFAR → parks at 0x206). GDB-only state
  none (the 3.5a write is lost at power-off). Breakpoints view may still hold 0x2F4 / 0x206 — Remove
  All at the next launch. User choice for next: Phase 4 — per the phase plan, Phase 3 closes first
  with the 5-question self-test + short GDB check + Field Guide Phase 3 sections, then 4.0
  read-only audit (CONTROL_S/NS D1.2.13 p.1480, MSP/PSP/limits, IPSR D1.2.142 p.1707, SHPR2 D1.2.235
  p.1846). Bench Map v153.

### Session 21 summary (2026-11-10)
Scores: 3.5 build 8/14, board 11.5/15, 3.5a 4/4. Compositions: 5 rounds + 3 saved-file rounds.
Closed: real precise MemManage via the Secure MPU (region 0 0x2000_8040–805F privileged RO; RA = the
  faulting str 0x2F4); handler checks MMFARVALID (CFSR bit 7) before using MMFAR; MPU_TYPE DREGION 8
  (measured); MMFAR = BFAR shared (2nd sample, BFARVALID 0); the MPU-faulting store does not write
  memory (3.5a); DAP write passes an RO MPU region (RVTTN p.317 confirmed on hardware); Terminate
  after every run of the session (confirmed). Phase 3 core goals met.
New facts: MemManage vector catch (VC_MMERR → SIGSTOP at entry); MEMFAULTACT bit 0; HFNMIENA acts
  only at negative requested priority (RRHSF p.282); PRIVDEFENA 1 gives privileged code the
  background map; PXN RES0 on Armv8.0-M; MAIR 0x44 = Normal Non-cacheable; 0xDEADBEEF needs a
  literal (not a modified immediate); small immediates → movs; 1-byte .bss objects fill the old pad.
Tutor corrections: 14:05 Select-String paths (.\source\, .\startup\) wrong — both files in source\.
Open: VALID-0 FAR content = last literal address (2 samples, inference); RM Table 4 p.23 "HardFault
  handler" vs TRM p.44 "MemManage handler" (doc discrepancy); TRM Table 3-3 UNALIGN_TRP "fixed at 1"
  vs measured (still open).
Weak points: block of the MPU region shared with live globals (round 1); PRIVDEFENA 0 unanalysed (2
  rounds); HFNMIENA reason 4 rounds; first saved-file send = unedited sources again (3rd session in a
  row with a first-send problem); "_3" file names (2×); copied stop pc from 3.4 (B1); live vs stacked
  SFPA (B7); frame slot order (B8); P4 value vs own rule.
Strengths: own Select-String paste matched the edits (first time); register words RBAR/RLAR
  correct from round 2; MPU_TYPE / CFSR / MMFAR / globals / sp / EXC_RETURN all right on the board;
  frame size and EXC_RETURN carried from 3.4; 3.5a 4/4; addenda fixed flagged inconsistencies.

### Session 22 intake (2026-11-10 18:44)
learning_log.md (3,396 lines, 220 "###" headings, no duplicates) ends with the session-21 summary
  exactly once (line 3375). session21_log_blocks.md (292 lines, 22 blocks): each heading once in the
  log; whole file present verbatim once, contiguous at the end (from line 3105) → nothing missing or
  duplicated (checked by script over the whole log; tail read directly). Saved sources = continuation
  prompt: .c 252 (header 3.5 21 / */ 22; DATARO 50; MPU macros 76–84; g_mmfar 94, g_mmfar_valid 95;
  MemManage_Handler 155–170; CCR 210, RMW 211, dsb 212, isb 213, MPU 215–219, dsb 221, isb 222,
  trigger 224, SYST_RVR 229, Hello 233); .S 142 (slot 4 23 / 5 24 / 6 25; Default_Handler 115–120;
  MemManage pair 139–141; line 142 4 spaces, no EOF newline); .ld 45. md5 .c 2a3ecfb0…, .S 7ecc766b…,
  .ld 83f60f7f… (= session 21). Bench Map read in full (footer v153 = prompt) → v154; 3.5 bld 8/14,
  3.5 11.5/15, 3.5a 4/4 rows added to the score table (missing). Asked: Breakpoints view EMPTY?
  Next: Phase 3 self-test (paper) → GDB check (pc 0x226, x/3i 0x2F0) → Field Guide Phase 3 → 4.0.
### Phase 3 self-test (paper) — session 22, 2026-11-10 19:16 (graded 2.55/5)
Q1 0.6: 5 CFSR decodes right (no D1.2.11 p.1477); BFSR byte 0x82 right, reason "lower byte of
  0x8200" wrong (BFSR = byte 1, 0xE000ED29; MMFSR/BFSR share layout: bit 7 xFARVALID, bit 1 precise
  data error). Q2 0.4: IPSR/HFSR/USGFAULTENA right; SHCSR lost the active bits (3.1b 0x4, 3.1c
  0x0004_0008 measured); MEMFAULTENA-0 case: slot 3 Default_Handler, IPSR 3, HFSR 0x4000_0000 right;
  CFSR 0x0004_0000 vs own text (0x82); SHCSR 0 vs 0x0006_0004; RTKCW/RDQRR p.143 not cited; RM
  Table 4 right. Q3 0.25: slot symbolic ($sp+0x18 → 0x2000_FFA0), frame cited to D1.2.96 (B3.19
  p.107); precise rule RZLHD / TRM bus-error sentence out of scope → RLLLP p.282 + RQLHB p.105; 2.5d-2
  RA 0x226 (isb) not given, RKLWH ≠ return-address rule. Q4 0.6: 3.4 0x320 / 3.5 0x3B4 replaced by
  0x2000_FFFC; UNKNOWN pages + RXPWN/RGBKY right; c right. Q5 0.7: decode right; LIMIT p.1511 (3rd,
  → p.1751/1752); b "or" in every row, first values IACCVIOL / MMFARVALID 0 right, rule RXMRH p.88
  (not RFLDT); c SP = L (RZLZG p.115), no frame → RA method fails, right.
Weak points: "or"/"e.g."/symbolic values back; logged values replaced by remembered ones; rule scope.
Tutor check: RFLDT, RXMRH p.88, RLLLP p.282, RZLHD p.281, RQLHB p.105, RZLZG p.115, RTKCW/RDQRR p.143,
  RKLWH p.104 opened with pdftotext. GDB check issued (image 3.5). Bench Map v156.
### Phase 3 GDB check — session 22, 2026-11-10 19:26
Launch "Temporary breakpoint 1, main () at …:174"; info breakpoints none; $2 = 0x226; x/3i 0x2F0 =
  ldr r3,[pc,#188] (0x3B0) / ldr r2,[pc,#192] (0x3B4) / str r2,[r3,#0] → image 3.5, no rebuild.
  bp #2 0x2F4 (224), bp #3 0x206 (168), hardware.
At "Breakpoint 2, 0x000002f4 in main () at …:224": MMFAR = BFAR = 0x0000_03B4 (= session 21; Q4a).
At "Program received signal SIGSTOP, Stopped (signal). MemManage_Handler () at …:156": sp 0x2000_FF88;
  $sp+0x18 = 0x2000_FFA0 → 0x0000_02F4 = the str (Q3a); x/1bx 0xE000ED28 0x82 (MMFSR), 0xE000ED29
  0x00 (BFSR), CFSR word 0x82 (Q1b); MMFAR = BFAR = 0x2000_8040, BFARVALID 0 (Q4c); SHCSR 0x0007_0001
  (MEMFAULTACT at entry; Q2a).
At "Breakpoint 3, 0x00000206 in MemManage_Handler () at …:168": MPU_RNR 0, RBAR 0x2000_8045, RLAR
  0x2000_8041 (Q5a).
All self-test corrections confirmed; score stays 2.55/5. Q2b (MEMFAULTENA 0) paper only — optional
  extra. Asked: Terminate at bp #3 + unplug? Next: Field Guide Phase 3 → Phase 3 DONE. Bench Map v157.
### Phase 3 closed — session 22, 2026-11-10
Terminate at bp #3 after the GDB check + unplug CONFIRMED (user, 19:29).
Field Guide (doc 8724fa96, rev 31) extended: 7 sections after the CMSIS section — Faults: the alarm
  panel (CFSR map table, HFSR, SHCSR enables/escalation RTKCW/RDQRR p.143, 3.1b vs 3.1c, vector
  catch DEMCR 0x011007F0); Traps DIV_0_TRP / UNALIGN_TRP (3.1–3.2, RCWNS p.228, TRM Table 3-3
  discrepancy); STKOF via MSPLIM (IKDPG/RZLZG p.115, RGNVS p.143); Precise faults (RQLHB p.105,
  RLLLP p.282, TRM §1.4.1; RA table 3.5/3.4/3.2b/3.1b vs 2.5d-2); BusFault via DATARO (3.4); MemManage
  via the MPU (region decode table, MAIR 0x44, PRIVDEFENA RMCCL p.281, HFNMIENA RRHSF p.282, target
  choice, 3.5a RVTTN p.317, RM Table 4 vs TRM §4.1); Fault addresses (shared FAR table, RXMRH p.88,
  RXPWN/RGBKY p.89). Lessons: 9 Phase 3 checklist items + self-test line. Quick reference: Phase 3
  numbers (image 3.5). Still open: Z/C closed (session 16); added VALID-0 FAR content, RM Table 4 vs
  TRM, TRM UNALIGN_TRP, 3.3 no lockup, MSPLIM without ISB, power-up RAM; Next = Phase 4. Intro lines →
  Phase 3 (sessions 1–22). Title still "Phases 0–2" — rename asked.
Phase 3 DONE on the Bench Map (chip "done · self-test 2.55/5", test row added). Bench Map v158.
Next: 4.0 read-only audit (CONTROL, IPSR, MSP/PSP banking, MSPLIM/PSPLIM, SHPR2 — citations opened
  first).  

### 4.0 issued — session 22, 2026-11-10 22:14
learning_log.md re-checked (3,453 lines): old log = exact prefix; 4 session-22 blocks present once;
  line 3410 " ### Phase 3 self-test …" has a leading space → not a heading (fix). Field Guide renamed
  "M33 Field Guide: Phases 0–3 in Plain Words" (doc name + H1, rev 32).
4.0 = read-only audit at stop-at-main, image 3.5, no code change. Reads: control_s, control_ns, msp_s,
  psp_s, msp_ns, psp_ns, msplim_s, psplim_s, msplim_ns, psplim_ns, $sp, $xpsr (IPSR), SHPR2
  0xE000ED1C, SHPR2_NS 0xE002ED1C.
Sources opened (pdftotext): RCNMS/RRPKP/RCMQP p.69; RWVRK/IWCFH p.70; RGKVQ/RHVGB/INMBL p.73; RDTBJ
  p.75; RBHDK p.77; RRDLR/RTXRW/IDMLS/RMDXK/ILVWN p.78; CONTROL D1.2.13 p.1480–1482 (UPAC_EN 7,
  PAC_EN 6, UBTI_EN 5, BTI_EN 4 banked, RES0 without PACBTI; SFPA 3 not banked, RAZ/WI from NS; FPCA 2
  not banked; SPSEL 1 banked; nPRIV 0 banked; all Warm reset 0); IPSR D1.2.142 p.1707 (8:0, not
  banked); MSPLIM D1.2.177 p.1757 / PSPLIM D1.2.218 p.1814 (LIMIT 31:3, banked, Warm reset 0); SHPR2
  D1.2.235 p.1846 (0xE000ED1C; PRI_11 SVCall 31:24 banked, reset 0; 23:0 RES0; SHPR2_NS 0xE002ED1C
  RES0 to NS software and the debugger). GDB names known from the log: control_s/control_ns (1b.4b),
  msp_s/msp_ns (1a.5a), msplim_s/psplim_s (3.0). Predictions G1–G14 asked. Bench Map v159.
  
### 4.0 predictions — session 22, 2026-11-11 09:04 (lock check)
G1 control_s 0; G2 control_ns 0; G3 msp_s 0x2000_FFF0; G4 psp_s 0; G5 msp_ns 0; G6 psp_ns 0; G7
  msplim_s 0; G8 psplim_s 0; G9 msplim_ns 0; G10 psplim_ns 0; G11 $sp 0x2000_FFF0 = msp_s; G12 IPSR 0,
  Thread; G13 SHPR2 0; G14 SHPR2_NS 0.
Lock flags: G3 reason vs own files (Reset_Handler push, "sub sp,#16 (or similar)", 0x2001_0000 − 8 −
  16 ≠ 0x2000_FFF0, log entry/halt unnamed); G7 "3.3 MSPLIM code runs after stop-at-main" vs .c 3.5;
  G1/G2 independent 0s vs D1.2.13 banking (FPCA/SFPA not banked; SFPA RAZ/WI from NS), reset value
  alone; G5/G6 "uninitialized (0)"; G4/G9/G10/G11 no source or log entry; G12 unsourced clause.
Addendum allowed before the run. Bench Map v160.

### 4.0 predictions LOCKED — session 22, 2026-11-11 09:22 (addendum accepted)
G1 control_s 0x0000_000C; G2 control_ns 0x0000_0008; G3 msp_s 0x2000_FFE8; G4 psp_s 0; G5 msp_ns 0;
  G6 psp_ns 0; G7 msplim_s 0; G8 psplim_s 0; G9 msplim_ns 0; G10 psplim_ns 0; G11 $sp 0x2000_FFE8 =
  msp_s; G12 IPSR 0, Thread; G13 SHPR2 0; G14 SHPR2_NS 0.
Lock flags (recorded, grades stand): G1 float lines 175–176 vs stop line 174 (1b.4b read at
  for(;;)); G3 "sub sp,#16" not from the 3.5 objdump, "log 3.1a/3.5" unnamed; G4–G6 RRDLR p.78 states
  no reset value; G11 RGKVQ/RHVGB not about stack selection (IDMLS p.78). Run issued. Bench Map v161.
  
### 4.0 read-only audit — session 22, 2026-11-11 09:29 (graded)
Same image 3.5, no rebuild. "Temporary breakpoint 1, main () at …:174"; info breakpoints none; $2 =
  0x226; x/3i 0x2F0 = ldr r3 (0x3B0) / ldr r2 (0x3B4) / str r2,[r3,#0].
info registers: control_s 0, control_ns 0, msp_s 0x2000_FFF0, psp_s 0, msp_ns 0, psp_ns 0xFFFF_FFFC,
  msplim_s 0, psplim_s 0, msplim_ns 0, psplim_ns 0 (all names accepted). $sp 0x2000_FFF0 (= msp_s);
  $xpsr 0x6900_0000 (IPSR 0 → Thread; Z C Q T). SHPR2 0xE000ED1C 0 (SVCall level 0); SHPR2_NS
  0xE002ED1C 0 (RES0 to debugger, D1.2.235 p.1846).
Learned: FPCA 0 at main — first FP instruction is line 175, after the halt; CPACR enable doesn't set
  FPCA (D1.2.13 p.1482); 1a.5a control_s 0 at main, 1b.4b 0xC at for(;;). sp = 0x2001_0000 − 8 (push
  {r7,lr}) − 8 (sub sp,#8); bl main pushes nothing. SFPA RAZ/WI from NS (p.1481). PSP_NS 0xFFFF_FFFC
  with no writer in our image; bits 1:0 = 0 (RXPWM p.79); reset value not in opened docs → open
  (test: read at Reset_Handler after Restart). Unbanked FPCA in the NS view untested (FPCA 0 here).
Grades: G1 ❌ G2 ❌ G3 ❌ G4 ✅ G5 ✅ G6 ❌ G7 ✅ G8 ½ G9 ½ G10 ½ G11 ❌ G12 ✅ G13 ✅ G14 ✅ → 8.5/14.
Weak point: addendum moved G1/G2/G3 from right values to wrong ones (flags asked for reasons, not
  values). Asked: Terminate at main + unplug? Next (proposed): 4.1 Thread on PSP_S. Bench Map v162.
  
### 4.1 issued — session 22, 2026-11-11 09:33
Terminate at main after 4.0 + board unplugged: CONFIRMED (user).
4.1 = Thread mode on PSP_S, observed through the existing 3.5 MemManage (store at the trigger;
  handler unchanged). Composition C1–C9 asked: C1 PSP area (not .bss ≤0x2000_8020, not MPU region
  0x8040–805F, not MSP min 0x2000_FF84; alignment + rule); C2 placement vs float lines 175–176 and
  trigger; C3 msr psp inline asm (::: style), RBRLT p.116; C4 CONTROL RMW (MRS/OR/MSR), before/after
  values, why not a constant (MSR CONTROL writes nPRIV/SPSEL/FPCA/SFPA, C2.4.126 p.763 lines 108–117);
  C5 ISB (RSNGJ p.73) + DSB question; C6 -O0 r7 frame pointer vs new SP; C7 handler stack (RTXRW
  p.78), no handler/.S change; C8 GDB halts + read lists (addresses after objdump); C9 header after
  line 21 + edit positions.
Sources opened (pdftotext): RSNGJ/RHVGB/INMBL p.73; RTXRW/IDMLS p.78; RXPWM/RJXJM p.79; RPBVF p.109;
  RBRLT p.116; MSR C2.4.126 p.760–763; MRS C2.4.125 p.755 (located); EXC_RETURN D1.2.96 p.1628–1629.
  Bench Map v163.
  
### 4.1 composition round 1 — session 22, 2026-11-11 10:13
Accepted: C1 PSP_S top 0x2000_B000 (8-aligned; RXPWM/RJXJM p.79, RPBVF p.109 to cite); C4 RMW
  mrs → |= (1u<<1) → msr, CONTROL_S 0xC → 0xE (p.763 lines 108–117 to cite); C7 handler on MSP, no
  handler/.S change (RTXRW p.78 to cite); C9 header "4.1: Thread mode on the process stack (PSP_S)"
  after line 21.
Fix in round 2: C2 no line number; reason (prologue/f corruption) contradicts own C6 (locals via r7);
  C9 "after line 184" = between LED comment 184 and PDDR 185; C3 ": )" and C4 no clobber → ":::"
  style + "memory"; RBRLT p.116 uncited; C5 DSB not answered from the Phase 2 barrier rule
  (memory-mapped store vs special-register write); C6 MSP_S after switch + handler push vs main's r7
  frame; C8 stop-at-main "*0x186" (temp bp #1; not from any image), SIGSTOP "*0x1D0" as a bp
  (vector catch), GDB names exc_return/ipsr/cfsr/mmfar → $lr/$xpsr/x/1wx; missing msp_s, psp_s,
  control_s, frame x/8xw at entry; 0x2000B000u literal → own macro PSP_S_TOP with line + comment.
Bench Map v164.

### 4.1 composition round 2 — session 22, 2026-11-11 10:21
Accepted: C1 0x2000_B000 (RXPWM/RJXJM p.79, RPBVF p.109); C3 msr psp "r"(PSP_S_TOP) + "memory",
  RBRLT p.116; C4 RMW mrs/|=(1u<<1)/msr + "memory", CONTROL_S 0xC → 0xE, p.763 lines 108–117; C5 ISB
  only, no DSB (special-register write, not memory-mapped; RSNGJ p.73); C7 RTXRW/IDMLS p.78; macro
  PSP_S_TOP after line 84.
Fix in round 3: C2/C9 "before line 215 (REG32(MPU_TARGET_ADDR) = 0xDEADBEEFu)" — line 215 = MPU_RNR,
  trigger = 224; floats "170–171" → 175–176; C6 MSP_S 0x2000_FFE8 vs 4.0 measured 0x2000_FFF0
  (ctrl_val effect via objdump), "main's frame on PSP_S" (r7 frame on MSP); C8 SIGSTOP "sp = psp_s"
  and frame "at msp_s" contradict the design, SPSEL claim = prediction; trigger reads msp_s/psp_s;
  macro comment without source. Bench Map v165.
  
### 4.1 composition accepted — session 22, 2026-11-11 10:27 (rounds 1–3)
C1 PSP_S_TOP 0x2000_B000 (8-aligned; RXPWM/RJXJM p.79, RPBVF p.109; clear of .bss ≤0x2000_8020, MPU
  0x8040–805F, MSP min 0x2000_FF84). C2/C9 after line 222 (isb), before 224 (trigger). C3 msr psp
  "r"(PSP_S_TOP) "memory", not limit-checked (RBRLT p.116). C4 mrs → ctrl_val |= (1u<<1) → msr
  control, "memory"; CONTROL_S 0xC → 0xE; constant would clear FPCA/SFPA (C2.4.126 p.763 lines
  108–117). C5 ISB only (RSNGJ p.73; special-register write, no DSB). C6 MSP_S after switch from
  objdump. C7 handler on MSP (RTXRW/IDMLS p.78), no handler/.S change. C8 temp bp #1 → bp after isb →
  bp trigger str → SIGSTOP (vector catch) → bp park; read lists incl. msp_s/psp_s/control_s/$lr/
  CFSR/MMFAR/frame. Macro after line 84 with source comment; header after line 21.
Corrections carried (recorded): C6 "hardware stacking on MSP_S" → frame on the preempted context's
  stack = PSP_S (RWYWW p.104, RPBVF p.109), only the handler push on MSP; C8 frame at psp_s read at the
  SIGSTOP, not the pre-entry value.
Errors fixed across rounds: line 184 (LED block); line 215 mislabelled as the trigger; floats
  "170–171"; ": )" clobber; stop-at-main "*0x186"; SIGSTOP as a bp; exc_return/ipsr/cfsr/mmfar GDB
  names; MSP_S 0x2000_FFE8 from old G3; main's frame "on PSP_S"; frame "at msp_s".
File edit issued; expected header 22 / */ 23, macro 86, block 225–231, trigger 233, 261 lines.
  Bench Map v166.
  
### 4.1 saved-file check round 1 — session 22, 2026-11-11 11:23
User Select-String (from source\): 3.5 header 21, 4.1 header 22, */ 23; MPU_TARGET_ADDR 85; PSP_S_TOP
  87 (no comment — agreed comment missing); main 175; isb 216 (SHCSR pair) / 225 (MPU pair); block
  msr psp 228, ctrl_val 229, mrs 230, |= 231, msr control 232, isb 233 (RSNGJ); trigger 235; isb 253
  (ISPR pair); Count 263 (expected 261 → lines 86, 226–227, 234 unseen; likely blanks + block
  comment). .c not attached.
Asked: add the macro comment on line 87; show lines 84–88 and 224–236 with numbers + Count; attach .c.
  Bench Map v167.
  
### 4.1 saved-file check round 2 — sources frozen — session 22, 2026-11-11 11:29
File attached; diff vs 3.5 (.c 252) = agreed edits only: header 22 "4.1: Thread mode on the process
  stack (PSP_S)" (*/ 23); PSP_S_TOP 87 with source comment (RAMB .ld line 10, RJXJM p.79) + blank
  88; blank 226 + block 227–233 (comment, msr psp "r"(PSP_S_TOP) "memory", uint32_t ctrl_val, mrs
  control, |= (1u<<1), msr control, isb RSNGJ p.73); trigger 235. .c 263 lines, md5 97e4a1b1…, CRLF;
  .S 142 / .ld 45 unchanged. Sources frozen for 4.1.
Build predictions P1–P12 asked (warnings; text/data/bss; main + stop pc; block start; PSP_S_TOP load;
  block size; ctrl_val location; bp after isb; trigger str; MemManage + park; Reset/Default; slot 4).
  Bench Map v168.
  
### 4.1 build predictions — session 22, 2026-11-11 12:10 (lock check)
P1 0/0; P2 1195 / 4 / 28; P3 main 0x168, stop 0x16E; P4 0x220; P5 ldr literal "4 B"; P6 24 B; P7 r3;
  P8 0x238; P9 0x2FA; P10 0x1D0 / 0x206; P11 Reset 0x3E0, Default 0x434; P12 0x1D1.
Lock flags: P3 = image 2.5d values (3.5 build main 0x220; 4.0 pc 0x226); P4 = 3.5 main start (block
  after line 225 isb); P8 vs P9 (trigger = ldr, ldr, str); P11 unchanged vs P2/P6 main growth (Reset
  follows main); P5 mixed sizes; P6 not itemised, "orr/mov"; P7 hedge + reason vs -O0 named locals
  (f in 3.5 objdump); P1 reason not evidence. Addendum allowed. Bench Map v169.
  
### 4.1 build predictions LOCKED — session 22, 2026-11-11 12:12 (addendum accepted)
P1 0/0; P2 text 1219 / data 4 / bss 28; P3 main 0x220, stop 0x226; P4 symbolic (ungraded); P5 ldr
  literal 2 B + 4 B word; P6 24 B (ldr 2 + lit 4 + msr psp 4 + mrs 4 + orr 4 + msr control 4 + isb
  2); P7 [r7, #n] (n not given); P8 / P9 symbolic (ungraded); P10 MemManage 0x1D0, park 0x206; P11
  Reset 0x3F8 (Default not given); P12 0x1D1.
Lock flags (recorded, grades stand): P2 base 1195 = own earlier prediction (3.5 text 1171); P6 isb 2 B
  vs size rule 4 B; P6 no ctrl_val str/ldr vs own P7; P4/P8/P9 no value. Build commands issued
  ($tb/$od/$nm/$sz from Debug\). Bench Map v170.
  
### 4.1 build — session 22, 2026-11-11 12:23 (graded 12:24)
Result: 0/0; FLASH 1208 B, RAMB 32 B; text 1203 data 4 bss 28. .text 0x3D3 @0xE0; .data LMA 0x4B4;
  .bss 0x1C @0x2000_8004 (globals = 3.5). Symbols: uart4_putc 0xE0, SysTick 0x114, LP_FLEXCOMM4 0x14C,
  UsageFault 0x168, BusFault 0x180, MemManage_Handler 0x1D0 (0x50, park nop 0x206), main 0x220
  (0x1E0), Reset 0x400, Default 0x454, uart4_puts 0x458. .isr_vector slot 4 0x1D1, 5 0x181, 6 0x169,
  Default 0x455. main: prologue push {r7,lr} / sub sp,#8 / add r7,sp,#0 (stop pc 0x226); f at
  [r7,#0]; MPU dsb 0x2E8 isb 0x2EC; 4.1 block 0x2F0 ldr r3 ← 0x2000_B000 (lit 0x3CC), 0x2F2 msr PSP,r3
  (f383 8809), 0x2F6 mrs r3,CONTROL (f3ef 8314), 0x2FA str [r7,#4], 0x2FC ldr, 0x2FE orr.w #2, 0x302
  str, 0x304 ldr, 0x306 msr CONTROL,r3 (f383 8814), 0x30A isb; trigger ldr 0x30E (← 0x2000_8040),
  ldr 0x310 (← 0xDEADBEEF), str 0x312.
Learned: -O0 named local stored/reloaded around each statement (+4 × 2 B); isb = 4 B; ctrl_val at
  [r7,#4] → frame stays 8 B → MSP_S at main 0x2000_FFF0; SYSm in encodings = C2.4.126 table (PSP 0x09,
  CONTROL 0x14); main +0x20 = 30 code + 4 literal − 2 pad.
Grades: P1 ✅ P2 ❌ P3 ✅ P4 – P5 ✅ P6 ❌ P7 ½ P8 – P9 – P10 ✅ P11 ❌ P12 ✅ → 5.5/12 (P4/P8/P9
  ungraded). Board: bp #2 0x30E, bp #3 0x312, SIGSTOP 0x1D0, bp #4 0x206. Board predictions B1–B15
  asked. Bench Map v171.
  
### 4.1 board predictions — session 22, 2026-11-11 13:02 (lock check)
B1 0xE; B2 0x2000_FFE8; B3 0x2000_FFE8; B4 0x2000_B000; B5 0x2000_B000; B6 0x1D0; B7 0x2000_FFE8; B8
  0x2000_FFE8; B9 0x2000_B000; B10 0xFFFF_FFE9; B11 0xC; B12 0x0900_0034; B13 {0x498, 0x2000_8020,
  0xDEADBEEF, 0x2000_8040, 0x4, 0x41B, 0x31E, 0x2910_0004}; B14a 0x82; B14b 0x2000_8040; B15
  0x2000_FFE8.
Lock flags: FFE8 vs 4.1 build (frame 8 B) + 4.0 msp_s at main; B2 value MSP vs own reason (Thread on
  PSP); B9 "retains" vs own B13 (frame on PSP; RJXJM p.79 / RPBVF p.109), read address = stack top;
  B10 hex vs own SPSEL = 1 decode, "FType 0/1"; B11 vs Field Guide entry rule (FPCA/SFPA); B12 IPSR
  0x34 vs own "4" (2nd session, 3.5 B7); B13 LR/RA/R0 = 3.5 values vs 4.1 build (Reset 0x400, str
  0x312, __data_load__ 0x4B4), RETPSR IPSR = interrupted mode; B15 "remains" vs push {r7} at 0x1D0;
  B14a name, B5 label. Addendum allowed. Bench Map v172.

### 4.1 board predictions LOCKED — session 22, 2026-11-11 13:16 (addendum accepted)
B1 0xE; B2 0x2000_B000; B3 0x2000_FFF0; B4 0x2000_B000; B5 0x2000_B000; B6 0x1D0; B7 0x2000_FFF0;
  B8 0x2000_FFF0; B9 0x2000_AFA8; B10 0xFFFF_FFE9; B11 0xC; B12 0x0100_0004; B13 {0x4B8, 0x2000_8020,
  0xDEADBEEF, 0x2000_8040, 0x4, 0x43B, 0x322, 0x2910_0000}; B14a 0x82; B14b 0x2000_8040; B15
  0x2000_FFEC.
Lock flags (recorded, grades stand): B9 arithmetic (0x2000_B000 − 0x68); B10 hex vs own bit list;
  B11 reason self-contradictory; B12 "Q/APSR flags" vs hex; B13 RA 0x322 vs own B5 / build str 0x312,
  "__bss_end__ shifted" vs build. Run issued: temp bp #1 (:177, pc 0x226), bp #2 0x30E, bp #3 0x312,
  SIGSTOP, bp #4 0x206; Terminate at bp #4. Bench Map v173.

### 4.1 board run — session 22, 2026-11-11 13:30 (graded)
Launch "Temporary breakpoint 1, main () at …:177", pc 0x226; x/3i 0x30E = ldr r3 (0x3D0) / ldr r2
  (0x3D4) / str r2,[r3,#0] → image 4.1. bp #2 0x30E (235), bp #3 0x312 (235), bp #4 0x206 (171).
At "Breakpoint 2, main () at …:235" (pc 0x30E): control_s 0xE, msp_s 0x2000_FFF0, psp_s 0x2000_B000,
  $sp 0x2000_B000. At "Breakpoint 3, 0x00000312": $sp 0x2000_B000.
At "Program received signal SIGSTOP, Stopped (signal). MemManage_Handler () at …:159": pc 0x1D0, $sp
  0x2000_FFF0 = msp_s, psp_s 0x2000_AF98, control_s 0, $lr 0xFFFF_FFED, $xpsr 0x2900_0004; x/8xw
  0x2000_AF98: 0x4B8, 0x2000_8020, 0xDEADBEEF, 0x2000_8040, 0x4, 0x43B, 0x312, 0x2910_0000; CFSR
  0x82, MMFAR 0x2000_8040.
At "Breakpoint 4, 0x00000206 in MemManage_Handler () at …:171": $sp 0x2000_FFEC.
Learned: CONTROL RMW + ISB → Thread on PSP_S (RSNGJ p.73); MSP_S untouched (0x2000_FFF0). Exception
  from Thread/PSP stacks on PSP (RWYWW p.104, RPBVF p.109): 26 words (FPCA 1), 0x2000_B000 − 0x68 =
  0x2000_AF98, no pad (RETPSR bit 9 0). EXC_RETURN 0xFFFF_FFED (S1 DCRS1 FType0 Mode1 SPSEL1 ES1,
  D1.2.96). Handler on MSP (RTXRW p.78), push {r7} → 0x2000_FFEC; CONTROL_S 0 in handler (SPSEL by
  RHVGB p.73; FPCA/SFPA cleared on entry). R0 = __data_load__ end 0x4B8, R1 = __bss_end__ (3rd
  sample, inference); LR 0x43B = Reset bl-main return (0x400 + 0x3A + 1); RA 0x312 = the str
  (precise). Live xPSR no SFPA, RETPSR bit 20 set (as 3.4/3.5).
Grades: B1–B8 ✅ B9 ❌ B10 ❌ B11 ❌ B12 ❌ B13 ½ B14a ✅ B14b ✅ B15 ✅ → 11.5/16.
Weak points: right reason, wrong number (B9 arithmetic, B10 hex); B11 Field Guide entry rule unused;
  B12 dropped C/Q. Asked: Terminate at bp #4 + unplug? Next (proposed): 4.2 unprivileged Thread
  (nPRIV) + privileged-only access; 4.3 SVC back. Bench Map v174.

### Plan check — session 22, 2026-11-11 13:37
Pace measured: 22 sessions / ~29 days (≈0.75/day); phases 1–3 = 8 / 6 / ~6.5 sessions. Phase 4 at
  4.1 done. Remaining estimate (tutor, extrapolated): P4 rest 4–5, P5 7–9, P6 6–8, P7 3–4, P8 4–5,
  P9 3–4, P10 4–5, P11 3–4, P12 8–10, P13 6–10 → ~48–64 sessions → late Jan–mid Feb 2027 at
  current pace (March if slower). Speed levers: addendum values only from traces, back-decode every
  hex, Select-String before every file send; optional lighter format (merged build+board
  predictions) from Phase 7 — decision deferred to Phase 6 close.  


### Time box + GitHub — session 22, 2026-11-11 13:47–14:39
Decision (user, 13:47): finish by 2026-12-06 (job search; interview-ready proof sooner). Plan: wk 1
  (11–17 Nov) GitHub → 4.2 unprivileged Thread → 4.3 SVC → short P4 test; wk 2 (18–24 Nov) Phase 5
  two-task PendSV switcher on PSP stacks; wk 3 (25 Nov–1 Dec) minimal Phase 6 FreeRTOS CM33_NTZ port
  on our startup/.ld, 2 tasks + a queue; 2–5 Dec packaging (READMEs, Field Guide to P6, interview
  drill bank, resume bullets); 6 Dec travel buffer. After: revision drills; P7–P12 optional. Lighter
  format until then: 6–8 prediction rows, build + board predictions in one message, tutor drafts
  routine code; lock / hardware evidence / log unchanged.
4.1 Terminate + Remove All Terminated: CONFIRMED (user, 14:05).
Git (user, 14:05): option C + public. Workspace repo: Count 0 tracked files from the scratch folder;
  "frdmmcxn236_m33_scratch/" added to .git/info/exclude → gone from status (hello_world changes left
  alone). New repo: git init -b main in frdmmcxn236_m33_scratch\. First git add staged Debug/,
  .launch, .settings/ — .gitignore had been saved as "gitignore" → git rm -r --cached, renamed,
  re-added → 8 files (.cproject, .gitignore, .project, README.md, learning_log.md, m33_scratch.ld,
  source .c, .S). Author Mohammed Hafiz, GitHub noreply email. Root commit 4b89487 "Phases 0-4.1:
  bare-metal Cortex-M33 on FRDM-MCXN236". Password push refused (GitHub needs browser or token) →
  credential.helper manager, browser sign-in → pushed to
  github.com/hafeezmhd/cortex-m33-bare-metal-mcxn236 (public), main tracks origin/main.
Next: 4.2 unprivileged Thread mode (lighter format). Bench Map v178.

### 4.2 issued — session 22, 2026-11-11 15:11 (lighter format)
4.2 = Thread unprivileged: CONTROL.nPRIV RMW + ISB after the 4.1 block (after line 233), 3.5 MPU
  unchanged (region 0 only, PRIVDEFENA 1). Tutor draft: header after line 22 + 5 lines (comment, mrs,
  |= (1u<<0), msr control, isb RSNGJ p.73); ctrl_val reused (line 229); trigger line 235 kept.
User asked Q1 CONTROL value written + bits kept; Q2 first faulting access (fetch/data, address from
  the 4.1 objdump + new block size, MMFSR bit, MMFARVALID + rule, does line 235 run); Q3 stacking
  privilege (Stack() p.2077 lines 22–27), PSP region, second MMFSR bit, how to tell from GDB whether
  the frame was written (RQSSB p.148 IMPDEF; DAP not MPU-checked RVTTN p.317).
Sources opened (pdftotext): IWCFH p.70; RMCCL p.281; RLLLP p.282; RXMRH p.88; MMFSR D1.2.167 p.1740
  (IACCVIOL 0, DACCVIOL 1, MUNSTKERR 3, MSTKERR 4, MLSPERR 5, MMFARVALID 7); Stack() E2.1 p.2077;
  PushStack E2.1.335 p.2061; RQSSB/RGJJG/RVKTX p.148; RGKVQ p.73; RRTKK/RNDML/RNSWG p.267; SHCSR
  usage constraints p.1836 (unprivileged access generates a fault; kept for 4.2b). Bench Map v180.
  
### 4.2 reasoning round 1 — session 22, 2026-11-11 15:55
Q1 accepted: CONTROL_S 0xF (RMW keeps SPSEL, FPCA, SFPA; p.763, D1.2.13) — "or 0xE" hedge noted.
Q2 redo: first fault named as the data store to 0x2000_8040 — RMCCL p.281 (background map for
  privileged accesses only) + RLLLP p.282 bullet 3 not applied to the next unprivileged access of any
  kind; MMFARVALID tied to the wrong access type (RXMRH p.88); "does line 235 run" to re-answer.
Q3 redo: "handler always privileged" vs Stack() p.2077 lines 22–27 + PushStack line 29 (mode =
  CurrentMode() before entry); "PSP not in any restricted region" = the problem under RMCCL; MSTKERR
  left conditional; GDB method → pre-fill pattern at bp #2 (3.5a method), range + command asked.
Bench Map v181.

### 4.2 reasoning accepted — session 22, 2026-11-11 16:11 (round 2)
Q2: next access after the ISB = unprivileged instruction fetch; no region (RMCCL p.281 background map
  privileged only; RLLLP p.282 bullet 3) → IACCVIOL, MMFARVALID 0 (RXMRH p.88); line 235 never runs.
Q3: entry stacking unprivileged (Stack() p.2077 lines 22–27, PushStack line 29 mode = CurrentMode())
  → MSTKERR; pre-fill method accepted.
Corrected (recorded): fill range 0x2000_AFA8 / AF40 / 79A8 → 0x2000_AF98–0x2000_AFFF (26 words below
  0x2000_B000; AFA8 slip 2nd time); scalar-to-array GDB set invalid → while-loop provided.
File edit issued: header after 22, block after 233; expected header 23 / */ 24, block 236–240,
  trigger 242, 269 lines. Bench Map v182.
  
### 4.2 file edit — session 22, 2026-11-11 16:26
Select-String (source\): 4.1 header 22, 4.2 header 23, */ 24; isb 217 / 226 (old pairs); 4.1 block
  ctrl_val 230, mrs 231, |= (1u<<1) 232, msr 233, isb 234; blank 235; 4.2 block comment 236, mrs 237,
  |= (1u<<0) 238, msr 239, isb 240; trigger 242; isb 260; Count 270 (expected 269: extra blank 235,
  harmless). Sources frozen for 4.2 (.S/.ld unchanged).
Predictions R1–R8 asked (one message, before the build): text; first unprivileged fetch address /
  RA; CFSR; MMFAR (VALID 0); psp_s; EXC_RETURN; words overwritten of 26 pre-filled at 0x2000_AF98
  (RQSSB p.148); HFSR (RGJJG/RVKTX p.148).
  
### 4.2 predictions — session 22, 2026-11-11 16:36 (lock check)
R1 1219; R2 0x27A; R3 0x1; R4 0x27A; R5 0x2000_AF98; R6 0xFFFF_FFE9; R7 0; R8 0.
Lock flags: R1 16 B vs 4.1 build lesson (-O0 str/ldr around ctrl_val, isb 4 B); R2/R4 0x27A = old
  image (4.1: isb 0x30A → block starts 0x30E); R3 drops own accepted Q3 MSTKERR; R4 "fetch address"
  vs own Q2/RXMRH p.88 + logged valid-0 pattern (last literal/data address); R6 0xFFFF_FFE9 vs own
  SPSEL 1 + 4.1 measured 0xFFFF_FFED (3rd); R7 reason ties stacking fault to the fetch (RQSSB = the
  stacking accesses). Addendum allowed. Bench Map v183.
  
### 4.2 build — session 22, 2026-11-11 16:40
0/0; FLASH 1232 B, RAMB 32 B; text 1227 data 4 bss 28 (4.1: 1203 → +24). main 0x220, prologue as 4.1,
  4.1 block 0x2F0–0x30D unchanged; 4.2 block 0x30E mrs r3,CONTROL / 0x312 str [r7,#4] / 0x314 ldr /
  0x316 orr.w #1 / 0x31A str / 0x31C ldr / 0x31E msr CONTROL,r3 / 0x322 isb (24 B); trigger ldr r3
  0x326 (← 0x2000_8040 lit 0x3E8), ldr r2 0x328 (← 0xDEADBEEF lit 0x3EC), str 0x32A.
Partial grades: R1 ❌ (1227; block 24 B), R2 ❌ (0x326; 0x32E = movw RVR). R3–R8 after the board.
  bp #2 0x30E confirmed (first 4.2 mrs, still privileged).
  
### 4.2 board run — session 22, 2026-11-11 16:49 (graded)
Launch "Temporary breakpoint 1, main () at …:178", pc 0x226; x/4i 0x30E = mrs r3,CONTROL / str
  [r7,#4] / ldr / orr.w #1 → image 4.2. bp #2 0x30E (237), bp #3 0x206 (172).
At "Breakpoint 2, main () at …:237": pc 0x30E, control_s 0xE, psp_s 0x2000_B000; x/26xw 0x2000_AF98
  all 0 (pre-fill loop not run).
At "Program received signal SIGSTOP, Stopped (signal). MemManage_Handler () at …:160": pc 0x1D0, lr
  0xFFFF_FFED, control_s 0x1, msp_s 0x2000_FFF0, psp_s 0x2000_AF98; CFSR 0x0000_0011, HFSR 0, MMFAR =
  BFAR = 0x2000_AFB0, SHCSR 0x0007_0001; x/26xw 0x2000_AF98 all 0.
At "Breakpoint 3, 0x00000206 in MemManage_Handler () at …:172": pc 0x206.
Learned: unprivileged fetch at 0x326 in no region → IACCVIOL (RMCCL p.281, RLLLP p.282 b3),
  MMFARVALID 0 (RXMRH p.88); entry stacking unprivileged (Stack() p.2077) → MSTKERR; no frame word
  written (real frame ≠ all zero), PSP still moved to 0x2000_AF98, EXC_RETURN 0xFFFF_FFED, HFSR 0, no
  lockup. VALID-0 FAR = 0x2000_AFB0 = frame + 0x18 (RA slot): last data access = a stacking write
  (4th sample of the pattern); suggests RA pushed first, stacking abandoned at first fault (RQSSB
  p.148 IMPDEF; 1 sample, inference). CONTROL_S 0x1 in handler: nPRIV kept, SPSEL/FPCA/SFPA cleared;
  handler privileged by mode (RWVRK p.70). RAM zero after power cycle (3rd sample).
Grades: R1 ❌ R2 ❌ R3 ❌ R4 ❌ R5 ✅ R6 ✅ R7 ✅ R8 ✅ → 4/8.
Weak points: hex encoding (R3 0x1001 for bits 0+4), size multiplier (R1), R4 code vs data address,
  pre-fill loop skipped. Asked: Terminate at bp #3? Next (proposed): 4.3 SVC back to privileged —
  (a) MPU off or (b) unprivileged flash + PSP regions. Bench Map v185.
  
### Session 22 end (2026-11-11 17:31)
Session ended at the user's request; continuation in a new chat (session 23) with
  continuation_prompt_session23.txt. Image 4.2 in flash (first unprivileged fetch 0x326 → MemManage
  IACCVIOL + MSTKERR, no frame stacked → parks at 0x206). Terminate after every run + board unplugged:
  CONFIRMED. GitHub: 4b89487 → 4e83466 → 67e831f → 5dce57e (+ this log commit). 4.3 issued, not yet
  edited (user owes SVC_Handler + Q1–Q3). TUTOR CORRECTION: 4.3 globals go after line 99
  (g_mmfar_valid), not 98. Bench Map v187.

### Session 22 summary (2026-11-10 / 2026-11-11)
Scores: P3 self-test 2.55/5; 4.0 8.5/14; 4.1 build 5.5/12, board 11.5/16; 4.2 4/8.
Closed: Phase 3 (self-test + GDB check + Field Guide Phase 3, renamed Phases 0–3). Phase 4: banked
  state at main measured (CONTROL S/NS 0, MSP_S 0x2000_FFF0, PSP_NS 0xFFFF_FFFC, limits 0, SHPR2 0);
  Thread on PSP (frame on PSP, EXC_RETURN 0xFFFF_FFED, handler on MSP); unprivileged Thread under a
  one-region MPU faults on its first fetch (IACCVIOL) and its entry stacking is unprivileged (MSTKERR,
  no frame, PSP still moved).
Decisions: TIME BOX to 2026-12-06 (job search) + lighter format; Git option C, public GitHub repo
  github.com/hafeezmhd/cortex-m33-bare-metal-mcxn236; 4.3 with the MPU off.
New facts: -O0 stores/reloads named locals around each statement; MSR CONTROL writes nPRIV/SPSEL/FPCA/
  SFPA (RMW needed); background map is privileged-only (RMCCL); stacking privilege = interrupted
  context (Stack() p.2077); VALID-0 FAR = last data address (4 samples, inference); CONTROL_S keeps
  nPRIV in Handler mode.
Weak points: hex encoding and subtraction (right reason, wrong number); "× 4" size counts; addenda
  changing right values; values from older images; skipped run steps; leading spaces in log headings.
Strengths: 4.1 B1–B8; 4.2 reasoning round 2; GitHub setup end to end.
### Session 23 intake (2026-11-11 17:40)
learning_log.md 3,789 lines, 251 "###" headings, all at column 1, no duplicates; ends with the
  session-22 summary exactly once (line 3775). Old-log prefix check not possible (previous log not
  attached). Gap: Bench Map v187 entries "4.2 predictions LOCKED (16:39)" and "4.3 issued (16:59)"
  had no log block → restored below with their original times. Sources: .ld 45 / .S 142 md5 =
  session 21 (unchanged); .c 270 lines, CRLF, md5 037214a2… = image 4.2. TUTOR CORRECTION (prompt
  line map): LPUART4_DATARO 52 (not 51), SCB_CCR 70 (not 69), SCB_CFSR_MMFARVALID_Msk 85 (not 84).
  Bench Map v187 → v188.
Intake answers (17:55): git HEAD = origin/main = 6b717cf "log: session 22 end + summary" (on 5dce57e)
  → session-22 end commit pushed. IDE Breakpoints view EMPTY. Bench Map v189.
### 4.2 predictions LOCKED — session 22, 2026-11-11 16:39 (restored session 23; addendum accepted)
R1 1235; R2 0x32E; R3 0x0000_1001; R4 0x32C; R5 0x2000_AF98; R6 0xFFFF_FFED; R7 0; R8 0.
Lock flags (recorded, grades stand): R1 "8 × 4 B" vs own list (four 2-byte str/ldr); R3 hex vs own
  bits 0 + 4; R4 0x32C is a code address — logged valid-0 pattern = address the last data access
  read (3.5: 0x3B4 = literal word read by ldr 0x2F2). Build + run issued in one go (bp #2 0x30E,
  bp #3 0x206). Bench Map v184.
### 4.3 issued — session 22, 2026-11-11 16:59 (restored session 23)
4.2 Terminate CONFIRMED; 67e831f (4.2 code) + 5dce57e (4.2 log) pushed. Option (a): MPU off for 4.3
  (MPU_CTRL 0, region writes kept; RJVJC/RDNXT p.281). Tutor draft: .c header, MPU_CTRL 0x0, globals
  g_svc_num / g_svc_count, svc #0 after the 4.2 isb; .S slot 11 → SVC_Handler + weak pair + header.
  User composes SVC_Handler (PSP frame RA → imm8 at RA−2, nPRIV clear RMW + isb, count) + Q1–Q3.
  Sources opened: SVC T1 C2.4.242 p.947 (0xDF imm8, 16-bit); RQLHB p.105 bullet 3 (SVCall RA = next
  instruction); RWCGV p.121; RQRWD p.119; RHVGB p.73; RJVJC p.281. Bench Map v186.
### 4.3 composition check — session 23, 2026-11-11 19:16 (one round, accepted with corrections)
Handler accepted: tst lr,#4 / ite eq / mrseq msp / mrsne psp → stacked_sp; RA = stacked_sp[6];
  imm8 = ((uint8_t *)RA)[-2]; CONTROL RMW clears bit 0 + isb; g_svc_num, g_svc_count++. lr =
  EXC_RETURN at the tst relies on the -O0 leaf prologue (push {r7}) — check in objdump (inference).
Corrections carried (recorded): placement "around line 170 in …_4.c" → after line 174 of
  frdmmcxn236_m33_scratch.c ("_N" slip, 3rd session); Q1 frame is 26 words (FPCA 1 after lines
  179–180; 4.1 measured 0x2000_B000 → 0x2000_AF98), +0x18 holds (State context at frame base, B3.19
  p.107), slot names ReturnAddress/RETPSR; Q2 "or" alternative (first used), citations RQLHB p.105
  b3, C2.4.242 p.947, D1.2.3 p.1459, RXKDD p.105; Q3 RMW does not preserve Thread SPSEL/FPCA — entry
  already changed them (RHVGB p.73; 4.1 control_s 0, 4.2 0x1 in handler); privileged MSR CONTROL
  writes SPSEL/FPCA (C2.4.126 p.763 l.108–112), SPSEL only unused in Handler (INMBL p.73); return
  restores SPSEL from EXC_RETURN (RWCGV p.121) and FPCA = NOT FType (RQRWD p.119); nPRIV carries ✅.
  No citations in Q1–Q3 (asked).
Sources opened (pdftotext): RWCGV p.121; RQRWD p.119; RGKVQ/RSNGJ/RHVGB/INMBL p.73; RQLHB/RXKDD
  p.105; SVC C2.4.242 p.947; MSR C2.4.126 p.763; EXC_RETURN p.1628; frame figure p.107.
File edit issued: .c header 24 / */ 25, globals 101–102, handler 179–200, main 202, MPU_CTRL 249,
  svc 267–268, trigger 270, 298 lines; .S header 9, slot 11 line 31, SVCall pair 144–146, 147 lines.
  Bench Map v190.
### 4.3 saved-file check round 1 — session 23, 2026-11-16 10:36
Select-String (source\): header 4.3 24, */ 25; g_svc_num 102, g_svc_count 103; SVC_Handler 180
  (tst lr 184, stacked_sp[6] 190, [-2] 191, g_svc_num 192, &= ~ 196, g_svc_count++ 200); main 203;
  MPU_CTRL 0 250; svc #0 270; trigger 272; Count 300 (expected 298: +1 before the globals, +1 between
  250 and 270 — lines 99–104, 264–272 asked). .S Count 147, header 4.3 line 9; slot 11 / pair not
  shown — TUTOR CORRECTION: pattern '\*/$' matched every vector comment, -First 12 cut the output
  (logged rule ignored) → Select-String 'SVC' asked. Bench Map v191.
### 4.3 saved-file check round 2 — sources frozen — session 23, 2026-11-16 10:37
Files attached; diff vs 4.2 = agreed edits only: header 24 (*/ 25); globals 102–103 (after the old
  blank 101) + blank 104; blank + SVC_Handler 180–201 + blank; MPU_CTRL 0x0 at 250; blank 268, 4.3
  comment 269, svc #0 270 (trigger 272). .S: header 4.3 line 9 (*/ moved); slot 11 line 31 =
  SVC_Handler; blank + comment + .weak/.thumb_set SVC_Handler 144–147 after the old 4-space line 143;
  EOF newline now present. .c 300 lines md5 8ebfd572…, .S 147 md5 59c309ec…, CRLF; .ld unchanged.
  The two extra lines vs expected 298 = blanks (harmless). Sources frozen for 4.3. R1–R8 asked.
  Bench Map v192.
### 4.3 predictions — session 23, 2026-11-16 10:44 (lock check)
R1 1271; R2 0x220 / slot 11 0x0000_0221; R3 0x2F4; R4 0x2F6; R5 0; R6 0x0000_000C / 0x0000_000C;
  R7 0xFFFF_FFE9; R8 "Hello".
Lock flags: R1 base 1171 = 3.5 text vs 4.2 measured 1227, "4.2 +16 B" vs logged 24 B block, "~58"
  not a count, MPU_CTRL edit uncounted; R2 placement rule/group not named; R3 "shifted down" vs own
  R2/R1 (function inserted before main), base = 3.5 trigger vs 4.2 objdump (isb 0x322, trigger
  0x326); R4 inherits R3; R5 no line 270 / C2.4.242; R6 "entry clears nPRIV" vs own Q3 + 4.2
  measured CONTROL_S 0x1 in handler, "preserves FPCA/SFPA" vs 19:16 correction (RHVGB p.73) + 4.1
  control_s 0 in handler; R7 hex vs own SPSEL=1 decode (4th) + 4.1/4.2 measured; R8 "Hello before
  the SVC" vs .c lines 270/281, lines 292–296 not addressed. Addendum allowed until the build.
  Bench Map v193.
### 4.3 build — session 23, 2026-11-16 10:50 (predictions locked as sent: build started, no addendum)
size text 1327 data 4 bss 36. nm: uart4_putc 0xE0, SysTick 0x114, LP_FLEXCOMM4 0x14C, UsageFault
  0x168, BusFault 0x180, MemManage 0x1D0, SVC_Handler 0x220 (0x60), main 0x280 (0x1FC), Reset 0x47C,
  Default 0x4D0, uart4_puts 0x4D4, __data_load__ 0x530; .bss g_svc_num 0x2000_8018, g_svc_count
  0x801C, tick.0 0x8020, g_bfar_valid 0x8024, g_mmfar_valid 0x8025, __bss_end__ 0x2000_8028.
  .isr_vector slot 11 (0x2C) 0x0000_0221, word1 0x47D, Default 0x4D1. SVC_Handler: push {r7} / sub
  sp,#20 / add r7,sp,#0; tst.w lr,#4 0x226 / ite eq / mrseq MSP 0x22C / mrsne PSP 0x230; ldr
  [r3,#24] 0x238; subs #2 / ldrb 0x23E–0x240; str g_svc_num 0x248 (lit 0x278); mrs CONTROL 0x24A;
  bic.w #1 0x252; msr CONTROL 0x25A; isb 0x25E; count 0x262–0x26A (lit 0x27C); bx lr 0x276. main:
  4.2 isb 0x382, svc 0 (df00) 0x386, trigger ldr 0x388, str 0x38C; bl uart4_puts 0x39E; for(;;) nop
  0x3DA / b.n 0x3DC; pool pad nop 0x3DE.
IDE build (10:49): 0 errors / 0 warnings; FLASH 1332 B (1327 + 4 + 1 pad), RAMB 40 B
  (0x2000_8000–0x2000_8027); size line = objdump size.
Learned: 1327 = 1227 (4.2) + 96 (SVC_Handler) + 2 (svc) + 2 (pool pad); MPU_CTRL movs #5 → #0 same
  size; SVC_Handler has literals → 4-aligned group, source order after MemManage (0x1D0 + 0x50);
  lr untouched before tst (leaf prologue) — confirmed in the listing.
Partial grades: R1 ❌ (1327) R2 ✅ (0x220 / 0x0000_0221) R3 ❌ (0x386). R4–R8 after the board.
Board issued: bp #2 0x386, #3 0x220, #4 0x262, #5 0x388, #6 0x3DA; Terminate at #6; COM3 after
  RESET without debugger. Bench Map v194.
### 4.3 board run — session 23, 2026-11-16 10:58 (graded 11:02)
Launch "Temporary breakpoint 1, main () at …:205", pc 0x286; bp #2 0x386 (270), #3 0x220 (181),
  #4 0x262 (200), #5 0x388 (272), #6 0x3DA (298), all hardware.
At "Breakpoint 2" (0x386, svc): control_s 0xF, psp_s 0x2000_B000, msp_s 0x2000_FFF0.
At "Breakpoint 3, SVC_Handler () at …:181" (0x220): lr 0xFFFF_FFED, xpsr 0x6900_000B (IPSR 11
  SVCall; Z C Q T), control_s 0x1, psp_s 0x2000_AF98, msp_s 0x2000_FFF0, SHCSR 0x0007_0080
  (SVCALLACT 7 + MEM/BUS/USGFAULTENA); x/8xw 0x2000_AF98: 0x534, 0x2000_8028, 0, 0xF, 0x4, 0x4B7,
  0x388, 0x6910_0000.
At "Breakpoint 4" (0x262): control_s 0x0; g_svc_num 0; g_svc_count 0.
At "Breakpoint 5, main () at …:272" (0x388): $sp = psp_s 0x2000_B000, control_s 0xE, msp_s
  0x2000_FFF0, g_svc_count 1.
At "Breakpoint 6, 0x000003da in main () at …:298": control_s 0xE, [0x2000_8040] 0xDEADBEEF,
  g_lpflexcomm4_irq_count 1. Terminate at bp #6 CONFIRMED.
COM3 after RESET (no debugger): "Hello" / "IRQ 39 taken".
Learned: with the MPU off, unprivileged fetch + svc work; SVCall RA = next instruction 0x388
  (RQLHB p.105 b3); frame 26 words on PSP (FPCA 1), EXC_RETURN 0xFFFF_FFED; entry keeps nPRIV and
  clears SPSEL/FPCA/SFPA (control_s 0x1; RHVGB p.73); handler RMW clears nPRIV → 0x0 (C2.4.126
  p.763, isb RSNGJ p.73); return: SPSEL ← EXC_RETURN.SPSEL (RWCGV p.121), FPCA ← NOT FType (RQRWD
  p.119), SFPA ← RETPSR bit 20 → control_s 0xE = privileged Thread on PSP; nPRIV is the only bit
  that carries. Stacked R3 0xF = 4.2 block's CONTROL value, R2 0 = movs r2,#0 at 0x344 (MPU_CTRL);
  R0/R1 = Reset_Handler leftovers (0x534 = __data_load__ end, __bss_end__ 0x2000_8028 — 4th sample);
  LR 0x4B7 = Reset bl-main return | 1. 3.5 trigger store now completes (MPU off, privileged).
Grades: R1 ❌ R2 ✅ R3 ❌ R4 ❌ R5 ✅ R6 ❌ R7 ❌ R8 ❌ → 2/8.
Weak points: every miss had its value in the log and was flagged at lock (4.2 objdump base for
  R1/R3/R4; 4.2 CONTROL_S 0x1 in handler for R6; 4.1/4.2 0xFFFF_FFED for R7 — 4th hex miss; R8
  program order) → no addendum was sent; "~" size again. 4.3 DONE. Bench Map v196.
### Phase 4 self-test (paper) — session 23, 2026-11-16 11:10 (graded 1.8/3)
Q1 0.8: a decode right (D1.2.96 p.1628; RES1 23:7 / RES0 bit 1 omitted); b PSP_S 0x2000_AF98 26
  words FPCA 1 right — "additional FP context" ≠ FP context (B3.19 p.107–108), no log entry (½);
  c 0xFFFF_FFE9 / MSP_S / 0x2000_FF88 right, no reasons (½).
Q2 0.5: a entry row nPRIV 0 ✗ — measured control_s 0x1 at 4.3 bp #3 (3rd time today); other rows
  right; b nPRIV untouched by entry/return (only msr, C2.4.126 p.763 l.108–109); SPSEL ← EXC_RETURN
  (RWCGV p.121), not "stacked CONTROL"; FPCA ← NOT FType (RQRWD p.119); SFPA ← RETPSR bit 20; entry
  clears SPSEL (RHVGB p.73); c idea right, RGKVQ p.73 not cited (½).
Q3 0.5: a MPU_CTRL 5 vs 0 right; no rule IDs; "DACCVIOL" vs measured IACCVIOL + MSTKERR (RMCCL
  p.281, Stack() p.2077, RJVJC p.281); b address symbolic (= 0x386, svc after isb 0x382) ✗, CFSR
  0x1 ✗ (= 0x11, stacking also unprivileged), SVC_Handler never runs ✅, g_svc_count 0 ✅.
Weak points: carrying measured values (entry CONTROL), rule IDs, objdump addresses.
GDB check: proposed skip — all board-checkable items measured in the 4.3 run (control_s 0x1 /
  0x0 / 0xE, EXC_RETURN 0xFFFF_FFED, frame 0x2000_AF98); optional 4.3b (MPU_CTRL 5) for Q3b.
  Bench Map v197.
### Phase 4 closed — session 23, 2026-11-16 11:11–11:25
GDB check skipped (user, 11:11): every board-checkable self-test item measured in the 4.3 run.
Field Guide (doc 8724fa96, rev 32 → 41) renamed "M33 Field Guide: Phases 0–4 in Plain Words" (doc
  name + H1; intro "Phase 4 (sessions 1–23)") and extended: Modes, privilege and the two stacks
  (4.0–4.1: CONTROL bits D1.2.13 p.1480, MSR CONTROL p.763 → RMW + ISB RSNGJ p.73; 4.0 audit; PSP
  frame 0x2000_AF98, EXC_RETURN 0xFFFF_FFED); Dropping privilege under the MPU (4.2: RMCCL p.281,
  RLLLP p.282, RXMRH p.88, Stack() p.2077, CFSR 0x11, FAR 0x2000_AFB0, RGKVQ p.73); SVC: asking for
  privilege back (4.3: C2.4.242 p.947, RQLHB p.105, D1.2.96 p.1628; CONTROL_S table 0xF/0x1/0x0/0xE
  with RHVGB p.73, C2.4.126 p.763, RWCGV p.121, RQRWD p.119); EXC_RETURN table + 0xFFFF_FFED row;
  Lessons: 6 Phase 4 items + self-test line; Quick reference: Phase 4 numbers (image 4.3); Still
  open: PSP_NS 0xFFFF_FFFC, entry-stacking order (RQSSB), unprivileged SCS access fault, FPCA in
  CONTROL_NS; Next = Phase 5.
Phase 4 DONE on the Bench Map (self-test 1.8/3). Bench Map v198.
### Phase 5 step list proposed — session 23, 2026-11-16 11:25 (tutor plan, not yet approved)
5.0 design on paper (two task stacks in RAMB clear of .bss ≤0x2000_8028 and MSP; TCB = saved PSP
  per task; initial fake frame: exception-return part + software-saved R4–R11; start EXC_RETURN;
  cite B3.19 p.107, D1.2.96) → 5.1 PendSV_Handler in .S (save R4–R11 on PSP, store PSP, switch, load
  next PSP, restore, bx lr; slot 14 + weak pair; PendSV lowest priority SHPR3 PRI_14) → 5.2 first
  task start via an exception return (reuse the 4.3 SVC path or pend PendSV from main) → 5.3
  SysTick pends PendSV (ICSR.PENDSVSET) every N ticks; task A LED, task B UART; GDB saved PSPs,
  frames at a switch, CYCCNT cost of one switch → 5.4 FP in the tasks (FType test, vstmdb/vldmia
  S16–S31 in PendSV, per-task EXC_RETURN, LSPACT/FPCAR) — may move after 6 Dec → Phase 5 self-test +
  Field Guide Phase 5. User reply ("go" / changes) pending.
### Session 23 end (2026-11-16 11:48)
Session ended at the user's request; continuation in a new chat (session 24) with
  continuation_prompt_session24.txt. Image 4.3 in flash (unprivileged main → svc 0 → SVC_Handler
  clears nPRIV → privileged; MPU off; prints "Hello" / "IRQ 39 taken"; for(;;) at 0x3DA). Terminate
  after the last run CONFIRMED (bp #6). GitHub: 6b717cf pushed at intake; owed: code commit "4.3: …"
  + log commit (session-23 blocks) — confirm at session-24 intake. Phase 5 step list awaiting
  approval. Bench Map v199.
### Session 23 summary (2026-11-11 17:40 → 2026-11-16 11:48)
Scores: 4.3 2/8 (build R1–R3 1/3); Phase 4 self-test 1.8/3.
Closed: 4.3 SVC back to privileged (CONTROL_S 0xF → 0x1 → 0x0 → 0xE; RA = next instruction 0x388;
  imm8 from RA−2; nPRIV the only bit that carries); Phase 4 (self-test, GDB check skipped, Field
  Guide Phases 0–4). Log gap from session 22 (4.2 LOCKED, 4.3 issued) restored.
Tutor corrections: prompt line map (DATARO 52, CCR 70, MMFARVALID_Msk 85 on image 4.2); Select-String
  '\*/$' matched every vector comment and -First 12 cut the .S check.
New facts: SVCall IPSR 11, SHCSR SVCALLACT bit 7 (0x0007_0080 with the 3 enables); handler entry
  keeps nPRIV; return restores SPSEL/FPCA/SFPA from EXC_RETURN/RETPSR; SVC_Handler with literals →
  4-aligned group; -O0 leaf leaves lr = EXC_RETURN for an inline tst; no vector catch for SVCall.
Weak points: lock flags ignored (no addendum; 7 flagged misses); entry CONTROL value (3× in one day);
  EXC_RETURN hex vs own SPSEL (4th); base addresses from older images; program order; rule IDs and
  symbolic addresses in the self-test; "_N" file name + "around line N".

### Session 24 intake (2026-11-16 12:02)
learning_log.md 3,960 lines, 265 "###" headings, all at column 1, no duplicates; ends with the
  session-23 summary exactly once (line 3948); session-23 blocks 3791–3960 present once. Cosmetic:
  no blank line before "### Session 23 intake". Block file not attached; old-log prefix check not
  possible. Sources: .c 300 md5 8ebfd572…, .S 147 md5 59c309ec…, .ld 45 → image 4.3, unchanged.
  Bench Map v199 → v200.
### 5.0 issued — session 24, 2026-11-16 12:13 (paper, lighter format)
Intake answers: git HEAD = origin/main = e254435 "log: session 23 intake + 4.3 SVC + Phase 4
  closed" on c881678 / 6375ed1 (4.3 code) → owed commits done; status M learning_log.md (to
  commit with the 5.0 log). Breakpoints view EMPTY. Phase 5 step list approved ("go").
5.0: user composes D0 main after start, D1/D2 stacks, D3 TCB + globals, D4 initial frame word by
  word, D5 start EXC_RETURN (8-bit back-decode), D6 initial PSPs; Q1 frame vs FType, Q2 LR slot,
  Q3 PendSV lowest priority.
Sources opened (pdftotext): ICSR PENDSVSET bit 28 W1S, banked, p.1676; B3.10 p.84 PendSV row;
  RCMTC p.80 (PendSV 14); SHPR3 PRI_14 23:16 p.1847; B3.19 figure p.107; EXC_RETURN p.1628–1629;
  RETPSR D1.2.221 p.1817 (T 24 / SFPA 20 / SPREALIGN 9 on p.1818). Bench Map v201.
### 5.0 partial send — session 24, 2026-11-16 18:25 (D1–D3 flagged; D0, D4–D6, Q1–Q3 owed)
Theory detour (18:08): ARM vs NXP by address (no-address core regs + 0xE000_xxxx PPB = DDI0553/TRM;
  0x4/0x5xxx_xxxx peripherals + memory map = RM; meeting points: IRQ numbers, priority bits,
  MPU region count); ~20 core registers by job; NXP = 5-gate pattern (clock, reset, clock select,
  pin mux, peripheral); recall by the step where each value was measured.
D1 Task A 0x2000_8C00–0x2000_8FFF (top 0x2000_9000, 1 KB); D2 Task B 0x2000_9C00–0x2000_9FFF (top
  0x2000_A000, 1 KB); D3 TCB_t {volatile uint32_t *pxTopOfStack; const char *pcTaskName}, globals
  pxTaskA, pxTaskB, volatile TCB_t *pxCurrentTCB, .bss.
Flags: F1 size without a reason (frame, exception stacking, call depth); F2 PSP_S_TOP is a point,
  main's PSP range depends on D0; F3 new .bss globals vs MPU_TARGET_ADDR 0x2000_8040 (line 272);
  F4 volatile on pointee vs pointer; F5 field offsets/struct size for the asm; F6 initialised
  pcTaskName → .data, typedef not shown; F7 px prefix on structs, pxCurrentTCB = FreeRTOS global
  (Phase 6 clash, inference). Arithmetic and 8-alignment right. Bench Map v202.
### 5.0 check — session 24, 2026-11-16 18:37 (D0, D4–D6; Q1–Q3 + fixes owed)
Accepted: D5 EXC_RETURN 0xFFFF_FFFD (low byte 1111 1101: S 1, DCRS 1, FType 1, Mode 1, SPSEL 1,
  bit 1 0, ES 1 — back-decode matches; differs from 4.1 measured 0xFFFF_FFED only in FType); D6
  initial PSPs 0x2000_8FC0 / 0x2000_9FC0 (top − 0x40); D4 16-word layout +0…+60 (R4 lowest … R11,
  then R0 R1 R2 R3 R12 LR ReturnAddress RETPSR), RETPSR 0x0100_0000 (T 1, SPREALIGN 0, consistent
  with 8-aligned hardware-frame base 0x2000_8FE0).
Flags: F8 D0 "or bypass" (delete taken), FreeRTOS vTaskStartScheduler instead of our main, line
  272 + MPU block undecided; F9 PC symbolic + bit-0 hedge (RWCGV p.121); F10 LR symbolic (Q2);
  F11 "FPU disabled" vs CPACR enable in Reset_Handler; F12 all-zero values vs RAM-reads-0 pattern;
  F13 DCRS/ES → no Additional state context uncited (RWCGV p.121); F14 back-check on stack, not
  frame. Source opened: RWCGV p.121 ("Bit[0] of the ReturnAddress is discarded"; Additional state
  context popped if S 1 and ES 0 or DCRS 0). Bench Map v203.
### 5.0 fixes — session 24, 2026-11-16 18:48 (D0 accepted, F3 closed)
D0 ACCEPTED: delete 4.1 PSP switch, 4.2 nPRIV, 4.3 svc call, MPU block (246–253) and line 272;
  Phase 5 main = board/UART init, TCBs + initial frames, own PendSV start (no FreeRTOS).
F3: .bss end 0x2000_8028 + 0x14 = 0x2000_803C (arithmetic right); store to 0x2000_8040 deleted
  → margin moot, closed.
Flags: F15 "aligns up to 0x2000_8040" / "at or just below" (two values; ALIGN(4) .ld line 43 on
  0x803C); F16 SVC_Handler + g_svc_num/g_svc_count keep or delete (ties to 5.2 start path);
  F17 F2 implied (main on MSP, PSP_S_TOP line 89 unused) — state it. Still owed: Q1–Q3, F1,
  F4–F7, F9–F14. Bench Map v204.
### 5.0 theory detour — session 24, 2026-11-16 18:54 (F4 method)
Explained with a different example (UART ISR write pointer): volatile binds to what follows
  the * (pointer variable) or precedes the type (pointee); read right to left. Volatile affects
  only C accesses — PendSV in .S is unaffected; decide per object: written by PendSV AND read
  by C? Own templates: REG32 (pointee volatile), g_lpflexcomm4_irq_count line 91. F4 decision
  left to the user (table: saved-PSP field, current-task pointer, stack words).
### 5.0 Q1–Q3 check — session 24, 2026-11-16 19:02 (one round; corrections carried)
Q1: FType selects 8 vs 26 words (D1.2.96 p.1628–1629) ✅; consequence CORRECTED — State context at
  the frame base in both shapes (B3.19 figure p.107), so R0…RETPSR from the same offsets, PC right,
  no INVSTATE (T 1); mismatch = psp_s off by 0x48 after the start: FType 1 on 26 words leaves 18
  words; FType 0 on 16 words unstacks 18 words above the stack top + FPCA ← 1 (RWCGV p.121, RQRWD
  p.119) — inference, untested. Same mechanism as F11.
Q2: trap-on-return idea ✅; still symbolic ("such as b ."); LR slot consumed by the task's bx lr /
  pop pc (BX C2.4.29 p.584: bit[0] rule) vs PC slot discarded bit 0 (RWCGV p.121) → F10.
Q3: reason accepted; corrections: "e.g. 0xFF" hedge (3 bits, 2.2a 0xFF → 0xE0); IRQ 39 = level 0
  (IPR9 never written; 0 measured 2.5b-1/2.5c-1), not 4/0x80; SysTick 4 = 0x80 (line 283) ✅;
  SHPR3 p.1847 = register, priority rule RCJDM/RRGCH p.93, deferral = tail-chain RFKXX p.127 (2.6).
Sources opened: BX C2.4.29 p.584 ("bit[0] must be 1 … INVSTATE UsageFault"); RWCGV p.121.
Still owed: F1, F4–F7, F9–F17. Bench Map v205.
### 5.0 closed — session 24, 2026-11-16 19:10 (F1–F17 checked; corrections carried)
Accepted: F4 (uint32_t * volatile saved-SP field; current-TCB pointer volatile both sides), F5
  (offsets 0/4, size 8), F6 (.bss, name assigned at run time), F10 (LR bit 0 = 1, C2.4.29 p.584),
  F11 rule (no FP in tasks until 5.4), F16 keep SVC_Handler + slot 11 + g_svc_*.
Corrected (carried): F1 "~" counts, main not in a task chain, nested frames on MSP (4.1); F7
  answered strings — FreeRTOS names (tskTaskControlBlock/TCB_t/pxCurrentTCB/prvTaskExitError) →
  m33_tcb_t, g_tcb_a, g_tcb_b, g_cur_tcb, task_exit_trap; F9 bit 0 discarded (RWCGV p.121),
  INVSTATE from RETPSR.T 0; "D1.2.19 p.1481" = Dn register (invalid citation); F11 no NOCP (CPACR
  on) — failure = shared S16–S31 + 26-word frame vs FType-1 PendSV; lazy stacking already on (LSPEN
  1); F12 two values + watermark → 0xA000_00nn / 0xB000_00nn; F13 Additional state context (R4–R11
  + integrity signature) ≠ Additional FP context, RWCGV p.121 (ES 1, DCRS 1 → not popped); F14
  0x2000_9000 − 0x2000_8FC0 = 0x40 = 16 × 4; F15 0x803C already aligned → __bss_end__ 0x2000_803C
  (inference); F17 main on MSP, PSP_S_TOP deleted.
Note: several answers described FreeRTOS's port instead of our design (generic-system pattern).
FINAL DESIGN: stacks A 0x2000_8C00–0x2000_8FFF (top 0x2000_9000), B 0x2000_9C00–0x2000_9FFF
  (top 0x2000_A000); PSP_A 0x2000_8FC0, PSP_B 0x2000_9FC0; frame 16 words (R4–R11 +0…+28, R0 R1
  R2 R3 R12 LR RA RETPSR +32…+60), RETPSR 0x0100_0000, LR = task_exit_trap|1; EXC_RETURN
  0xFFFF_FFFD; no FP in tasks until 5.4. 5.0 DONE. Next: 5.1 PendSV_Handler. Bench Map v206.
### 5.1 issued — session 24, 2026-11-16 22:43 (lighter format)
Log commit fe969db "log: session 24 intake + 5.0 scheduler design" pushed (37 insertions vs 8
  issued blocks — counts asked: "^### 5.0" 7, "^### Session 24 intake" 1).
5.1 = scheduler code without a trigger (PendSV pended only in 5.2). Tutor draft: .c header 25;
  SCB_SHPR3_PRI14 66; TASK_A/B_STACK_TOP 89–90 (replace MPU_TARGET_ADDR + PSP_S_TOP); m33_tcb_t
  106–109; g_tcb_a/b, g_cur_tcb, g_cnt_a/b 111–115; task_exit_trap 215, task_a 221, task_b 229,
  task_frame_init 238 (body = C1); main 243; old 246–272 (MPU block, 4.1/4.2/4.3, trigger) → PRI_14
  0xE0 + names + two task_frame_init calls 286–291; 318 lines with a 1-line C1. .S header 9–10,
  slot 14 line 35 → PendSV_Handler, PendSV_Handler 124–129 after Default_Handler with .ltorg; no
  weak pair (strong definition in the .S); 155 lines. Draft syntax-checked (scratch copy).
User composes: C1 task_frame_init body; C2 PendSV_Handler core; Q1 first entry (g_cur_tcb 0, LR at
  entry from main, LR before bx lr); Q2 R4–R11 vs State context + scratch registers; Q3 harmful
  SysTick preemption point.
Sources opened (pdftotext): STMDB C2.4.223 p.908–909; LDM C2.4.76 p.659, operation p.662; RWYWW
  p.104 (step 4 LR = EXC_RETURN, step 8 SPSEL ← 0). Bench Map v207.
### Log repair — session 24, 2026-11-16 22:52
fe969db held only 2 of 7 "### 5.0" blocks (grep counts 2 / intake 1). All session-24 blocks
  re-issued as one file (session24_log_blocks.md: intake → 5.1 issued + this block); the partial
  session-24 tail replaced by the file. Expected after repair: "^### 5.0" 7, "^### 5.1" 1,
  "^### Session 24 intake" 1, "^### Log repair" 1.

### Field Guide register map — session 24, 2026-11-16 23:31
Field Guide (doc 8724fa96, rev 40 → 42): new section "Register map: ARM vs NXP, by job" before
  Quick reference — owner rule by address (no address / 0xE000_xxxx = DDI0553; 0x4/0x5xxx_xxxx +
  memory map = RM); ARM table 19 jobs with DDI0553 section + logged value + step; NXP table by the
  five gates with RM section + step (1e.3a, 1e.3e, 1d, 3.4); meeting points (IRQ numbers, 3 priority
  bits, 8 MPU regions). Bench Map v210.
### Theory detour — session 24, 2026-11-17 12:48 (own startup code?)
Yes: startup_m33.S + m33_scratch.ld hand-written in Phase 1 (1a.3 .ld memory map, __stack_top,
  .isr_vector first; 1a.4 vector table + Thumb bit + ROM header slots 8–10/13 = 0, RM Table 158;
  1b.3 .data copy / .bss zero; 1b.4b CPACR FPU enable). No SDK startup, no SystemInit: core runs on
  the ROM's 48 MHz FRO (1e.2a). Phase 5 touches only slot 14 + PendSV_Handler.
### 5.1 composition check — session 24, 2026-11-17 13:18 (one round; corrections carried)
Theory detour (12:48): own startup code? Yes — startup_m33.S + m33_scratch.ld hand-written in
  Phase 1 (1a.3/1a.4/1b.3/1b.4b); no SDK startup, no SystemInit (ROM's 48 MHz FRO, 1e.2a).
C1 accepted: 16 words below the top, R0–R3/R12, RETPSR 0x0100_0000, sp = frame base. Corrected:
  FreeRTOS names/signature again (TCB_t, pxTopOfStack, prvTaskExitError, uint32_t * top) → draft
  signature; R4–R11 = tag|0–7 duplicated R0–R3 → tag|4–11; |1 on PC only → neither (C function
  address carries bit 0 — verify in the dump).
C2 accepted: mrs psp / stmdb r0! / str [cur] / ldr [next] / ldmia r0! / msr psp / bx lr. Corrected:
  bl vTaskSwitchContext + pxCurrentTCB (FreeRTOS, undefined here) → other-TCB compare in asm; no
  NULL check (despite Q1a) → cbz; LR not loaded → ldr lr, =0xFFFFFFFD.
Q1a ✅ skip save (str to address 0 otherwise); Q1b ❌ "0xFFFF_FFFD measured 4.1" (4.1 = 0xFFFF_FFED;
  Phase 5 main on MSP + FPCA 1 → 0xFFFF_FFE9 as 2.4 → bx lr would return to main); Q1c value ✅, not
  in code. Q2 ✅ (State context by hardware, R4–R11 callee-saved; scratch r0–r3, r12). Q3 ❌ yes →
  no (SysTick nested on MSP, AAPCS keeps R4–R11, never touches PSP/g_cur_tcb, only pends PendSV →
  one extra switch; reasoning, check in 5.3); "0xFF / 0xE0" hedge.
Final: .c 332 lines (task_frame_init 238–255, main 257, 5.1 block 300–305, bp line 309 SYST_RVR);
  .S 170 lines (PendSV_Handler 127–144). C syntax-checked on scratch copies; .S not assembled here.
Watch for 5.2 (inference): main's 26-word MSP frame never popped; FPCCR.LSPACT left 1.
Bench Map v211.
### 5.1 edit check — session 24, 2026-11-17 13:47 (Select-String: 4 mismatches)
(1) header lines mixed up: .c line 25 = main-block comment text, .S line 10 = .c header text;
(2) C1 body not applied (no "tcb->sp = p;", main at 244 = placeholder still in place);
(3) .c +1 line between 66 and 90 (TASK_* at 90–91, expected 89–90);
(4) .S +1 line between 115 and 126 (PendSV block 126–145, expected 125–144).
C2 core present (cbz 131, bx lr 144); slot 14 line 35 ✅; PRI14 line 66 ✅. Numbered dumps
  asked (.c 85–92, .S 8–11 + 118–130), then fixes, Select-String again, build + size line.
  Bench Map v212.
### 5.1 edits verified — session 24, 2026-11-17 14:00
Select-String after fixes: .c 25 header, 66 PRI14, 89–90 TASK_*, 109 m33_tcb_t, 111–113 globals,
  215/221/229 task_exit_trap/task_a/task_b, 238 task_frame_init, 254 tcb->sp, 257 main, 300–305
  5.1 block, 309 SYST_RVR; .S 10 header, 35 slot 14, 125–127, 130 cbz, 143 bx lr, 144 .ltorg →
  all match the target table.
Predictions R1–R8 asked before the build: R1 errors/warnings; R2 text/data/bss vs 4.3 (1327/4/36);
  R3 __bss_end__; R4 slot 14 word vs nm; R5 SHPR3 at bp line 309; R6 both TCBs; R7 frame A 16 words;
  R8 frame B vs A + continue 5 s (g_cur_tcb, g_cnt_a/b, COM3, LED). Bench Map v213.
### 5.1 predictions — session 24, 2026-11-17 14:14 (R1–R8 received; addendum allowed until the build)
R1 0 errors / 0 warnings; R2 text 1459 / data 4 / bss 64 (+132 text, +28 bss); R3 __bss_end__
  0x2000_8064; R4 slot 14 0x0000_0371 (PendSV_Handler | 1); R5 SHPR3 0x80E0_0000 at bp 309;
  R6 g_tcb_a.sp 0x2000_8FC0, name "address of TaskA" (flash .rodata), g_tcb_b.sp 0x2000_9FC0, name
  "address of TaskB"; R7 frame A 0xA000_0004…0xA000_000B, 0xA000_0000…0xA000_0003, 0xA000_000C,
  task_exit_trap|1, task_a|1, 0x0100_0000; R8a frame B words 0–12 tag 0xB…, LR same, PC task_b|1,
  RETPSR same; R8b after 5 s: g_cur_tcb 0, g_cnt_a 0, g_cnt_b 0, COM3 "Hello", LED blinks.
Lock flags (no answers): R3 vs R2 / own arithmetic (decimal 28 added to a hex address); R6 name
  pointers symbolic → value or range. Board procedure: build + size; nm; bp line 309; x/1xw 0x38,
  SHPR3, x/4xw &g_tcb_a, x/s names, both 16-word frames, g_cur_tcb; Remove All, continue 5 s,
  suspend: g_cur_tcb, g_cnt_a/b, pc. Bench Map v214.
### 5.1 locked — session 24, 2026-11-17 14:20 (addendum before the build)
R3 → 0x2000_8044 (0x2000_8028 + 0x1C); its reason also cites ".bss 36 B / 0x24 from start
  0x2000_8020" vs own R2 bss 64 and the logged .bss start — recorded, graded with the result.
R6 names → flash 0x0000_0360–0x0000_0390 (.rodata after the code, before __data_load__).
All other rows as sent 14:14. Bench Map v215.
### 5.1 tool path — session 24, 2026-11-17 14:21
nm call failed (PowerShell, not on PATH, no grep): the tutor's command ignored the logged 3.4 rule
  ($tb/$nm/$sz/$od from Debug\). Corrected: $tb found by Get-ChildItem under C:\nxp; & $sz; & $nm -n
  | Select-String (+ __bss_start__ for R3). Nothing measured yet; lock unchanged.
### 5.1 tool path found — session 24, 2026-11-17 14:23
$tb = C:\nxp\MCUXpressoIDE_25.6.136\ide\plugins\com.nxp.mcuxpresso.tools.win32_25.6.0.202501151204\tools\bin
  $nm / $sz / $od = "$tb\arm-none-eabi-{nm,size,objdump}.exe"; run with & from Debug\.
### 5.1 build — session 24, 2026-11-17 14:23 (size + nm; board dump pending)
size text 1547 data 4 bss 64 (4.3: 1327/4/36 → +220 / 0 / +28). nm: task_a 0x280, task_b 0x294,
  task_frame_init 0x2A8, main 0x34C, PendSV_Handler 0x562, task_exit_trap 0x5C4 (after the .S code,
  out of source order — to explain), __data_load__ 0x60C; __bss_start__ 0x2000_8004, g_tcb_a 0x8020,
  g_tcb_b 0x8028, g_cur_tcb 0x8030, g_cnt_a 0x8034, g_cnt_b 0x8038, __bss_end__ 0x2000_8044.
Interim grades: R2 data ✅, bss ✅, text ❌ (1459 vs 1547; direction right, −88 B undercount);
  R3 0x2000_8044 ✅ value, reason ½ (0x8028 + 0x1C right; ".bss start 0x2000_8020" = g_tcb_a,
  real start 0x2000_8004). Still owed: build Console (R1), bp 309 dumps (R4–R7, R8a), 5 s run (R8b).
### 5.1 build Console — session 24, 2026-11-17 14:21
Build 0 errors / 0 warnings (9 s); FLASH 1552 B (1547 + 4 + 1 pad, as 4.3), RAMB 68 B (4 + 64).
R1 ✅ (value + reason). task_exit_trap 0x5C4 after .S code: likely -ffunction-sections +
  --sort-section=alignment (as uart4_puts 0x4D4 in 4.3) — inference; check $od -h on the .o (Algn).
### 5.1 measured + graded — session 24, 2026-11-17 14:43 (R8b variables pending)
bp line 309 (0x424): slot 14 0x0000_0563 (PendSV_Handler 0x562|1); SHPR3 0x00E0_0000 (PRI_14 0xE0,
  PRI_15 written later at line 322); g_tcb_a {0x2000_8FC0, 0x5CC "TaskA"}, g_tcb_b {0x2000_9FC0,
  0x5D4 "TaskB"}; frame A 0xA000_0004…000B, 0xA000_0000…0003, 0xA000_000C, LR 0x5C5, RA 0x281,
  RETPSR 0x0100_0000; frame B same with 0xB, LR 0x5C5, RA 0x295 → C function addresses carry bit 0
  (no |1 in code) — measured. Free run: COM3 "Hello" + "IRQ 39 taken"; LED 5 blinks / 5 s.
Suspend → "Suspend operation has been timeout" (5th free-run stop after a console continue): the
  tutor's procedure broke the logged rule "end every run halted at a breakpoint".
$od -h .o: .text.uart4_puts 2**1, .text.task_exit_trap 2**1, .text.task_a 2**2 → --sort-section=
  alignment puts 2-byte-aligned sections last (explains task_exit_trap 0x5C4, uart4_puts in 4.3).
  Why 2**2 for task_a: literal pool (inference).
Grades: R1 ✅; R2 ½ (data ✅ bss ✅ text ❌ 1459 vs 1547); R3 ✅ value, reason ½; R4 ❌ (0x371 vs
  0x563; |1 rule right); R5 ❌ (0x80E0_0000 vs 0x00E0_0000: PRI_15 at line 322 after the bp); R6 ✅ sp
  (names range ungraded; 0x5CC/0x5D4 after task_exit_trap, before __data_load__ 0x60C); R7 ✅; R8a ✅;
  R8b LED ✅, COM3 ½ (missed "IRQ 39 taken"), variables pending. Tally 5/8 so far.
Weak point: an address / line order not checked when one look settles it (R4, R5).
Re-run for R8b: recovery (OK → Remove All Terminated → leftover process → replug if needed); bp line
  138 (SysTick toggle) + ignore 2 9 → halt at 5 s; read g_cur_tcb, g_cnt_a/b, pc, ICSR; Terminate
  from the halt. Bench Map v216.
### 5.1 done — session 24, 2026-11-17 14:50
R8b re-run (bp line 138 SysTick toggle, ignore 2 9 → 10th hit at 5 s, pc 0x132): g_cur_tcb 0x0,
  g_cnt_a 0, g_cnt_b 0 ✅; ICSR 0x0000_080F = VECTACTIVE 15 (SysTick), RETTOBASE 1, VECTPENDING 0,
  PENDSVSET 0 → PendSV never pended. R8b ½ (variables + LED ✅, COM3 missed "IRQ 39 taken").
Final 5.1 tally 5½ / 8 (R1 ✅, R2 ½, R3 ½, R4 ❌, R5 ❌, R6 ✅, R7 ✅, R8a ✅, R8b ½).
New method: stop a free run with break <periodic line> + ignore <n> <count> (halted at a bp, no
  Suspend) — worked 1/1. 5.1 DONE. Next: 5.2 first task start (pend PendSV from main). Bench Map v217.
### 5.1 commits — session 24, 2026-11-17 14:58
6421b4d "5.1: TCBs + initial frames in C, PendSV_Handler in .S slot 14, PendSV level 7" (2 files,
  +89 −34); d2e0e46 "log: session 24 5.1 done" (+103); pushed d884cd9..d2e0e46. "^### 5.1" count 11
  vs 12 issued → heading list asked.
### Session 24 end (2026-11-17 15:51)
Session ended at the user's request (length). State: image 5.1 in flash (6421b4d); last run ended
  halted at bp line 138 (SysTick toggle) — Terminate to confirm at intake. GitHub HEAD 294b684 before
  this block. Bench Map v218. Next: session-25 intake, then 5.2 (first task start: pend PendSV from
  main). Continuation prompt: continuation_prompt_session25.txt.
### Session 24 summary (2026-11-16 12:02 → 2026-11-17 15:51)
Intake: log ended with session 23 once (265 ### headings, clean); sources = image 4.3; git e254435
  (4.3 code + session-23 logs done); Breakpoints view empty; Phase 5 step list approved ("go").
5.0 (paper, lighter format): D0–D6 + Q1–Q3 + F1–F17 checked; corrections carried (FreeRTOS names
  and generic answers replaced; Q1 frame-mismatch consequence corrected; IRQ 39 = level 0). Final
  design: stacks A 0x2000_8C00–0x2000_8FFF / B 0x2000_9C00–0x2000_9FFF; m33_tcb_t {sp +0, name +4};
  16-word frame, fill 0xA000_00nn / 0xB000_00nn, LR task_exit_trap, RA entry, RETPSR 0x0100_0000;
  EXC_RETURN 0xFFFF_FFFD; PSPs 0x2000_8FC0 / 0x2000_9FC0; no FP in tasks until 5.4.
Theory detours: ARM vs NXP by address; volatile placement (pointer vs pointee); own startup code
  (yes, Phase 1; no SystemInit). Field Guide: "Register map: ARM vs NXP, by job" (rev 40 → 42).
Log repair: partial paste (2 of 7 blocks), then a paste from a rendered markdown preview (### stripped,
  counts 0) → tutor rebuilt learning_log.md (session-23 prefix byte-identical) → d884cd9.
5.1: tutor draft + user C1/C2 (corrected: FreeRTOS names/signature, R4–R11 fill tag|0–7, bl
  vTaskSwitchContext, missing NULL check, LR not loaded); Q1b/Q3 corrected. Edits: 2 Select-String
  rounds (header lines swapped, C1 body missing, 2 extra blank lines). Predictions R1–R8 + addendum
  (R3, R6) before the build. Build 0/0, text 1547 data 4 bss 64 (FLASH 1552, RAMB 68). Board: slot 14
  0x563, SHPR3 0x00E0_0000 at bp 309, frames A/B exactly as designed, C function addresses carry bit 0,
  names 0x5CC/0x5D4 in flash; 5 s halt: g_cur_tcb 0, counts 0, ICSR 0x080F (PendSV never pended).
  task_exit_trap 0x5C4 explained: --sort-section=alignment, .text.task_exit_trap 2**1. Score 5½/8.
Suspend timeout (5th after a console continue) → new method: break <periodic line> + ignore (1/1).
Commits: fe969db, d884cd9, 6421b4d (5.1 code), d2e0e46, 294b684.
Tutor corrections: nm/grep command ignored the logged $tb rule (PowerShell); free-run + Suspend
  procedure ignored the logged "end every run halted at a bp" rule; "10 or more" heading threshold
  too loose (1 block missing, then restored); R5 hint/grade said PRI_15 is written at "line 322"
  — it is line 315 (322 = the isb after the IRQ 39 pend). Bench Map v218.
### Session 25 intake (2026-11-17 16:10; block file checked 16:14)
learning_log.md 4,180 lines (LF, NO newline at EOF — last line "vs 12 issued → heading list
  asked."), 289 "###" headings, all at column 1, no duplicates; "^### 5.1" 13, "^### 5.0" 7,
  "^### Session 24 intake" 1. Session 24 end + Session 24 summary NOT in the log (0 each; log ends
  with "### 5.1 commits" 14:58 = the 294b684 state). session24_end_blocks.md attached at 16:14: 2
  blocks, both missing from the log, nothing else missing → appended as issued (a tutor
  reconstruction sent at 16:10 is withdrawn). Sources match the prompt line map (image 5.1): .c 332
  lines CRLF tabs md5 7ef9a52d4f557bafdac750264ff04b3c; .S 170 lines CRLF md5
  91834c1056b2a0a9431820255b92ab73; .ld 45 newlines CRLF, no EOF newline, md5
  83f60f7ff0b472dccfacf54545d00f1c (md5s recorded for the first time). Bench Map v218 → v219
  (Phase 5 roadmap block, 5.1 score row and trail were still at the session-23 state — added).
  Asked: git log --oneline -3, git status --short, Breakpoints view empty?, line-138 session
  Terminated?
### 5.2 issued — session 25, 2026-11-17 16:50 (lighter format)
Intake answers: git HEAD = origin/main = 294b684, status clean (session-24 end blocks + session-25
  intake not yet appended → owed with this block, commit "log: session 24 end + summary, session 25
  intake + 5.2 issued"). Line-138 debug session Terminated (confirmed); Breakpoints view EMPTY.
5.2 = first task start: main pends PendSV once. Tutor draft: .c header line 26 (5.2); SCB_ICSR
  0xE000ED04u + SCB_ICSR_PENDSVSET (1u << 28) after SCB_SHPR3_PRI14 (new 68–69); pend block =
  comment + REG32 write + dsb + isb (4 lines), position = user's C1. Everything after line 66 +3.
User composes: C1 where in main the pend block goes and what happens to main's code after it;
  Q1 LR at PendSV_Handler entry (logged value + 8-bit back-decode); Q2 frame main leaves on MSP
  (words, msp_s at entry) and whether anything pops it; Q3 control_s / xPSR / psp_s at task_a's
  first instruction; Q4 FPCCR.LSPACT and FPCAR after the start; Q5 where SysTick and IRQ 39 return
  once task_a runs (stack, EXC_RETURN).
Sources opened (pdftotext): FPCCR D1.2.100 p.1633 (ASPEN 31: FP instruction sets CONTROL.FPCA,
  resets 1), p.1634 (LSPEN 30, resets 1), LSPACT bit 0 p.1638 (resets 0); FPCAR D1.2.99 p.1632
  (0xE000EF38, ADDRESS 31:3 = unpopulated FP space in an exception frame, Warm reset UNKNOWN,
  banked); RQRWD p.119 (return without tail-chain: CONTROL.FPCA ← NOT EXC_RETURN.FType); SHCSR
  PENDSVACT bit 10 p.1840 (banked); ICSR PENDSVSET bit 28 p.1676 (W1S, writes of zero ignored,
  read = pending, resets 0). Bench Map v220.
### 5.2 composition check — session 25, 2026-11-17 17:12 (one round; corrections carried)
C1 position "after task_frame_init B" accepted; line 274 ❌ (= 308 after +3; block 309–312);
  rule for PendSV taken missing (level 7 vs Thread priority 256, RVJPG p.93). Contradiction:
  SYST_CSR (320) after the block → SysTick never enabled, but Q5 assumes SysTick → C1 decision
  re-asked (keep 308, or later line N); lost evidence with 308: COM3, LED toggle, line-141 halt.
Q1 ❌ 0xFFFF_FFFD (= value loaded at .S 142, not the entry LR; main on MSP + FPCA 1 → logged
  5.1 Q1b correction 0xFFFF_FFE9 as 2.4; decode read [3:0] as FType). Q2 8 words ❌ (FPCA 1 →
  26-word shape, 2.4); msp_s "0x2000_C000 or equivalent" ❌ (__stack_top 0x2001_0000; base = main
  Thread sp from the objdump); never popped ✅ (line 142 overwrites LR). Q3 control_s 0x2 ✅ value
  / reason ½ (RWCGV p.121, RQRWD p.119, RETPSR SFPA 0); xPSR 0x0100_0000 ✅ value / reason ½;
  psp_s 0x2000_8FC0 ❌ (saved PSP before ldmia + msr + unstacking). Q4 ❌ mechanism (lazy armed at
  entry with FPCA 1: logged 2.4 FPCCR 0xC000_001D, RSGKY/RZWQX p.108–109 → LSPACT 1, FPCAR = FP
  slot in main's MSP frame, not UNKNOWN). Q5 PSP / 0xFFFF_FFFD right only if SysTick runs;
  reason lacks FType (FPCA 0 in task_a). Owed: C1 decision, Q1 redo, Q5 aligned.
### 5.2 composition accepted — session 25, 2026-11-17 17:24 (round 2; corrections carried)
C1 ACCEPTED: pend block after line 308 (309–312); lines 313–338 never run (no Hello, no
  SysTick, no IRQ 39, no main for(;;)); rule level 7 vs Thread priority 256 accepted, ID not cited
  (RVJPG p.93). Q1 0xFFFF_FFE9 ✅ (typo second string "0xFFFFFFFEE9" ignored); source ½ (quote =
  5.1 Q1b correction; measurement = log 2.4); decode ❌ bit map shifted — correct (D1.2.96
  p.1628–1629): ES 0 = 1 Secure, bit 1 RES0 0, SPSEL 2 = 0, Mode 3 = 1, FType 4 = 0, DCRS 5 = 1,
  S 6 = 1, bit 7 RES1 (user: bit 0 = S "Non-secure", bit 1 = DCRS, 7:5 reserved). Q5 aligned ✅
  (SysTick/IRQ 39 never enabled; "if enabled" PSP / 0xFFFF_FFFD to check in 5.3).
Edit target: .c 339 lines (header 26, */ 27, SCB_ICSR 68, PENDSVSET 69, toggle 141, main 260,
  frames 307–308, pend block 309–312, SYST_RVR 316, SYST_CSR 324, for(;;) 337); .S unchanged
  (md5 91834c10…). Scratch copy syntax-checked. Select-String + line count + .S hash asked.
### 5.2 edit check — session 25, 2026-11-17 17:29 (Select-String: 2 extra lines)
.c 341 lines vs 339: +1 between 67 (PRI14) and 69 (SCB_ICSR, target 68); +1 between 309 (frame
  B) and 311 (pend comment, target 309); all later lines +2 (main 261, SYST_RVR 318, for(;;) 339).
  Item contents match the draft; .S MD5 91834C10… unchanged. Bracketed dump: lines 68 and 310
  empty (71/315 = original blank lines, kept) → 68 and 310 deleted.
### 5.2 edits verified — session 25, 2026-11-17 17:54
Select-String after deleting the two blank lines (68, 310): .c 339 lines; 26 header, 27 */,
  67 PRI14, 68 SCB_ICSR, 69 PENDSVSET, 141 toggle, 213 SVC isb, 260 main, 300/301 dsb/isb, 307/308
  frames, 309–312 pend block, 316 SYST_RVR, 324 SYST_CSR, 328/329 dsb/isb, 337 for(;;) → all
  match. .S MD5 91834C10… unchanged. Predictions R1–R8 asked before the build: R1 build + size;
  R2 nm main/task_a/PendSV_Handler/__data_load__; R3 lr, R4 msp_s/psp_s/g_cur_tcb, R5
  FPCCR/FPCAR at PendSV entry; R6 pc/psp_s/control_s/xPSR/g_cur_tcb, R7 FPCCR/FPCAR at task_a
  first instruction; R8 g_cnt_a/g_cnt_b/COM3/LED at the 100th hit of the line-228 bp.
### 5.2 predictions — session 25, 2026-11-17 18:42 (R1–R8 received; locked with flags)
R1 0/0, text ~1559 / data 4 / bss 64; R2 main 0x34C, task_a 0x280, PendSV_Handler 0x562,
  __data_load__ "unchanged"; R3 lr 0xFFFF_FFE9; R4 msp_s 0x2000_FF88, psp_s no prediction,
  g_cur_tcb 0; R5 FPCCR 0xC000_0005, FPCAR 0x2000_FF88; R6 pc 0x280, psp_s 0x2000_8FC0,
  control_s 0x2, xPSR 0x0100_0000, g_cur_tcb "address of g_tcb_a"; R7 FPCCR 0xC000_0004, FPCAR
  0x2000_FF88; R8 g_cnt_a 99, g_cnt_b 0, COM3 none, LED OFF.
Lock flags (no answers): R1b "~" + "+12 B" vs logged size rules (dsb/isb 4 B, modified-immediate
  store 8 B + literal); R2 no reasons, R2c vs own R1 (PendSV after main), R2d no value; R3 reason
  "FType 1" vs own value/decode, source = 5.1 Q1b correction; R4a "FType 1", base sp not derived
  (0xFF88 = 2.4 handler sp, older image); R4b no prediction on a loggable row; R5a 0x5 bit 2 not
  in reason, bits 3–4 vs logged 2.4 0xC000_001D; R5b value = frame base vs reason "FP space" (B3.19
  p.107); R6 label "first instruction (g_cnt_a++)"; R6b value before ldmia/msr/unstacking vs own
  reason (Q3 correction carried); R6c FPCA/SFPA not covered; R6e symbolic; R7a log 2.4 has no
  after-return FPCCR, no rule; R8d "low → OFF" vs logged ACTIVE-LOW LED. Addendum allowed until
  Build. Procedure: build + size/nm/objdump paste first (bp addresses confirmed), then board.
### 5.2 build — session 25, 2026-11-17 18:45 (locked as sent; build rows graded)
Build 0/0 (4 s); FLASH 1572 B (1567 + 4 + 1 pad), RAMB 68 B; size text 1567 data 4 bss 64 (5.1
  1547/4/64 → +20 / 0 / 0). nm: task_a 0x280, main 0x34C, PendSV_Handler 0x576, __data_load__
  0x620, g_tcb_a 0x2000_8020, g_cur_tcb 0x8030, g_cnt_a 0x8034, g_cnt_b 0x8038. main prologue
  push {r7,lr} / sub sp,#8 / add r7,sp,#0 (unchanged); pend block 0x424 ldr r3 ← 0x4F4 (0xE000_ED04)
  / 0x426 mov.w r2,#0x10000000 / 0x42A str / 0x42C dsb / 0x430 isb; first never-run 0x434
  (SYST_RVR); task_frame_init literals 0x4E4 0x281 / 0x4EC 0x295; names 0x5E0 / 0x5E8. +20 = 16 B
  code + 1 literal; everything after main +0x14. task_a 0x280 push {r7}, 0x282 add r7, loop
  0x284–0x28E (b.n 0x284), literal 0x290 = g_cnt_a.
Grades: R1 ½ (0/0 ✅; text 1559 ❌ +12 vs +20; data/bss ✅); R2 ¼ (main ½, task_a ½ — values
  right, no reasons; PendSV_Handler 0x562 ❌; __data_load__ no value ❌). Board bps: *0x576,
  *0x280, line 228 (expected 0x284) + ignore 99. Bench Map v221.
### 5.2 measured + graded — session 25, 2026-11-17 18:56 (5.2 DONE)
Result (raw): stop-at-main line 262; slot 14 [0x38] 0x0000_0577. bp 0x576 (PendSV entry, startup
  .S 128): pc 0x576, lr 0xFFFF_FFE9, msp_s 0x2000_FF88, psp_s 0x0, control_s 0x0, xPSR 0x0900_000E
  (IPSR 14, Q, T), g_cur_tcb 0, FPCCR 0xC000_047D, FPCAR 0x2000_FFA8, SHCSR 0x0007_0400, ICSR
  0x0000_080E; frame 0x2000_FF88: R0 0x2000_8028, R1 0xB000_0000, R2 0x1000_0000, R3 0xE000_ED04,
  R12 4, LR 0x425, RA 0x430, RETPSR 0x0910_0000; FP slot 0x2000_FFA8–FFC8 0, 0xFFD0–FFEC stale
  (0xB000_0000 0x295 0x2000_A000 0x2000_8028 0x2000_9FC0 0xC 0 0x2000_FFF0). bp 0x280 (task_a
  entry): pc 0x280, control_s 0x2, psp_s 0x2000_9000, msp_s 0x2000_FF88, xPSR 0x0100_0000,
  g_cur_tcb 0x2000_8020, FPCCR 0xC000_047D, FPCAR 0x2000_FFA8, SHCSR 0x0007_0000, ICSR 0. bp 4 line
  228 = 0x284, ignore 99 → 100th hit: pc 0x284, g_cnt_a 0x63 (99), g_cnt_b 0, g_cur_tcb 0x2000_8020,
  psp_s 0x2000_8FFC, control_s 0x2. LED steady ON, no blink (run and after RESET); COM3 empty after
  RESET. Terminated while halted.
Findings: (1) entry from main = Thread/MSP/FPCA 1 → EXC_RETURN 0xFFFF_FFE9, 26 words 0xFFF0 →
  0xFF88; main's frame never popped (msp_s 0xFF88 still at task_a). (2) RA 0x430 = the isb →
  PendSV taken after the dsb, before the isb (2nd sample after 2.5d-2 IRQ 39 RA 0x226); R2/R3 =
  the pend-write registers, LR slot 0x425 = stale bl return of the 2nd task_frame_init call.
  (3) FPCCR at entry 0xC000_047D = ASPEN 31, LSPEN 30, UFRDY 10, BFRDY 6, MMRDY 5, HFRDY 4,
  THREAD 3, S 2, LSPACT 0 (2.4 had 0x1D: no UF/BF/MM RDY — fault handlers not enabled then;
  inference); FPCAR = frame + 0x20 (State context 8 words, B3.19 p.107); slot reserved, not
  written. (4) after the start LSPACT is STILL 1 and FPCAR still points into main's dead MSP frame
  (exception return with FType 1 left the lazy state alone — measured; 5.4 risk: the first FP
  instruction in a task would preserve into 0x2000_FFA8, inference). (5) control_s 0x0 in PendSV
  (entry clears FPCA/SFPA/SPSEL), 0x2 in task_a (SPSEL ← EXC_RETURN, FPCA ← NOT FType 1, SFPA ←
  RETPSR 0, nPRIV 0); xPSR = RETPSR 0x0100_0000 → Q 0 in task_a. (6) psp_s 0x2000_9000 at entry
  (ldmia +0x20 → 0x8FE0, unstack +0x20), 0x8FFC after push {r7}. (7) ICSR PENDSVSET cleared at
  entry (0x80E: VECTACTIVE 14, RETTOBASE 1); SHCSR PENDSVACT bit 10 set in PendSV, cleared after.
Grades: R1 ½; R2 ¼; R3 ½ (value ✅, reason "FType 1" + source); R4 ⅓ (a ½ value ✅ / reason FType
  1 + base not derived; b ❌ no prediction on a loggable row — 4.0 PSP_S 0, no PSP writer in
  Phase 5 main → 0 measured; c ½ value ✅ / .S lines 100–107 = .data copy, bss loop 104–111);
  R5 0 (a 0xC000_0005 vs 0xC000_047D; b frame base vs base + 0x20); R6 ⅝ (a ✅, b ❌ 0x2000_8FC0 vs
  0x2000_9000, c ½, d ✅, e ungraded symbolic); R7 0 (a LSPACT stays 1; b 0x2000_FF88 vs FFA8);
  R8 ¾ (a 99 ✅, b ✅, c ✅, d ❌ OFF vs steady ON — ACTIVE-LOW). Total ≈ 3/8 (2.96).
Weak points: flagged contradictions not fixed by an addendum (8 of 8 flagged rows, as 4.3);
  FType bit read backwards in reasons although the decode table was accepted; FPCAR = slot, not
  frame base; lazy state after a FType-1 return assumed cleared without a rule. Strengths: R3/R4a
  values, R6a/c/d, R8 counting rule (bp before the line → 99). 5.2 DONE. Next: 5.3. Bench Map v222.
### 5.3 issued — session 25, 2026-11-17 19:16 (lighter format; 5.3a/5.3b split proposed)
Commits c00f67a (5.2 code, +7) and c82240a (5.2 log, +101) pushed 386e8c0..c82240a; "^### 5.2" 8,
  total 300. Theory detour (19:15): "pend" = set an exception pending (ICTFJ p.93 states inactive /
  pending / active / active-and-pending; pended by hardware or a set-pending bit; 5.2 measured
  pending → active at entry (ICSR 0x080E, PENDSVACT 1) → inactive after return (SHCSR 0x0007_0000)).
5.3a: SysTick pends PendSV every SLICE_TICKS ticks; A toggles LED, B prints; measure first A→B
  switch (tail-chained entry, saved PSP A, CYCCNT PendSV entry → task_b) and B→A. 5.3b: GDB check
  of the 5.1 Q3 claim (ICSR.PENDSTSET while halted in PendSV). Tutor draft: header line 27,
  SLICE_TICKS macro line 71, g_tick global line 121. User composes C1 SysTick_Handler, C2
  task_a/task_b, C3 start path; Q1 SysTick frame from task_a (stack, words, EXC_RETURN, RPBVF), Q2
  tail-chain into PendSV (RFKXX), Q3 SysTick pend while main runs, Q4 SysTick preempting PendSV.
Sources opened (pdftotext): RFKXX p.127 (tail-chain: no unstack, take pending exception, no
  background instruction); ICSR PENDSTSET bit 26 p.1677 (W1S SysTick pend). Bench Map v223.
### 5.3 theory detours — session 25, 2026-11-18 10:05–10:08
Why SysTick pends PendSV instead of switching itself: (1) jobs split — SysTick only counts the
  slice, PendSV is the one switch path (any future switch request = write PENDSVSET); (2) PendSV
  level 7 can preempt only Thread → runs only after every other handler has finished, so the
  context it interrupts is a task (state on PSP), never a half-finished handler; an exception can't
  be called, only pended. Objective of Phase 5: build the layer under FreeRTOS (xTaskCreate /
  portYIELD) from the manual, measured — TCB + hand-built frame (5.0–5.1), first start by
  exception return (5.2), time slicing + switch cost (5.3), FPU lazy state (5.4), Field Guide +
  GitHub as portfolio; Phases 1–4 (boot, exceptions, faults, privilege/PSP/MPU/SVC) are its parts.
### 5.3 composition check — session 25, 2026-11-18 10:16 (one round; corrections carried)
C1 ACCEPTED: g_tick++ / compare / reset / REG32(SCB_ICSR) = SCB_ICSR_PENDSVSET; SLICE_TICKS 100
  (100 ms); old 500-tick toggle removed; no barriers (reason ½: RDQHW p.153 exception return =
  context synchronization event; RQXWD needs a completed write → tail-chain vs later take = 5.3a
  prediction). Tutor fix: g_tick comment → "ticks into the current slice, reset every SLICE_TICKS".
C2: text 500,000 vs code 500u → 500 graded; 500 × ~15 cycles (1d.4) ≈ 0.16 ms per toggle / per
  print — not visible; divisors re-asked (one per task). Duplicate task_b paste ignored.
C3 ❌: pend kept after 308 + "following lines now run" contradicts 5.2 (PendSV returns into task_a
  via .S 142, main's MSP frame never popped → SYST_CSR 324 never runs, no switching). Re-asked.
Q1: PSP ✅; 26 words / FPCA 1 ❌ (5.2 control_s 0x2 in task_a → FType 1, 8 words); 0xFFFF_FFE9 ❌
  (SPSEL 0 vs own PSP; DCRS 0 vs bit 5 = 1); alignment ❌ (5.2 psp_s 0x2000_8FFC = 4 mod 8 → RPBVF
  applies). Q2: tail-chain ✅ (RFKXX p.127), frame ✅, LR 0xE9 ❌ (follows Q1; RWYWW step 4 p.104;
  no explicit tail-chain-LR rule found → measure). Q3 ½ (fallback right; redo for new C3). Q4:
  PSP ❌ (preempting a handler → MSP, Mode 0; 5.2 control_s 0 in PendSV → FType); risk analysis ✅;
  added for 5.3b: PENDSVSET while PendSV active → active-and-pending (ICTFJ p.93).
Owed: C2 divisors, C3 decision, Q1 redo, Q3 redo, Q4 stack + EXC_RETURN. Sources opened: RDQHW +
  RQXWD (B3.35, p.153), RWYWW step 4 (p.104).
### 5.3 composition round 2 — session 25, 2026-11-18 10:26
C2 ACCEPTED: divisors 500000u (A and B); reason ✅ (4.8 M cycles / ~15 per iteration ≈ 320 k per
  slice); note: ~150 ms = A's run time, wall time longer and uneven (A every other slice); % adds
  UDIV/MLS → loop cost from the 5.3 objdump. C3: "after SYST_CSR" vs "before for(;;)" = two places
  (324 vs 335) → one line asked. Q1: 8 words / FType 1 ✅; 0xFFFF_FFE1 ❌ (own bit list = 0xFD); bit
  map ❌ 3rd time (bit 0 S / bit 1 DCRS / 7:5 reserved → ES 0, RES0 1, SPSEL 2, Mode 3, FType 4,
  DCRS 5, S 6, RES1 7, D1.2.96 p.1628–1629); RPBVF ✅ (0x2000_8FFC mod 8 = 4, SPREALIGN RETPSR 9).
  Q3 ½ (SYST_CSR → pend window vs first SysTick pend at tick 100 not addressed). Q4 MSP ✅,
  0xFFFF_FFF1 ✅ value, decode ❌ (same map).
### 5.3 composition accepted — session 25, 2026-11-18 11:02 (round 3; corrections carried)
C3 ACCEPTED: pend block moved after the if/else (old 335) → Hello, SysTick, IRQ 39 enable + pend +
  print run before the start; main's for(;;) never runs. Q1 0xFFFF_FFFD ✅, field names ✅
  (D1.2.96 map), meanings ½ (ES 1 = Secure not "Thumb"; DCRS bit 5 = 1 not 0; S 1 = Secure frame).
  Q3 ½ (conclusion ✅; window SYST_CSR → pend ≈ 1.2 ms (IRQ 39 handler + 14-char puts at 115200),
  not µs; 100 ms = 4.8 M cycles; first tick 1 ms, first pend tick 100).
Edit list (bottom-up): pend block 309–312 → after 335 (comment "5.3: start the first task last");
  task_b / task_a bodies with % 500000u; SysTick_Handler = C1; g_tick global after g_cnt_b;
  SLICE_TICKS 100u after PENDSVSET; header line 27. Scratch copy: 348 lines, syntax-checked.
  Target Select-String lines 27 28 71 121 140–144 227 232 233 238 243 244 269 316 317 321 329 339
  342 346; .S MD5 91834C10… unchanged.
### 5.3 edit check — session 25, 2026-11-18 11:16 (Select-String: pend block not moved)
.c 348 lines ✅; header 27/28, SLICE_TICKS 71, g_tick 121, SysTick 140–144, task_a 227/232/233,
  task_b 238/243/244, main 269, frames 316/317 ✅; pend write at 319 (target 342) → SYST_RVR 325,
  SYST_CSR 333, "not taken" 343 (+4); no 342 match → step 1 (move) not done (count unchanged by a
  move). .S MD5 91834C10… ✅. Asked: cut 318–321, paste after the if/else } (340), new comment,
  re-run + bracketed dump 316–323 / 338–347.
### 5.3 edits verified — session 25, 2026-11-18 11:42
Pend block moved: cut 318–321, pasted after the if/else } (340) → 341 comment (5.3 text), 342
  write, 343 dsb, 344 isb, 345 blank, 346 for(;;). Select-String: 348 lines; 27 28 71 121 140–144
  227 232 233 238 243 244 269 316 317 321 329 339 342 346 → all match; .S MD5 91834C10… unchanged.
Predictions R1–R8 asked before the build: R1 build + size; R2 nm PendSV_Handler / g_tick / task_b
  / __data_load__; H1 = PendSV entry if g_cur_tcb == &g_tcb_a (first A→B): R3 lr / psp_s / msp_s /
  xPSR / g_tick, R4 SHCSR / ICSR / RETPSR (SPREALIGN); H2 = task_b first instruction: R5 psp_s /
  g_tcb_a.sp / g_cur_tcb / CYCCNT Δ H1→H2; H3 = PendSV entry if cur == &g_tcb_b: R6 lr / psp_s /
  g_tick; H4 = first line-233 hit: R7 g_cnt_a / g_cur_tcb; R8 COM3 first two lines, LED blinking,
  "Task B active" repeating (RESET check, 10 s).
### 5.3 predictions — session 25, 2026-11-18 11:47 (R1–R8 received; locked with flags)
R1 0/0, text 1612 / data 4 / bss 68; R2 PendSV_Handler 0x576, g_tick 0x2000_803C, task_b 0x2C0,
  __data_load__ 0x620; R3 (H1) lr 0xFFFF_FFE1, psp_s 0x2000_8FFC, msp_s 0x2000_FF88, xPSR
  0x0100_0000, g_tick 100; R4 SHCSR 0x0007_0400, ICSR 0x080F, RETPSR 0x0100_0200; R5 (H2) psp_s
  0x2000_9FC0, g_tcb_a.sp 0x2000_8FDC, g_cur_tcb "address of g_tcb_b", Δ 24 cycles; R6 (H3) lr
  0xFFFF_FFE1, psp_s symbolic, g_tick 100; R7 (H4) g_cnt_a 500000, g_cur_tcb symbolic; R8 Hello then
  Task B active, LED blinking yes, repeats yes.
Lock flags (no answers): R1b no count; R2a/d "unchanged" vs own R1 (C code before PendSV and the
  load image); R2c no reason; R3a/R6a value 0xE1 vs own decode (= 0xDD) vs accepted Q1 0xFD; R3b
  (pre-stacking sp) vs R4c (realign + frame; RFKXX no unstack); R3d Handler IPSR (5.2 0x0900_000E);
  R3e/R6c 100 vs C1 line 143 reset before 144; R4a reason "SysTick active" vs value (D1.2.233);
  R4b 0x080F = VECTACTIVE 15 vs reason PendSV (5.2 0x080E); R5a pre-ldmia value (5.2 0x8FC0 vs
  0x9000); R5b stmdb base vs R3b/R4c; R5c/R6b/R7b symbolic; R5d instructions ≠ cycles, no
  exception return / restart; R8a vs accepted C3 (IRQ 39 print before 341). Addendum allowed until
  Build. Build + size/nm/objdump paste asked before the board.
### 5.3 build — session 25, 2026-11-18 12:07 (locked as sent; build rows graded)
Build 0/0 (6 s); FLASH 1676 B (1671 + 4 + 1 pad), RAMB 68 B; size text 1671 data 4 bss 64 (5.2
  1567/4/64 → +104 / 0 / 0). nm: SysTick_Handler 0x114, task_a 0x280, task_b 0x2C0, main 0x3A4,
  PendSV_Handler 0x5CE, __data_load__ 0x688, g_tcb_a 0x2000_8020, g_tcb_b 0x8028, g_cur_tcb 0x8030,
  g_cnt_a 0x8034, g_cnt_b 0x8038, g_tick 0x803C. task_a/task_b 64 B each (5.2 20 B): % 500000 →
  umull by 0x431B_DE83 + lsrs #17 + mul (0x7A120) + subs; toggle 0x2A6, B bl uart4_puts 0x2E8.
  +88 task code (main, PendSV +0x58; main same size) + 16 B "Task B active\r\n" (__data_load__
  +0x68). bss unchanged: g_tick +4, SysTick static tick −4. SysTick: cmp #99 / bls; g_tick = 0
  (0x12E) before the PENDSVSET store (0x136).
Grades: R1 ½ (0/0 ✅; text 1612 ❌; data ✅; bss 68 ❌ — removed static tick missed); R2 ⅜
  (PendSV 0x576 ❌, g_tick ✅, task_b ½ value without reason, __data_load__ 0x620 ❌). Board: bp1
  *0x5CE if cur == 0x2000_8020 (H1), bp2 *0x2C0 (H2), then condition 1 cur == 0x2000_8028 (H3),
  then line 233 = 0x2A6 (H4).
### 5.3a measured + graded — session 25, 2026-11-18 12:30 (5.3a DONE)
Tutor error (12:15): bp numbers start at 2 (temporary bp 1 at main) → "delete 2" deleted the PendSV
  bp, "condition 1" → "No breakpoint number 1"; recovered at H2 with delete 3 + new bp 4 *0x5CE if
  cur == 0x2000_8028; H3 then delete 4, bp 5 line 233 = 0x2A6. No data lost. Rule: use the numbers
  info breakpoints prints (5.2 list had it right).
Result (raw): H1 bp 0x5CE (cur A): pc 0x5CE, lr 0xFFFF_FFFD, msp_s 0x2000_FF88, psp_s 0x2000_8FD8,
  control_s 0, xPSR 0x6100_000E, g_tick 0, SHCSR 0x0007_0400, ICSR 0x0000_080E, CYCCNT 0x0049_A20B,
  g_cnt_a 0x19217; frame 0x8FD8: 0xA000_0000 0x7A120 0x19217 0x2000_8034 0xA000_000C 0x631 0x286
  0x2100_0200, then 0x281 (pad) 0xA000_0007. H2 bp 0x2C0: pc 0x2C0, psp_s 0x2000_A000, control_s
  0x2, g_tcb_a 0x2000_8FB8 / name 0x648, g_cur_tcb 0x2000_8028, CYCCNT 0x0049_A251. H3 bp 0x5CE (cur
  B): pc 0x5CE, lr 0xFFFF_FFFD, msp_s 0x2000_FF88, psp_s 0x2000_9FD8, g_tick 0, g_cnt_b 0x19705,
  CYCCNT 0x0092_E00B; frame 0x9FD8: 0xB000_0000 0x7A120 0x19705 0x2000_8038 0xB000_000C 0x631 0x2C6
  0x2100_0000, then 0xB000_0007 0x631. H4 bp 0x2A6: pc 0x2A6, g_cnt_a 0x7A120, g_cur_tcb
  0x2000_8020, psp_s 0x2000_8FFC, g_tcb_b 0x2000_9FB8 / name 0x650. After RESET: COM3 "Hello",
  "IRQ 39 taken", then "Task B active" repeating (21 lines pasted; watch time not recorded); LED 5
  blinks in 10 s. Terminate-while-halted at H4 not stated.
Findings: (1) tail-chain (RFKXX p.127): at H1 SysTick no longer active (SHCSR PENDSVACT only,
  ICSR VECTACTIVE 14, RETTOBASE 1), PendSV finds SysTick's frame; LR 0xFFFF_FFFD = background
  EXC_RETURN unchanged by the chain; no-barrier C1 worked (pend seen at SysTick's bx lr).
  (2) RPBVF realign: A loop sp 0x8FFC (4 mod 8) → 0x8FF8 → frame 0x8FD8, SPREALIGN 1 (RETPSR bit
  9), pad = stale 5.1 RA 0x281; B push {r7,lr} → 0x9FF8 aligned → frame 0x9FD8, SPREALIGN 0.
  (3) saved PSP = frame − 0x20 (stmdb R4–R11): A 0x8FB8, B 0x9FB8 (5.0 F5); A resumes at 0x8FFC
  (pad popped). (4) switch cost: CYCCNT Δ H1→H2 = 0x46 = 70 cycles (save + restore + 8-word
  unstack + bp restart ≈ 6) → ≈ 64. (5) slice: Δ H2→H3 = 0x493DBA = 4,800,954 = 100 × 48,000 +
  954 (halt/jitter). (6) loop cost ≈ 4.8 M / 104,197 ≈ 46 cycles per iteration incl. SysTick
  entries → 500,000 iterations ≈ 4.86 A-slices ≈ 0.97 s wall per toggle → 5 blinks / 10 s ✅.
  (7) xPSR Z/C at PendSV entry UNKNOWN by rule (RMRDS p.114: Secure target, v8.0 → APSR UNKNOWN);
  task flags (C = 1) are in the stacked RETPSR. (8) 5.1 fill tags still in R0/R12/r7 (task never
  wrote them); LR slot = task_exit_trap 0x631.
Grades: R1 ½; R2 ⅜; R3 ⅕ (c ✅; a 0xE1 vs 0xFD, b 0x8FFC vs 0x8FD8, d 0x0100_0000 vs 0x6100_000E,
  e 100 vs 0 ❌); R4 ⅓ (a value ✅ reason wrong ½, b 0x080F ❌, c ½ — T + SPREALIGN right, C flag
  missed); R5 0 (a 0x9FC0 vs 0xA000, b 0x8FDC vs 0x8FB8, d 24 vs 70; c ungraded); R6 0 (a 0xE1, c
  100; b ungraded); R7 1 (a 500,000 ✅; b ungraded); R8 ⅔ (a ❌ second line "IRQ 39 taken", flagged;
  b ✅; c ✅). Total ≈ 3/8 (3.08).
Weak points: 9 of 12 wrong graded sub-items had a lock flag naming the error and no addendum came
  (3rd step in a row: 4.3, 5.2, 5.3a); 0xE1 decode reused against the accepted Q1; pre-stacking /
  pre-ldmia values again (5.2 R6b repeated as R3b/R5a); symbolic values (4 rows). Strengths: R7
  counting, R3c msp reasoning, R4c realign mechanism, R8 b/c. 5.3a DONE. Next: 5.3b. Bench Map v224.
### 5.3a commits + 5.3b issued — session 25, 2026-11-18 12:40
Terminate before RESET confirmed (5.3a ended halted at H4 bp 0x2A6 → Terminate → RESET check).
  Commits 2a202a9 (5.3a code, +17/−8 = header 1 + macro 1 + global 1 + task bodies 3+3 + SysTick
  4 changed + moved block 4/4) and ff03ce0 (log, +141) pushed c82240a..ff03ce0; "^### 5.3" 10 (tutor
  expected 9 — the theory-detour heading also starts with 5.3), total 310. Stray bash line
  "source/frdmmcxn236_m33_scratch.c" ran the .c as a script: "/*" globbed → /LICENSE.txt executed
  as a script, both stopped at a syntax error; file unchanged (commit stat matches). Rule: never
  type a bare path in bash; use cat / less / git diff.
5.3b (GDB only, image 5.3): force SysTick to preempt PendSV at 0x5E6 (str r3,[r1]: A's R4–R11 +
  g_tcb_a.sp saved, g_cur_tcb + PSP not yet switched), bp deleted before continue (2.5c-1b) so
  SysTick is taken before the str. E1 = A→B, plain nesting; E2 = B→A with g_tick = 99 → nested
  SysTick pends PendSV while PendSV is active. User composes: C1 GDB ICSR write (PENDSTSET bit 26,
  p.1677) + why no RMW; C2 g_tick = 99 write + why 99; Q1 nested stack / EXC_RETURN (decode) /
  RA; Q2 return target + which PendSV state SysTick could touch (objdump 0x114–0x140); Q3 E2 states
  (ICTFJ p.93), bx lr (RFKXX p.127), second entry: current TCB, saved PSP, landing.
### 5.3b composition checked — session 25, 2026-11-18 17:31 (one round; corrections carried)
C1 ✅ set {unsigned int}0xE000ED04 = (1u << 26) (W1S PENDSTSET bit 26, zeros ignored) — use
  0x04000000 in GDB. C2 ✅ set {unsigned int}0x2000803C = 99 (++ → 100 → cmp #99 / bls falls
  through). Q1 MSP ✅, 0xFFFF_FFF1 ✅, meanings ½ (4th: ES 1 = Secure not "Thumb"; DCRS bit 5 = 1; S 1
  = Secure frame); RA 0x5E8 ❌ (bp deleted → taken before 0x5E6, 2.5c-1b; 0x5E8 = bp-kept
  step-over case). Q2 destination ❌ (back to the interrupted instruction; str runs after return);
  registers ½ (r7 missed: SysTick push {r7} 0x114 / ldr.w r7 0x13C, restored on MSP; r1–r3 hardware
  stacked; claim holds). Q3 active-and-pending ✅, tail-chain ✅; second entry ½ (landing B ✅; E2 is
  B→A, first PendSV sets cur = A, str executes before the 1st bx lr → cur = A on the 2nd entry, A has
  run 0 instructions; PSP symbolic). Predictions R1–R8 asked (G1 0x5E6 cur A, G2 SysTick 0x114, G3
  0x5F6, G4 0x2C0; G5 0x5E6 cur B + g_tick 99 + pend, G6 0x5F6, G7 2nd entry 0x5CE, G8 0x5F6, G9 0x2C4).
### 5.3b predictions — session 25, 2026-11-18 17:42 (locked with flags; GDB list held until answered)
R1 r3 sym, g_tcb_a.sp 0x2000_8FB8, cur sym, psp_s 0x2000_8FB8; R2 lr 0xFFFF_FFF1, msp_s 0x2000_FF20,
  RA 0x5E8, SHCSR sym, ICSR 0x080F; R3 cur sym, psp_s 0x2000_9FB8, r4 0xB000_0004, SHCSR sym; R4 psp_s
  0x2000_9FA0, g_tcb_a.sp 0x8FB8; R5 SHCSR/ICSR/cur sym, g_tick 0; R6 lr 0xFFFF_FFE1, psp_s 0x2000_9FD8,
  SHCSR/ICSR sym; R7 g_tcb_a.sp 0x8FB8, cur sym, psp_s 0x8FB8; R8 cur sym, psp_s 0x9FD8, g_cnt_b yes.
Flags: 12 symbolic; R1b reason base 0x8FFC vs value; R1d/R3b/R7c PSP only changes at msr 0x5EE after
  ldmia; R2b arithmetic (FF88 − 0x20 = FF68) + PendSV MSP use; R2c kept vs 17:31 correction; R2e
  VECTACTIVE 15 vs reason + RETTOBASE; R3d bx lr not yet executed; R4a pop raises sp; R5d str runs
  before G6; R6 label cur B vs A; R6a 0xE1 vs Q1 0xFD + mvn.w lr,#2; R6b first PendSV loaded A; R7a
  derive from R6b − 0x20; R7b vs own Q3 landing B; R8b stacked base vs loop sp; R8c no reason.
  Rule applied: every flag answered before the GDB list.
### 5.3b addendum = lock — session 25, 2026-11-18 17:53 (all flags answered; GDB list issued)
R1 r3 0x2000_8028, g_tcb_a.sp 0x2000_8FDC, cur 0x2000_8020, psp_s 0x2000_8FFC; R2 lr 0xFFFF_FFF1,
  msp_s 0x2000_FF68, RA 0x5E6, SHCSR 0x0007_0400, ICSR 0x080F (RETTOBASE 0); R3 cur 0x2000_8028,
  psp_s 0x2000_8FFC, r4 0xB000_0004, SHCSR 0x0003_0400; R4 psp_s 0x2000_9FE0, g_tcb_a.sp 0x8FDC; R5
  SHCSR 0x0003_0400, ICSR 0x1008_0F00, g_tick 0, cur 0x2000_8028; R6 lr 0xFFFF_FFFD, psp_s 0x8FDC,
  SHCSR 0x0003_0400, ICSR 0x1008_0F00; R7 g_tcb_a.sp 0x8FDC, cur 0x2000_8020, psp_s 0x8FDC; R8 cur
  0x2000_8028, psp_s 0x2000_9FD8, g_cnt_b changed yes. No second flag round. GDB list G1–G9 issued
  (bp numbers from GDB's own "Breakpoint N" lines; temporary bp 1 at main).
### 5.3b measured + graded — session 25, 2026-11-18 18:35 (5.3b DONE; 5.1 Q3 claim CONFIRMED)
Result (raw): G1 bp 2 0x5E6 (cur A): r0 0x2000_8FB8, r1 0x2000_8030, r2 0x2000_8020, r3 0x2000_8028,
  psp_s 0x2000_8FD8, msp_s 0x2000_FF88; g_tcb_a 0x2000_8FB8 / 0x648; cur 0x2000_8020; SHCSR
  0x0007_0400; ICSR 0x080E → after write 0x0480_F80E. G2 bp 3 0x114: lr 0xFFFF_FFF1, msp_s
  0x2000_FF68, psp_s 0x8FD8, xPSR 0x6100_000F, SHCSR 0x0007_0C00, ICSR 0x0000_000F; MSP frame
  0xFF68: 0x2000_8FB8 0x2000_8030 0x2000_8020 0x2000_8028 0xA000_000C 0xFFFF_FFFD 0x5E6 0x6100_000E.
  G3 bp 4 0x5F6: r0 0x2000_9FE0, r4 0xB000_0004, r11 0xB000_000B, lr 0xFFFF_FFFD, psp_s 0x9FE0, msp_s
  0xFF88, cur 0x2000_8028, SHCSR 0x0007_0400, ICSR 0x080E. G4 bp 5 0x2C0: psp_s 0x2000_A000, msp_s
  0xFF88, g_tcb_a 0x8FB8. G5 bp 6 0x5E6 (cur B): r3 0x2000_8020, psp_s 0x2000_9FD8, g_tick 0, g_cnt_b
  0x192F2; ICSR after write 0x0480_F80E. G6 bp 7 0x5F6: psp_s 0x2000_8FD8, SHCSR 0x0007_0400, ICSR
  0x1000_E80E, g_tick 0, cur 0x2000_8020. G7 bp 8 0x5CE: lr 0xFFFF_FFFD, psp_s 0x2000_8FD8, msp_s
  0xFF88, xPSR 0x2100_000E, SHCSR 0x0007_0400, ICSR 0x080E, cur 0x2000_8020; frame 0x8FD8 = 5.3a H1
  frame word for word (RA 0x286, RETPSR 0x2100_0200, pad 0x281, r7 0xA000_0007). G8 bp 7 0x5F6: r4
  0xB000_0004, psp_s 0x2000_9FD8, g_tcb_a 0x8FB8 / 0x648, cur 0x2000_8028, SHCSR 0x0007_0400, ICSR
  0x080E. G9 bp 9 0x2C4: psp_s 0x2000_9FF8, cur 0x2000_8028, g_cnt_b 0x192F2, g_tcb_b 0x2000_9FB8 /
  0x650. Terminated while halted (stated).
Findings: (1) E1: SysTick nests on MSP 0xFF88 → 0xFF68 (PendSV uses no MSP), EXC_RETURN 0xFFFF_FFF1,
  RA 0x5E6 (bp deleted → taken before the str, 2.5c-1b confirmed again); its frame holds PendSV's
  r0–r3 (0x8FB8, &cur, A, B), lr 0xFFFF_FFFD (PendSV's own EXC_RETURN) and xPSR (IPSR 14). SHCSR
  0x0007_0C00 = SYSTICKACT 11 + PENDSVACT 10; ICSR 0x000F = VECTACTIVE 15, RETTOBASE 0 (two active).
  After return: str executed (cur B), switch identical to 5.3a (task_b psp 0x2000_A000, g_tcb_a.sp
  0x8FB8) → 5.1 Q3 claim CONFIRMED: SysTick touches no switch state (r7 saved by itself). (2) ICSR
  after the PENDSTSET write while halted: 0x0480_F80E = PENDSTSET 26, ISRPREEMPT 23 (pending will be
  handled on exit from Debug state, p.1678), VECTPENDING 15 (20:12, p.1679), RETTOBASE, VECTACTIVE 14.
  (3) E2: nested SysTick (g_tick 99 → 100 → 0) pended PendSV while active → G6 ICSR 0x1000_E80E =
  PENDSVSET 28 + VECTPENDING 14, ISRPREEMPT 0 (can't preempt itself) = active-and-pending (ICTFJ);
  bx lr tail-chained into PendSV (RFKXX): lr 0xFFFF_FFFD (from mvn.w lr,#2), PSP = A's loaded frame
  base 0x8FD8 (no unstack), ICSR PENDSVSET cleared at entry. 2nd PendSV saved A again (0x8FD8 − 0x20
  = 0x8FB8, unchanged — A ran 0 instructions) and switched to B (psp 0x9FD8 → B loop 0x9FF8). Net:
  an extra back-to-back switch; A lost its slice, B got two in a row — correct but wasteful.
  (4) g_cnt_b unchanged G5 → G9 (0x192F2): B resumed at a point where the next 0x2C4 came before
  any increment (B's RA not dumped — inference). (5) xPSR flags at PendSV entries vary (0x61 /
  0x21): UNKNOWN by RMRDS p.114.
Grades: R1 ½ (a ✅, c ✅; b 0x8FDC vs 0x8FB8 — addendum changed the right value; d 0x8FFC vs 0x8FD8);
  R2 ⅗ (a ✅, b ✅, c ✅; d 0x0007_0400 vs 0x0007_0C00; e 0x080F vs 0x000F — own RETTOBASE 0
  contradicted the value); R3 ½ (a ✅, c ✅; b 0x8FFC vs 0x9FE0; d 0x0003_0400 vs 0x0007_0400); R4 0
  (0x9FE0 vs 0xA000; 0x8FDC vs 0x8FB8); R5 ¼ (c ✅; SHCSR, ICSR 0x1008_0F00 vs 0x1000_E80E, cur B vs
  A); R6 ¼ (a ✅ mvn; b 0x8FDC vs 0x8FD8; SHCSR; ICSR pending vs cleared at entry); R7 0 (0x8FDC /
  cur A / 0x8FDC vs 0x8FB8 / B / 0x9FD8); R8 ⅓ (a ✅; b 0x9FD8 vs 0x9FF8; c yes vs no). Total ≈ 2½/8.
Weak points: a flag on a REASON was answered by changing a right VALUE (R1b); SHCSR/ICSR words
  built without the field tables (0x0003_… drops the logged fault enables 16–18; 0x1008_0F00 puts
  fields in wrong bits); PSP vs r0 timing (mrs/stmdb/ldmia/msr) still mixed up (R1d, R3b, R6b, R7c);
  pop direction (R4a). Strengths: R2a–c (nested frame, MSP, RA rule applied), R6a (mvn), every flag
  answered before the run (new rule kept). 5.3 DONE. Next: 5.4 (FP in tasks) or Phase 5 self-test.
### 5.3b commit + next-step choice — session 25, 2026-11-18 19:04
Commit 50026a6 (log, +89) pushed ff03ce0..50026a6; "^### 5.3" 15 (tutor expected 14 — all five
  new headings start with 5.3), total 315. Theory recap (18:58): plain step-by-step of the 5.3b
  GDB session (freeze mid-switch, pend SysTick via ICSR, nested on MSP, switch intact; E2 double
  switch). Recommendation: 5.4 before the Phase 5 self-test (FP switch = last scheduler gap +
  classic interview question; 5.2 LSPACT finding fresh; test should cover all of Phase 5).
  Estimate: 5.4a design 1.5–2 h, 5.4b code + board 3–4 h, 5.4c corruption-then-fix 1–1.5 h, self-
  test 1–1.5 h, Field Guide P5 1–1.5 h ≈ 8–10 h (3–4 sessions) before the 6 Dec time box.
### Phase 5 self-test issued — session 25, 2026-11-18 19:15 (paper, open-book, 3 Qs)
Decision (user, 19:13): 5.4 FP in tasks DEFERRED; Phase 5 wraps with self-test + Field Guide P5.
Q1 SysTick frames (image 5.3): a from main printing (Thread MSP FPCA 1, sp 0x2000_FFF0): EXC_RETURN
  + decode, words, base; b from task_a loop (sp 0x2000_8FFC): EXC_RETURN, base, SPREALIGN + rule; c
  NEW: task_a after one FP instruction (FPCA 1), same sp: EXC_RETURN, words, base, FPCAR. Q2 PendSV
  B→A walk from psp_s 0x2000_9FD8, g_tcb_a.sp 0x8FB8 (A frame SPREALIGN 1): r0 / psp_s after 0x5D4
  0x5D8 0x5E8 0x5EA 0x5EE; g_tcb_b.sp after 0x5DC, cur after 0x5E6; psp_s at A's first instruction
  (pop arithmetic + realign word). Q3 SHCSR + ICSR bit by bit at 5.3a H1, 5.3b G2, 5.3b G6; NEW d: IRQ
  39 preempting SysTick-in-PendSV: SHCSR, ICSR, EXC_RETURN + where IRQ 39's active state lives.
  Rules: every value sourced, field names + meanings, no symbolic values. Bench Map v226.
### Phase 5 self-test graded — session 25, 2026-11-18 23:37: 1.6/3
Q1 0.42: a ½ (0xFFFF_FFE9 ✅, 26 words ✅, base 0x2000_FF88 ✅ = 2.4/5.2 measured but not cited;
  meanings ES "Thumb" / DCRS 0 / S "Non-secure" ❌ — ES 1 = Secure, DCRS bit 5 = 1, S 1 = Secure frame);
  b ½ (0xFFFF_FFFD ✅, SPREALIGN 1 ✅, RPBVF p.109 ✅; base 0x8FDC ❌ = 0x8FD8 (realign 0x8FFC → 0x8FF8
  first, 5.3a H1), RETPSR location 0x8FF8 ❌ = frame + 0x1C = 0x8FF4; same meanings errors); c ¼ (26
  words ✅, FPCCR/FPCAR pages ✅; 0xFFFF_FFCD ❌ = 0xFFFF_FFED (DCRS 1; logged 4.1/4.2 PSP + FP);
  base 0x8F94 ❌ = 0x8FF8 − 0x68 = 0x8F90; FPCAR 0x8F94 ❌ = base + 0x20 = 0x8FB0 (5.2: FPCAR = frame
  + 0x20); RPBVF / RSGKY not cited).
Q2 0.7: a 3/5 (0x5D4, 0x5D8, 0x5E8 ✅ incl. "PSP not updated until msr"; 0x5EA r0 0x8FDC ❌ =
  0x8FB8 + 0x20 = 0x8FD8, 0x5EE follows ❌); b ✅ (0x9FB8, 0x2000_8020); c ½ (0x8FFC ✅ value; pop
  arithmetic wrong: 0x8FD8 + 0x20 = 0x8FF8, + 4 because RETPSR.SPREALIGN 1 = 0x8FFC; rule not cited).
Q3 0.51: a ½ (SHCSR 0x0007_0400 ✅ fields; ICSR 0x080F ❌ = 0x0000_080E, own table says VECTACTIVE
  14); b ½ (SHCSR 0x0007_0C00 ✅; ICSR 0x080F ❌ = 0x0000_000F, own table RETTOBASE 0 vs bit 11 = 1);
  c ½ (SHCSR ✅; ICSR 0x1008_0F00 ❌ = 0x1000_E80E — VECTPENDING 14 at 20:12 missing, fields
  misplaced); d 0.55 (SHCSR 0x0007_0C00 ✅ — IRQs not in SHCSR; ICSR 0x0037_0800 ❌ = 0x0000_0037:
  VECTACTIVE 55 in 8:0, RETTOBASE 0 — already MEASURED in the Phase 2 self-test GDB check (ICSR
  0x0000_0037, lr 0xFFFF_FFF1, SHCSR 0x0000_0800); 0xFFFF_FFF1 ✅ value, meanings ½; NVIC_IABR ½ —
  IABR1 bit 7 for IRQ 39, register ID not cited).
Weak points (TOP for Phase 6): (1) EXC_RETURN MEANINGS — ES/DCRS/S wrong for the 5th time; values
  right only when copied, wrong when derived (0xCD); (2) hex words built from a field table that the
  value then contradicts (4 ICSR words); (3) SPREALIGN known but not applied to the frame base or the
  pop (Q1b/c, Q2c); (4) citations missing although required. Strengths: Q2 r0-vs-PSP timing fixed
  (stmdb/ldmia change r0 only, PSP only at msr), SHCSR words all right, IRQ active state in NVIC.
GDB check: not needed — every value except Q1c is measured in the log (5.2, 5.3a, 5.3b, Phase 2
  check); Q1c needs FP in a task (5.4, deferred). Next: Field Guide Phase 5, then Phase 5 closed.
### Phase 5 closed — session 25, 2026-11-19 08:42–09:05
Field Guide (doc 8724fa96, rev 42 → 53) heading → "M33 Field Guide: Phases 0–5 in Plain Words"
  (H1 + intro "Phase 5 (sessions 1–25)"; the doc's display title could not be renamed from here —
  rename it on claude.ai). New sections after "SVC: asking for privilege back": A two-task scheduler
  of our own (5.0–5.1: stacks/TCB table, hand-built 16-word frame table, PendSV_Handler 8 steps with
  image 5.3 addresses, why PendSV is lowest); Starting the first task (5.2: measured table, lazy FP
  state left behind FPCCR 0xC000_047D / FPCAR 0x2000_FFA8, trap: pend after everything main must
  do); Time slicing (5.3a: 4-step slice boundary with RFKXX tail-chain, RPBVF realign 0x8FFC → 0x8FF8
  → frame 0x8FD8 SPREALIGN 1, B 0x9FD8 SPREALIGN 0, numbers table 70 cycles / 4,800,954 / ~46 per
  pass, RMRDS flags UNKNOWN, RDQHW no barrier); Breaking into a switch on purpose (5.3b: E1/E2 table,
  why safe, double-switch cost, ISRPREEMPT, bp numbering). EXC_RETURN table + row 0xFFFF_FFFD with
  the ES / DCRS / S meanings. Lessons: Phase 5 additions (7 items) + self-test 1.6/3 line. Quick
  reference: Phase 5 numbers (image 5.3, 12 rows). Still open: "Phase (5): done …"; Phase 5 open
  items (FP in tasks / LSPACT left 1, Q1c unmeasured, 5.3b B RA not dumped, next phase 6 = FreeRTOS
  ARM_CM33_NTZ port vs our switcher).
PHASE 5 CLOSED (5.0 paper, 5.1 5½/8, 5.2 3/8, 5.3a 3/8, 5.3b 2½/8, self-test 1.6/3; 5.4 deferred).
  Board: image 5.3, no session, no breakpoints. Bench Map v228. Next: Phase 6 (plan before 6 Dec).
### Session 25 end (2026-11-19 09:10)
Session ended at the user's request (fresh session next with a continuation prompt). State: image 5.3
  in flash (2a202a9); last run (5.3b) ended halted at G9 bp 0x2C4 and was Terminated. Phase 5
  CLOSED; 5.4 deferred. Field Guide doc 8724fa96 rev 53 (heading Phases 0–5; card title rename by
  user). Bench Map v228. Next: session-26 intake, then the Phase 6 plan (FreeRTOS ARM_CM33_NTZ port on
  our startup/.ld). Continuation prompt: continuation_prompt_session26.txt.
### Session 25 summary (2026-11-17 16:08 → 2026-11-19 09:10)
Intake: log lacked Session 24 end/summary (user's session24_end_blocks.md appended with a leading
  newline — log had no EOF newline); sources = image 5.1, md5s first recorded; Bench Map caught up.
5.2 (3/8): start pend after line 308 → main never resumes; entry LR 0xFFFF_FFE9, 26-word MSP frame
  0x2000_FF88 never popped, RA 0x430 = isb; task_a PSP 0x2000_9000; FPCCR 0xC000_047D / FPCAR
  0x2000_FFA8 left with LSPACT 1. Theory: "pend"; why SysTick pends; objective of Phase 5.
5.3a (3/8): SysTick g_tick / SLICE_TICKS 100 → PENDSVSET; A LED, B UART (500000u); start pend after
  the IRQ 39 if/else; tail-chain (LR 0xFFFF_FFFD), SPREALIGN 1 (A 0x8FD8) / 0 (B 0x9FD8), saved PSPs
  0x8FB8 / 0x9FB8, switch 70 cycles, slice 4,800,954; 9 of 12 misses flagged, no addendum.
5.3b (2½/8): GDB-forced SysTick inside PendSV — nested on MSP, switch intact (5.1 Q3 claim
  confirmed); g_tick 99 → active-and-pending → double switch; all flags answered (new rule kept), one
  right value changed. Self-test 1.6/3. Field Guide Phases 0–5. PHASE 5 CLOSED.
Commits: 386e8c0, c00f67a, c82240a, 2a202a9, ff03ce0, 50026a6, 2f819ae, Phase-5-closed log commit.
Tutor corrections: reconstructed session-24 end blocks withdrawn for the user's original; GDB list
  used delete 2 / condition 1 (temporary bp = #1); "^### 5.3" expected counts 9 / 14 (actual 10 /
  15). Bench Map v219 → v228.

### Session 26 intake (2026-11-19 09:03)
learning_log.md 4,654 lines, LF only, newline at EOF, md5 ebbdacb5aa175443f0f6213fc3dff234; 321 "###"
  headings (319 + the user-appended "Session 25 end" 4633 / "Session 25 summary" 4639), all at column 1,
  no duplicates; "^### Phase 5 closed" 1 (4616), "^### Session 25" 3 (intake 4211, end, summary) → no
  end-block file needed. Sources = image 5.3 line map: .c 348 lines CRLF md5 c1e6e34495cd78f72295b1687ac21814
  (first record), .S 170 lines CRLF md5 91834c1056b2a0a9431820255b92ab73 ✅, .ld 45 newlines CRLF no EOF
  newline md5 83f60f7ff0b472dccfacf54545d00f1c ✅. core_cm33_sdk26.6.h read in full (3,246 lines; read-only,
  not in the build); EXC_RETURN bit comments at lines 2302–2308 (S 6 "stack used to push registers:
  0=Non-secure 1=Secure", DCRS 5 "0=skipped 1=saved", ES 0 "security state exception was taken to")
  → drill material for the session-25 TOP weak point. Bench Map v228 read (current block, roadmap,
  scores, open questions, footer; older history entries skimmed) → v229 (intake, Phase 4/5 rail
  markers done, 5.3/test rows tidied, Phase 6 proposed steps). Upstream FreeRTOS-Kernel V11.1.0+
  ARM_CM33_NTZ/non_secure checked by the tutor: handlers named SVC_Handler / PendSV_Handler /
  SysTick_Handler (portasm.c / port.c) → clash with our .S PendSV_Handler and .c SysTick_Handler /
  SVC_Handler; port.c uses raw-address macros (portNVIC_SHPR3_REG 0xe000ed20, SysTick 0xe000e010–18,
  VTOR 0xe000ed08) → session-9 note confirmed upstream, SDK 26.06 copy still to check (6.0).
  Asked: git log --oneline -3 + git status --short (owed: "log: session 25 end + summary"),
  Breakpoints view empty?, any debug session left? Phase 6 step list proposed; waiting for "go".

### 6.0 issued — session 26, 2026-11-19 09:45 (paper, lighter format)
Phase 6 step list approved ("go", 09:42). Commit 553febc "log: session 26 intake" pushed (322
  headings). 6.0: step 1 SDK Select-String check (kernel version, port.c includes/raw addresses,
  handler names, memset/memcpy count, header EXC_RETURN lines 2302–2308); user composes D1 kernel
  source (S/U), D2 file list, D3 allocation (T/H), D4 handler clash (file + line), D5 libc (N/L),
  D6 SECURE_ONLY/TRUSTZONE/MPU/FPU + initial EXC_RETURN 8-bit back-decode, D7
  configMAX_SYSCALL_INTERRUPT_PRIORITY; Q1 vStartFirstTask MSP reset vs 5.2 frame 0x2000_FF88, Q2
  saved-context words + per-task EXC_RETURN, Q3 BASEPRI vs IRQ 39 level 0 / FromISR. Upstream
  reference: FreeRTOS-Kernel 83a45bf (V11.1.0+). Bench Map v231.  
### 6.0 step 1 SDK check — session 26, 2026-11-19 10:10
SDK 26.06 rtos\freertos: freertos-kernel + freertos-kernel-upstream; tasks.c only in -upstream →
  kernel V11.2.0 (task.h:56). port.c includes FreeRTOS.h 37, task.h 38, mpu_wrappers.h 41,
  mpu_syscall_numbers.h 42, portasm.h 45 (secure_context.h 49 / secure_init.h 50 under TrustZone) —
  no CMSIS; raw addresses SYSTICK_CTRL 0xe000e010 (94), SHPR3 0xe000ed20 (97), VTOR 0xe000ed08 (112)
  → session-9 note CONFIRMED on the SDK copy. portINITIAL_EXC_RETURN 0xfffffffd (308) / 0xffffffbc
  (325), used at 1627 / 1673. Handlers: SysTick_Handler port.c 1054; PendSV_Handler portasm.c 269
  (MPU) / 398 (non-MPU); SVC_Handler portasm.c 470 (MPU) / 508 (non-MPU). memset/memcpy in tasks.c +
  queue.c: 12. core_cm33_sdk26.6.h EXC_RETURN_S..ES 2303–2308. SDK line numbers differ from the
  upstream-main numbers quoted at issue → cite SDK lines. Bench Map v232.
### 6.0 SDK line map — session 26, 2026-11-19 11:21
port.c (V11.2.0): handler check 1720–1740 (assert SVC 1737, PendSV 1738); priority probe SHPR2 =
  0xFF000000 1754, configASSERT(ucMaxSysCallPriority) 1768 (no separate
  vPortConfigureInterruptPriorities matched — probe appears inline); SHPR3 |= PENDSV/SYSTICK 1818/1819;
  vPortValidateInterruptPriority 2095, assert 2132. portasm.c: vStartFirstTask 214 (ldr VTOR 220,
  svc 228); ulSetInterruptMask 235 (msr basepri 243); non-MPU PendSV 398 (tst lr,#0x10 407, stmdb
  r0!,{r2-r11} 414). freertos-kernel folder: 14 files, names truncated by Format-Table → re-listed
  by name (optional). These SDK lines replace the upstream numbers quoted at 6.0 issue. Bench Map v233.
### 6.0 freertos-kernel folder listed — session 26, 2026-11-19 11:22
SDK rtos\freertos\freertos-kernel = NXP wrapper, no kernel source: CMakeLists.txt, LICENSE, 5 x
  middleware_freertos-kernel*.cmake, README.md, SCR.txt, include\freertos_tasks_c_additions.h,
  mcuxsdk-doc\*.png, template\FreeRTOSConfig.h, ARM_CM33_3_priority_bits\FreeRTOSConfig_Gen.h.
  → the only kernel source is freertos-kernel-upstream (V11.2.0). Template configs NOT opened (rule:
  no template values). Folder name "ARM_CM33_3_priority_bits" = independent NXP statement agreeing
  with 2.2a (0xFF → 0xE0, 3 bits); cite name only.  
### 6.0 graded — session 26, 2026-11-19 12:13
Score 5¾/10 (1 per item): D1 ½ (S/U mislabelled — SDK kernel IS upstream V11.2.0), D2 ½ (own files
  mixed in; port headers + include\ missing; left-out list not about kernel files), D3 ½ (T right,
  reason off, timer callback not needed with timers off), D4 ½ (slots + 1737/1738 right; the 3 link
  clashes .S PendSV_Handler / .c SysTick_Handler / .c SVC_Handler not named), D5 ¼ (not one pick, no
  memset/memcpy reason), D6 ¾ (values 1/0/0/1 and 0xFD bits right; S meaning wrong — "return target"
  vs header 2303 "stack used to push registers"; ES vague vs 2308 → TOP weak point still open), D7 ½
  ("0x20 or 0x40"), Q1 1 (MSP ← VTOR[0] 0x2001_0000 reclaims 5.2 frame 0x2000_FF88), Q2 ½ (per-task
  EXC_RETURN/FType reason right; 10 words = PSPLIM + EXC_RETURN + R4–R11 muddled), Q3 ¾ (BASEPRI +
  FromISR right; SysTick/PendSV masked not stated; port SHPR3 |= 1818/1819 overrides our .c 327
  0x80). Answers carried pasted citation markers without line numbers. Rework owed: D1, D2, D3
  reason, D4, D5, D6 S/ES, D7. Bench Map v234.
### 6.0 rework graded — 6.0 CLOSED — session 26, 2026-11-19 12:24
Rework 8½/10: D1 S (SDK freertos-kernel-upstream V11.2.0) ✅; D2 ¾ (include\ + left-out list
  right; missed portasm.h (port.c 45) and portmacrocommon.h; portmacro.h arrives via FreeRTOS.h →
  portable.h, not port.c 37–45); D3 T + nm reason ✅; D4 ½ (structure + .weak reasoning right, line
  numbers from OLD files startup_m33_3.S / _scratch_4.c — real: .S PendSV_Handler 124–144 (label
  127, .ltorg 144); .c SysTick_Handler 140–146 + g_tick 121 + SLICE_TICKS 71; SVC_Handler 198–219 +
  g_svc_num/count 108/109; also main SysTick setup 321–329 must go — port programs SysTick); D5 L,
  drop -nostdlib ✅; D6 S = stack pushed on, ES = state taken to, both 1 (Secure) ✅ — TOP weak
  point answered on paper, confirm on live LR in 6.1; D7 0x20 (0x20&0xE0=0x20, 0x20&0x1F=0), IRQ 39
  level 0 cannot FromISR (2132) ✅. Q2 fixed by tutor: 10 words (PSPLIM, EXC_RETURN, R4–R11) vs our 8.
  FreeRTOSConfig.h drafted (static only, timers off, SECURE_ONLY 1 / TZ 0 / MPU 0 / FPU 1, MAX_SYSCALL
  0x20, CHECK_HANDLER_INSTALLATION 1, configASSERT → g_assert_file/line; configKERNEL_INTERRUPT_
  PRIORITY unused by this port). Pending: Select-String confirm of D4 lines. Bench Map v235.
### 6.0 CLOSED + 6.1a issued — session 26, 2026-11-19 12:42
D4 lines confirmed by Select-String on source\: .S PendSV_Handler 127, .ltorg 144 (115 =
  Reset_Handler pool, stays); .c SLICE_TICKS 71, g_svc_num 108, g_svc_count 109, g_tick 121,
  SysTick_Handler 140, SVC_Handler 198 → 6.0 CLOSED. 6.1a issued: copy SDK freertos-kernel-upstream
  V11.2.0 tasks.c, queue.c, list.c, LICENSE.md, include\*.h, port.c, portasm.c, portasm.h,
  portmacro.h, portmacrocommon.h into source\freertos\ (same sub-paths); FreeRTOSConfig.h (sha256
  5e810ec2…03df2c, 84 lines LF) into source\; SHA-256 check SDK vs copy per file. No build (auto-build
  off) until 6.1b include paths + library and 6.1c source edits. Bench Map v236.
### 6.1a licence check — session 26, 2026-11-19 13:01
SDK freertos-kernel-upstream root has no LICENSE file (root: croutine.c, event_groups.c, list.c,
  queue.c, stream_buffer.c, tasks.c, timers.c + 11 NXP *.cmake). NXP wrapper
  freertos-kernel\LICENSE = BSD-3-Clause (26 lines) → covers NXP's CMake glue, NOT the kernel →
  not copied. Kernel licence = MIT text in each file header. Top-level MIT LICENSE for
  source\freertos\ deferred to repo packaging (2–5 Dec), from the official FreeRTOS-Kernel repo.
  Tutor error: a "<name>" placeholder in a runnable command → Copy-Item "Illegal characters in
  path", no effect; no placeholders in runnable commands from now on.
  SPDX check: source\freertos\tasks.c:5 / :7 and ...\non_secure\port.c:7 / :9 = "SPDX-License-Identifier:
  MIT" + MIT "Permission is hereby granted" → licence carried in file headers ✅.
### 6.1a done — session 26, 2026-11-19 13:07
SHA-256 SDK vs copy: 29/29 OK — source\freertos\ list.c, queue.c, tasks.c; include\ 21 headers
  (atomic, croutine, deprecated_definitions, event_groups, FreeRTOS, list, message_buffer,
  mpu_prototypes, mpu_syscall_numbers, mpu_wrappers, newlib-freertos, picolibc-freertos, portable,
  projdefs, queue, semphr, StackMacros, stack_macros, stream_buffer, task, timers); portable\GCC\
  ARM_CM33_NTZ\non_secure\ port.c, portasm.c, portasm.h, portmacro.h, portmacrocommon.h.
  FreeRTOSConfig.h in source\ sha256 5e810ec2…03df2c, 84 lines ✅. Not built, not committed.
  6.1b-1 issued: read-only paste of MCU C Compiler / Assembler / Linker "All options", Linker
  General ticks (-nostdlib?), Managed Linker Script (manage? library? script path).
### 6.1b-1 build settings read — session 26, 2026-11-19 13:37
MCU C Compiler: -DCPU_MCXN236VDF … -D__REDLIB__ -I"…\source" -O0 -g3 -gdwarf-4 -Wall
  -ffunction-sections -fdata-sections -fno-builtin -mcpu=cortex-m33 -mfpu=fpv5-sp-d16
  -mfloat-abi=hard -mthumb -fstack-usage -specs=redlib.specs. Assembler: -x assembler-with-cpp
  -D__REDLIB__ -I"…\source" … -specs=redlib.specs. Linker: -nostdlib -Map --gc-sections
  -print-memory-usage --sort-section=alignment --cref -mfloat-abi=hard -T m33_scratch.ld -L .. →
  no library linked today (not even libgcc). D5 "L = drop -nostdlib" is unsound: the driver would
  add crt0/crti/crtbegin + full newlib (≠ Redlib headers, needs .init/.fini our .ld lacks). Tutor
  accepted D5 at 12:24 without checking the link line — correction logged. D5 to re-pick: N (own
  memset/memcpy, -nostdlib kept) or L (keep -nostdlib + explicit Redlib archives). 6.1b-2 issued:
  add -I source/freertos/include and source/freertos/portable/GCC/ARM_CM33_NTZ/non_secure (Debug,
  workspace_loc form), no build.
### 6.1b done + D5 re-pick + 6.1c issued — session 26, 2026-11-19 13:45
D5 re-picked N (keep -nostdlib, own memset/memcpy byte loops): link stays transparent, covers
  kernel's 12 calls + GCC-emitted ones. 6.1b: compiler -I now source, source\freertos\include,
  source\freertos\portable\GCC\ARM_CM33_NTZ\non_secure (Debug, workspace_loc; shown absolute in All
  options). 6.1c files issued: startup_m33.S 150 lines sha256 4a5586a2…a878e2 (PendSV_Handler block
  124–144 deleted, header comment +2); frdmmcxn236_m33_scratch.c 294 lines sha256 c640bdc9…6d83d0
  (removed Phase 5 TCBs/frames/task_b/PENDSVSET start, SysTick_Handler + g_tick + SLICE_TICKS,
  SVC_Handler + g_svc_*, main SysTick RVR/CVR/CSR + SHPR3 writes, TASK_A/B_STACK_TOP; added
  FreeRTOS.h/task.h, memset/memcpy with no-tree-loop-distribute-patterns, g_assert_line/file,
  vApplicationGetIdleTaskMemory, static TCB/stack for task A (256 words) + idle (128 words), task_a
  LED + vTaskDelay(500 ms), xTaskCreateStatic prio 1 + vTaskStartScheduler). Tutor trial build
  (arm-none-eabi-gcc 13.2.1, newlib headers, -nostdlib): 0 warnings, FLASH 5940 B, RAMB 1944 B,
  word0 0x2001_0000, slots 11/14/15 = 0xa6d/0xa0d/0x695 = port SVC/PendSV/SysTick. Not yet built in
  IDE. Bench Map v237.
### 6.1c done + 6.1d issued — session 26, 2026-11-19 14:25
6.1c applied: frdmmcxn236_m33_scratch.c sha256 c640bdc9…6d83d0 294 lines ✅, startup_m33.S
  4a5586a2…a878e2 150 lines ✅. git status: M .cproject (+2 = 6.1b include paths), M .c, M .S, ??
  source/FreeRTOSConfig.h, ?? source/freertos/; --stat 59 insertions, 131 deletions; .S diff = header
  comment + PendSV block only ✅. 6.1d issued: Clean + Build (Debug); paste warnings/errors, memory
  table, map addresses of SVC/PendSV/SysTick/Reset/vStartFirstTask/memset/memcpy/idle-memory/
  pxCurrentTCB, check no handler from our objects, .su for our file + kernel call chain; stage 33
  files (no push yet).
### 6.1d build — session 26, 2026-11-19 14:28
Clean + Build Debug: 0 errors, 0 warnings (5.7 s). 7 objects: port.o, portasm.o, list.o, queue.o,
  tasks.o, frdmmcxn236_m33_scratch.o, startup_m33.o; link -nostdlib -T m33_scratch.ld --gc-sections.
  FLASH 5868 B (0.56%), RAMB 1936 B (5.91%); size: text 5858, data 8, bss 1928. Tutor trial build
  (newlib headers) 5940 / 1944 B — differs by header/toolchain only. Map / .su checks pending.
### 6.1d PASS (build) + 6.1e issued — session 26, 2026-11-19 15:45
Map: SysTick_Handler 0x228, vStartFirstTask 0x554, PendSV_Handler 0x574, SVC_Handler 0x5d4,
  vApplicationGetIdleTaskMemory 0x1138, Reset_Handler 0x1420, memset 0x1618, pxCurrentTCB
  0x2000800c; handler grep against startup_m33/scratch.o empty → no clash; memcpy gc'd (no caller
  until queue.c used in 6.2). .su (all static): memset 32, memcpy 32, vApplicationGetIdleTaskMemory
  24, uart4_putc 16, uart4_puts 16, task_a 16, main 32; vTaskDelay 24, vTaskStartScheduler 16,
  xTaskResumeAll 40, xTaskIncrementTick 40, vTaskSwitchContext 24, prvIdleTask 16,
  prvAddCurrentTaskToDelayedList 32, xPortStartScheduler 24 → task_a deepest ≈ 120 B + switch ≤ 208 B
  ≪ 1024 B. 33 files staged (M .cproject/.c/.S, A FreeRTOSConfig.h + 29 kernel files). Commit +
  push. 6.1e issued: predictions P1–P6, then flash; BP vStartFirstTask / SVC_Handler / task_a; MSP
  reset, svc LR back-decode + frame size, CONTROL, BASEPRI, PSP, PSPLIM vs s_task_a_stack,
  g_assert_line, UART + LED free run. Bench Map v238.
### 6.1e run 1 (partial) — session 26, 2026-11-19 16:14
Predictions NOT sent before the run → P1 forfeited (measured, not predicted). BP1 vStartFirstTask
  (0x554, portasm.c 216): MSP 0x2000_FFB8 (72 B used below 0x2001_0000 by main + scheduler start);
  VTOR 0x0000_0000; word0 0x2001_0000; $control / $basepri = void (register names differ in this
  GDB server). stepi ×6 → 0x562 (past ldr ×3, msr msp, cpsie i, cpsie f): MSP = 0x2001_0000 →
  main's frame reclaimed, 6.0 Q1 CONFIRMED on hardware. Reaching BP1 ⇒ port.c 1737/1738 handler
  asserts passed (g_assert_line check pending). "BP2" readings lr 0x4e1, msp 0x2001_0000, size 0 were
  taken at 0x562, not in SVC_Handler → VOID (0x4e1 = return into xPortStartScheduler). Next: register
  names (info all-registers), P2–P6, continue to BP2/BP3.
### 6.1e register names + pre-svc state — session 26, 2026-11-19 16:25
GDB names (info all-registers): control_s / basepri_s / primask_s / faultmask_s / msplim_s /
  psplim_s / msp_s / psp_s (Secure, live) + *_ns set (unused). At 0x562 (vStartFirstTask+14, after
  msr msp + cpsie i/f): msp_s 0x2001_0000, psp_s 0, control_s 0xC, basepri_s 0x20 (= D7, kernel
  critical section from task create / scheduler start still holding SysTick masked), primask_s 0,
  msplim_s 0, psplim_s 0, s15 = 3.0 (raw 0x40400000, main .c 272–273), fpccr 0xC000047C, fpcar
  0x2000FF98, lr 0x4e1 = xPortStartScheduler+292. control_s decode (C0) owed with P2–P6.
### 6.1e predictions — session 26, 2026-11-19 16:28 (before BP2/BP3)
C0 control_s 0xC: nPRIV 0, SPSEL 0, FPCA 1, SFPA 1. P2 LR at SVC_Handler 0xFFFF_FFE9, decoded as
  ES 1, b1 0, SPSEL 0, Mode 1, FType 0, DCRS 0, S 1, b7 1. P2b frame 104 B (0x68, 26 words). P3
  control_s in task_a 0xE (nPRIV 0, SPSEL 1, FPCA 1, SFPA 1). P4 basepri_s 0x0. P5 psplim_s = base
  of task_a's static stack ("g_task_a_stack"). P6 UART "Hello", "IRQ 39 taken", "Task B active";
  LED every 500,000 loop iterations, ≈5 blinks in 10 s. Recorded verbatim; graded after the run.
### 6.1e PASS — 6.1 CLOSED — session 26, 2026-11-19 16:41
BP2 SVC_Handler (0x5d4, portasm.c 510): LR 0xFFFF_FFE9, MSP 0x2000_FF98 → frame 0x68 = 104 B
  (extended: FPCA = 1 from main .c 272–273), control_s 0x0 (FPCA/SFPA cleared on entry), basepri_s
  0x20. BP3 task_a (0x127c, .c 223): control_s 0x2 (SPSEL 1, nPRIV 0, FPCA 0), basepri_s 0x0
  (vRestoreContextOfFirstTask, portasm.c 131+), PSP 0x2000_8530 (start 0x2000_8540 after 8-word pop,
  − task_a prologue 16 B = .su), psplim_s 0x2000_8148 = &s_task_a_stack, &s_task_a_stack[256]
  0x2000_8548, g_assert_line 0 (port.c 1737/1738 passed). Free run: UART "Hello" / "IRQ 39 taken" /
  "Scheduler start"; LED 10 blinks in 10 s = toggle every 500 ms (vTaskDelay(pdMS_TO_TICKS(500))).
  Predictions 5¼/7: C0 ✅; P2 hex ✅, DCRS decoded 0 but 0xE9 = 1110_1001 → bit 5 = 1 (½); P2b 104 B
  ✅; P3 ❌ 0xE vs 0x2 (FPCA = NOT FType = NOT 1 = 0; SFPA 0); P4 0x0 ✅; P5 base of task A stack ✅,
  name s_task_a_stack not g_ (¾); P6 ❌ predicted the Phase 5 program (Task B, 500,000 iterations).
  TOP weak point: hex right, bit-by-bit decode still slips → write the 8 bits under the hex before
  reading fields. Lesson: predict from the code being flashed. Bench Map v239.
### Log catch-up — session 26, 2026-11-19 16:44
git log: e1679d0 (HEAD = origin/main) "6.1d: FreeRTOS V11.2.0 ARM_CM33_NTZ (Secure-only) builds on
  own startup + .ld, 0 warnings", b49d077, 553febc; status clean → the 14 blocks issued 12:13–16:41
  ("6.0 graded" … "6.1e PASS — 6.1 CLOSED") had not been appended; appended together here, in issue
  order. Expected heading count after this append: 326 + 15 = 341.
### Log caught up + 6.2 issued — session 26, 2026-11-19 16:50
Catch-up appended (14 blocks 12:13–16:41 + catch-up block): 341 headings, no duplicates, +143 / −0
  (= file 143 lines), commit f02424f pushed. 6.2 issued: frdmmcxn236_m33_scratch.c 347 lines sha256
  ce5e825b…87ce15f (from c640bdc9…, +59 diff lines): queue.h; TASK_B_STACK_WORDS 256, TASK_A_PRIO 1,
  TASK_B_PRIO 2, Q_LEN 4, A_SPIN_TICKS 3; g_cnt_b, g_last_val, g_send_tick, g_recv_tick; static TCB +
  stack B, StaticQueue_t + 16 B storage; uart4_put_u32; task_a sends count (xQueueSend, 0 wait) then
  spins 3 ticks then vTaskDelay(500 ms); task_b xQueueReceive(portMAX_DELAY) → "B got N dt=T"; main
  xQueueCreateStatic + create A + B. Tutor trial build: 0 warnings, FLASH 9116 B, RAMB 3144 B, memcpy
  linked (queue copy), .su task_a 24, task_b 24, uart4_put_u32 32, xQueueGenericSend 48,
  xQueueReceive 48, prvCopyDataToQueue 32, xTaskRemoveFromEventList 40. User asked why the .c was
  changed → tutor explained each change (lighter format: tutor drafts routine code) and offered A
  (keep tutor file) / B (write it himself); user installed the file (option A).
### 6.2 predictions — session 26, 2026-11-20 11:33 (before build)
File installed: frdmmcxn236_m33_scratch.c sha256 CE5E825B…87CE15F, 347 lines ✅. P1 run 1 (B prio 2):
  "B got 1 dt=0" — B unblocked by xQueueSend, switch in the same tick. P2: preempted in the
  xQueueSend path / callee; switch requested by SCB_ICSR PENDSVSET (1u << 28 @ 0xE000ED04). P3: A's
  saved EXC_RETURN 0xFFFF_FFFD, low byte 1111_1101 → S 1, DCRS 1, FType 1, Mode 1, SPSEL 1, b1 0, ES 1.
  P4 run 2 (B prio 1): dt=3, A's PC in xTaskGetTickCount (A runs the whole 3-tick spin, slice switch
  after). P5: LED toggle every 503 ms (3-tick spin + 500-tick delay). Recorded verbatim; graded after
  both runs.
### 6.2 run 1 build — session 26, 2026-11-20 11:34
Build (TASK_B_PRIO 2): 0 errors, 0 warnings; FLASH 9028 B, RAMB 3136 B; size text 9018, data 8, bss
  3128 (+1200 vs 6.1 = B stack 1024 + B TCB + StaticQueue_t + 16 B storage). Map: xQueueGenericSend
  0x7c0, memcpy 0x2244 (linked now — queue copy; gc'd in 6.1). task_b static → no global map line
  (expected).
### 6.2 run 1 — A's saved context + missing B output — session 26, 2026-11-20 11:47
BP task_b .c 267 (g_recv_tick line): g_send_tick 0x0, g_cnt_a 1. s_task_a_tcb.pxDummy1 0x200084b8
  (= s_task_a_stack+864): +0 PSPLIM 0x20008158 (= stack base), +4 EXC_RETURN 0xFFFFFFFD (P3 ✅),
  R4–R11 0x04040404/05/06/R7 0x20008500/08/09/10/11 (port initial fill, untouched except R7 = FP),
  frame R0 0, R1 1, R2 0x20008000, R3 0, R12 0x12121212 (fill), LR 0x215, PC 0x1e4e =
  vClearInterruptMask+8, xPSR 0x61000000. → PendSV pended inside xQueueGenericSend's critical
  section (BASEPRI 0x20 > PendSV 0xE0 masked) is taken the instant vClearInterruptMask writes
  BASEPRI 0. Free run after delete/continue: LED 10 blinks/10 s; terminal showed only "Hello",
  "IRQ 39 taken", "Scheduler start" — NO "B got" lines (terminal possibly not cleared since 6.1).
### 6.2 run 1 — Suspend timeout — session 26, 2026-11-20 11:56
Suspend after the free run → "Suspend operation timeout" (debugger could not halt the core).
  Console had shown "continue" echoed twice → possible IDE/GDB run-state mismatch. Next: Terminate,
  clear terminal, fresh Debug, no breakpoints, single continue, 10 s observe, one Suspend.
### 6.2 run 1 — B output confirmed — session 26, 2026-11-20 12:28
Fresh debug, no breakpoints, single Resume (Resume + typed "continue" = double continue → "Cannot
  execute this command while the selected thread is running"; earlier doubled continue likely caused
  the Suspend timeout). Cleared terminal: "B got 2203 dt=0" … "B got 2218 dt=0" — every line dt=0
  (B prio 2 runs in the same tick as A's send → event switch). LED 10 blinks/10 s. Earlier missing B
  lines = terminal not showing live output. Suspend → Eclipse "Scalability" preferences dialog
  (editor opened tasks.c > 5000 lines) — IDE notice, not a target error.
### 6.2 run 1 measured — session 26, 2026-11-20 12:30
Suspend halted in prvIdleTask (tasks.c 5850, pc 0x1804). g_cnt_a 2313 = g_cnt_b 2313 (no loss);
  g_send_tick = g_recv_tick = 1,165,248 (dt 0); g_assert_line 0. A's saved LR 0x215 =
  vPortExitCritical+57, PC 0x1e4e = vClearInterruptMask+8 → chain xQueueGenericSend → taskEXIT_CRITICAL
  → vPortExitCritical → vClearInterruptMask; PendSV pended under BASEPRI 0x20, taken when BASEPRI = 0.
  Loop period 1,165,248 / 2,312 = 504.0 ticks exactly (not 503): B (prio 2) prints ~17 chars (≈1.5 ms,
  baud unconfirmed) before A reads t0 → spin starts at T+1 → 1 + 3 + 500 = 504. Higher-priority run
  time stretches the lower-priority loop. GDB bt "corrupt stack" = no RTOS awareness, ignored.
### 6.2 run 2 measured — 6.2 CLOSED — session 26, 2026-11-20 14:36
.c line 104 TASK_B_PRIO 1u (Select-String confirmed); build 0 errors / 0 warnings, sizes identical to
  run 1 (FLASH 9028, RAMB 3136). BP .c 267: g_send_tick 0, g_cnt_a 1; s_task_a_tcb.pxDummy1
  0x200084f0: PSPLIM 0x20008158, EXC_RETURN 0xFFFFFFFD, R4–R11 fill (R7 0x20008538), R0 0, R1 2, R2 0,
  R3 0, R12 0x12121212, LR 0x1b5f = task_a+71, PC 0x1b5e = task_a+70, xPSR 0x01000000 → A preempted in
  its own spin loop just after xTaskGetTickCount returned (LR = PC|1); send unblocked B (equal prio)
  without a yield, next SysTick time-slices to B. Terminal: "B got 6 dt=1" … "B got 35 dt=1" — every
  line dt=1. Suspend in prvIdleTask: g_cnt_a 35 = g_cnt_b 35, g_send_tick 17,102 → period 17,102 / 34
  = 503.0 ticks exactly (B no longer runs before A reads t0). Run 1 = event switch (dt 0, period 504),
  run 2 = tick switch (dt 1, period 503). Predictions 3½/5: P1 ✅ 1; P2 ¾ (ICSR PENDSVSET right;
  exact point vClearInterruptMask); P3 ✅ 1 (0xFFFFFFFD, 8 bits written out — first fully correct
  live EXC_RETURN decode); P4 ¼ (dt 3 ✗ — with configUSE_TIME_SLICING 1 an equal-priority Ready task
  gets the CPU at the next tick, A's spin cannot hold it; PC location near xTaskGetTickCount ½);
  P5 ½ (503 right for run 2, run 1 = 504). TASK_B_PRIO restored to 2u (sha256 must equal
  CE5E825B…87CE15F). 6.2 CLOSED.
### Session 26 end — 2026-11-20 17:25
State: HEAD = origin/main = 31d7b5a ("6.2: two tasks + static queue; event switch (dt 0) vs tick
  switch (dt 1) measured"), clean at 14:42. Source = image 6.2 with TASK_B_PRIO 2u (.c sha256
  ce5e825b…87ce15f, 347 lines; .S 4a5586a2…a878e2, 150 lines; .ld unchanged; FreeRTOSConfig.h
  5e810ec2…03df2c, 84 lines; source\freertos\ 29 files V11.2.0). Flash may still hold the run-2
  image (TASK_B_PRIO 1u) → reflash the committed build before 6.3. Phase 6: 6.0, 6.1, 6.2 CLOSED;
  next 6.3 (FreeRTOS switch cost in CYCCNT vs 5.3a's 70 cycles, saved context 10 words vs 8, stack
  high-water marks vs .su). Continuation prompt for session 27 issued. Bench Map v244.
### Session 26 summary
Session 26 (2026-11-19 09:00 → 2026-11-20 17:25). Intake clean (321 headings, sources matched, .c md5
  recorded). Phase 6 approved and planned. 6.0 paper: SDK V11.2.0 checks (raw addresses → session-9
  note confirmed), D1–D7 decided — S / kernel+port files / static / remove our PendSV, SysTick, SVC /
  N (own memset/memcpy, -nostdlib kept) / SECURE_ONLY 1, TZ 0, MPU 0, FPU 1 / MAX_SYSCALL 0x20;
  5¾/10 → rework 8½/10. 6.1: kernel copied (29/29 SHA-256), include paths, edits trial-built by the
  tutor, build 0/0, first FreeRTOS task on hardware (MSP reclaim 0x2000_FFB8 → 0x2001_0000; svc LR
  0xFFFF_FFE9, 104 B frame; task_a CONTROL 0x2, BASEPRI 0, PSPLIM = stack base); 5¼/7. 6.2: two
  tasks + static queue; B prio 2 → dt 0, A stopped at vClearInterruptMask (deferred PendSV), period
  504; B prio 1 → dt 1, A stopped in its spin loop by the tick, period 503; 3½/5 — first fully
  correct live EXC_RETURN decode (0xFFFF_FFFD, bits written out). Weak points: DCRS/FPCA slips in
  6.1e, predictions skipped once / made from the old program, citation markers and old-file line
  numbers in 6.0, equal-priority time slicing. Process lessons: append + commit log blocks as
  issued; single Resume (no typed continue); clear the terminal before a run. Tutor corrections:
  D5 accepted without checking the link line; a placeholder in a runnable command; upstream line
  numbers before the SDK ones. Commits 553febc, b49d077, e1679d0, f02424f, 31d7b5a. Bench Map v228 →
  v244.
### Session 27 intake (2026-11-20 17:45)
learning_log.md 4,944 lines, LF only (0 CR), newline at EOF; 351 "###" headings, all at column 1
  (0 indented), no duplicates; "^### Session 26 summary" 1 (4928), "^### Session 26" 3 (intake 4656,
  end 4920, summary 4928) → session-26 end blocks already appended, no block file needed. Sources =
  image 6.2 line map, md5 all match: .c 347 lines CRLF 1fde6faa8ee9e8f71414ea47465b4135 (sha256
  ce5e825b…); .S 150 CRLF 80597389d9e13023d4ce6099ece1e29c (4a5586a2…); .ld 45 newlines CRLF no EOF
  newline 83f60f7ff0b472dccfacf54545d00f1c; FreeRTOSConfig.h 84 LF 7d9e1b3f81ece5b8cca051d0d1811667
  (5e810ec2…). Spot lines (grep): .c TASK_B_PRIO 104 = 2u, task_a 243, xQueueSend 252, task_b 259,
  xQueueReceive 265, main 279, CCR 317, "Scheduler start" 342, vTaskStartScheduler 343; .S SVC 34,
  PendSV 37, SysTick 38, Reset_Handler 88, bl main 115, .ltorg 117, Default_Handler 123, weak
  SysTick 127–128, SVCall 149–150. core_cm33_sdk26.6.h read in full (3,246 lines; DWT CYCCNT 1136,
  DWT_BASE 2040, EXC_RETURN 2303–2308). FreeRTOS-Kernel tag V11.2.0 (0adc196) fetched by the tutor:
  portasm.c 235/252/398/508, port.c 308/1054/1768/1818–1819, tasks.c 4725/5109/6429 = the SDK lines.
  Bench Map v244 read (current block, Phase 6 roadmap, trail, footer; older history skimmed) → v245.
  Asked: git log --oneline -3 + git status --short (owed: session-26 end blocks commit), Breakpoints
  view empty?, debug session left?, image in flash (reflash the committed 31d7b5a build before 6.3).
### 6.3 issued — session 27, 2026-11-20 17:45 (paper, lighter format; GDB only, no code change)
Image = committed 6.2 (31d7b5a, TASK_B_PRIO 2u), reflashed, no source edit. Tutor read V11.2.0:
  non-MPU PendSV portasm.c 398–466 (mrs r0,psp; tst lr,#0x10 / vstmdbeq {s16-s31}; mrs r2,psplim;
  mov r3,lr; stmdb r0!,{r2-r11}; str r0 → pxCurrentTCB top of stack; msr basepri <- 0x20 + dsb +
  isb; bl vTaskSwitchContext; msr basepri <- 0; ldmia r0!,{r2-r11}; vldmiaeq; msr psplim; msr psp;
  bx r3), vPortYield port.c 1018, SysTick_Handler 1054, vTaskSwitchContext tasks.c 5109, task
  selection tasks.c 194 / 235 + portmacrocommon.h 528–534, stack fill tasks.c 120/130/1843–1848,
  uxTaskGetStackHighWaterMark 6429 / prvTaskCheckFreeStackSpace 6364. Read-only paste owed: nm for
  PendSV_Handler, vTaskSwitchContext, vPortYield, vClearInterruptMask, pxCurrentTCB, s_task_a/b_tcb,
  s_task_a/b_stack, s_idle_tcb, s_idle_stack, uxTaskGetStackHighWaterMark; .su lines for the A, B
  and idle call chains. User composes Q1 CYCCNT method (halts H0–H4, comparable with 5.3a's 70),
  Q2 saved words per switch, Q3 what FreeRTOS adds (BASEPRI window, PSPLIM, per-task EXC_RETURN,
  which task selection), Q4 high-water method + worst case per task. Then one locked prediction
  message R1–R8. Bench Map v245.
### 6.3 run — tutor errors + console issues — session 27, 2026-11-22 22:45
Paper graded (2026-11-21/22): Q1a ✅, Q1b offset ✅ (+0x40 FType 1, +0x80 FType 0) but H2 reason
  backwards (A DOES run vPortYield before H1: queue.c 1048 inside the 964–1070 critical section ->
  PENDSVSET pended at BASEPRI 0x20, taken at vClearInterruptMask), Q1c ¾ (no tick switch-out of A in
  run 1), Q2 ✅ (72 B vs Phase 5 64 B, PSP), Q3 ¾, Q4a ✅ (pxPortInitialiseStack call = tasks.c 1997,
  not 1951), Q4b ¾, Q4c ✅ after one redo (A 140+72 = 212, B 144+72 = 216, idle 92). Tutor note:
  several paper lines read as another AI's output from partial files; user asked to compose himself.
Tutor errors: (1) GDB list used <N0>/<T> placeholders typed literally -> "bad breakpoint number",
  syntax error; fixed with $bpnum / convenience variables ($N0, $T, $U, $pcB, $pcA, $c1–$c4).
  (2) Attempt 1: set $T from *(unsigned *)&s_task_b_tcb read 0 -> x/wx 0x40 = vector slot 16
  (Default_Handler|1 = 0x1E29) -> break *0x1E29 (odd, startup_m33.S:124) -> "Target error from
  Remove break/watch", "program is no longer writable" -> Terminate. No guard on $T before break
  (tutor). Cause of the 0 read OPEN (same read via 0x20008558 gave 0x20008900 in attempt 2).
  Rule: set H2/H4 from a value checked by eye (in stack range, even, inside .text).
Console: pasted multi-line if blocks not closed by the IDE console (H4 lost in attempt 2, "end>
  > >"); while loops worked for A and B, stalled for idle; Memory Browser then all ???? (target not
  readable) -> Terminate + relaunch, idle read with one-line x/128wx. Rule: no if blocks in the
  console; check by eye, one command per line.
### 6.3 measured + graded — 6.3 CLOSED — session 27, 2026-11-22 22:45
Image 31d7b5a (TASK_B_PRIO 2u). DEMCR 0x011007F0 (TRCENA set), DWT_CTRL 0x40000001 (CYCCNTENA).
  H0 bp .c 252 + ignore 5 -> g_cnt_a 6 (all three launches). H1 bp 0x574 (A->B): pc 0x574, lr
  0xFFFFFFFD, basepri_s 0, psp_s 0x200084E0, CYCCNT 0x0738C65B; B: pxTopOfStack 0x20008900 (stack
  +868), PSPLIM 0x20008598, EXC_RETURN 0xFFFFFFFD, saved PC 0x1A0 = vPortYield port.c 1025 (dsb).
  H2 bp 0x1A0: pc 0x1A0, CYCCNT 0x0738C755 -> Δ A->B = 250 cycles; basepri_s 0, psp_s 0x2000894C
  (= base + 944 = T + 40 + 32 + 4 pad), pxCurrentTCB 0x20008558 (B). Re-run for B->A (bp .c 270 in
  B, then 0x574): H3 pxCurrentTCB 0x20008558, CYCCNT 0x07399684; A: pxTopOfStack 0x200084B8 (stack
  +864, same as attempt 1), PSPLIM 0x20008158, EXC_RETURN 0xFFFFFFFD, saved PC 0x1E4E =
  vClearInterruptMask+8 (isb). H4 bp 0x1E4E: Δ B->A = 252 cycles.
Stack scans (0xA5A5A5A5 words from the base): A 216 untouched -> 160 B used (lowest touched =
  0x200084B8 = A's saved pxTopOfStack); B 217 -> 156 B (lowest = 0x20008900 = B's saved
  pxTopOfStack); idle (x/128wx, third launch) 103 -> 100 B: +412 0x20008A38 / +416 0xFFFFFFFD (stale
  context 8 B lower), live context +420 (PSPLIM 0x20008A38, EXC_RETURN 0xFFFFFFFD, R4–R11 initial
  fill 0x04040404… with R7 0x20008C28), hw frame +460 (R0 0, … LR 0x1805, PC 0x1806, xPSR 0x61000000),
  top word +508 still 0xA5 (never written, counted as used by a from-base scan).
Findings: (1) switch cost 250/252 ≈ 3.6 × 5.3a's 70 — the extra ≈ 180 cycles are the -O0 C call
  vTaskSwitchContext (0xC4 B) + BASEPRI raise/clear with dsb/isb; asm saves only 2 more words (72 vs
  64 B). (2) B's PendSV taken after the ICSR store, before dsb (PC 0x1A0); A's after dsb, before isb
  (0x1E4E) — two take points for a pended PendSV. (3) deepest stack point = the switch-out instant
  (saved pxTopOfStack), not the deepest .su chain. (4) .su + 72 is not a safe bound: idle 100 > 92
  (alignment pad up to 4 B + top-word slack). (5) PSPLIM reads back 8-aligned: B 0x20008598 and idle
  0x20008A38 = base − 4 (bases 0x…9C / 0x…3C not 8-aligned; TCB 0x44), A 0x20008158 = base; the limit
  sits on the last word of the task's own TCB — DDI0553 D1.2.218 p.1814: LIMIT bits [31:3], bits [2:0] RES0.
Predictions 5½/8: R1 ✅ (lr 0xFFFFFFFD, basepri 0); R2 ✅ (0xFFFFFFFD, vPortYield); R3 ½ (134 vs 250,
  direction right); R4 ½ (134 vs 252; vClearInterruptMask ✅); R5 ✅ (basepri 0, base + 944 — value
  exact, reasoning missed the 4 B pad); R6 ✗ (204 vs 160); R7 ½ (152 vs 156, the pad); R8 ✅ (100).
  Margins free: A 864 / 1024, B 868 / 1024, idle 412 / 512. Open: &s_task_b_tcb read 0 (attempt 1).
### Phase 6 self-test graded — session 27, 2026-11-23 11:40: 2.45/3
Q1 0.93: a 0.8 (word order, writers, PC 0x1A0, RETPSR.SPREALIGN at 0x20008944 + RPBVF p.109 ✅; B's
  R4–R12 given as port fill values but not measured; port.c fill lines cited 641–663 — real 1640–1671,
  portPRELOAD_REGISTERS 1 at port.c 372); b 1 (bits 0–7 named, ES 1 Secure, DCRS 1 default rules, S 1
  Secure stack — Phase 5 weak point 1 fixed); c 1 (0xFFFFFFED, 26 + 26 words, T 0x20008878, PC +0x80).
Q2 0.85: a 0.7 (flow, skipped vstmdbeq / vldmiaeq, BASEPRI 0x20 -> 0, 0x200084B8 / 0x20008900 /
  0x20008928 / 0x2000894C ✅; symbolic "Task A PSPLIM" = 0x20008158 and "&pxCurrentTCB" = 0x2000800C;
  lr clobbered by bl -> EXC_RETURN carried in r3 not stated); b 1 (SysTick masked, IRQ 39 not; MSP;
  0xFFFFFFF1).
Q3 0.67: a 0.5 (+412 … +488 + stale/live + proof read x/1wx 0x200089F8 ✅; +492 … +508 mislabelled:
  dump +492 0x12121212, +496 0, +500 r7 0x07070707, +504 lr 0x115 (portTASK_RETURN_ADDRESS, nm check
  owed), +508 0xA5 = the only never-written word; task entry SP 0x20008C38); b 0.6 (xPSR decode ✅, 8 B
  = 4 B callee + 4 B pad ✅, sum muddled; clean: 4 + 16 + 4 + 4 + 32 + 40 = 100); c 0.9 (0x20008A38
  legal, last word of s_idle_tcb, UsageFault STKOF CFSR bit 20, slot 6, SHCSR bit 18 ✅; port stores
  0x20008A3C, hardware drops bits [2:0]; tasks.c 1997 not 1951). Tutor note: paste again carried
  another tool's marks. Tutor error: grading message cited port.c 1618 for the "offset" word — the
  compiled branch is 1640 (portPRELOAD_REGISTERS 1); corrected in the Field Guide.
### Field Guide Phase 6 — PHASE 6 CLOSED — session 27, 2026-11-23 12:05
Field Guide (doc 8724fa96, rev 53 -> 64) heading -> "M33 Field Guide: Phases 0–6 in Plain Words", intro
  "Phase 6 (sessions 1–27)". New sections after "Breaking into a switch on purpose": FreeRTOS on our
  own startup (6.0–6.1: D1–D7 table, port owns slots 11/14/15, first-task start table); Two tasks and a
  queue (6.2: event vs tick switch table, 504 vs 503, PendSV taken at vClearInterruptMask); Inside the
  FreeRTOS switch (6.3: PendSV 8 steps with H1/H2 values, ours vs FreeRTOS table, 70 vs 250/252, two
  take points, method); Stack use and PSPLIM (6.3: used/free table, idle stack top-down table, .su + 72
  not a bound, PSPLIM bits [31:3]). Lessons: Phase 6 additions (7) + self-test 2.45/3 line. Quick
  reference: Phase 6 numbers (14 rows). Still open: Phase 6 open items (FP path unmeasured,
  &s_task_b_tcb read 0, 180-cycle split, idle live-context read, MIT LICENSE).
PHASE 6 CLOSED (6.0 5¾ -> rework 8½/10, 6.1 5¼/7, 6.2 3½/5, 6.3 5½/8, self-test 2.45/3; 6.4
  skipped). Board: image 6.2 (31d7b5a) in flash, no breakpoints. Bench Map v249.
### Phase 6 self-test issued — session 27, 2026-11-23 11:10 (paper, open-book, 3 Qs)
Decision (user, 11:02): 6.4 FP task SKIPPED (optional; FType 0 path of PendSV not run on hardware);
  Phase 6 wraps with self-test + Field Guide P6. All data from 6.3 (image 31d7b5a) + portasm.c
  398–466. Q1 B's saved context (attempt 1 H1, T 0x20008900, psp_s at H2 0x2000894C): a word table
  T … 0x20008948 (address, register, value if measured, writer: stmdb or hardware) + the xPSR bit that
  explains the +4 + rule cited; b EXC_RETURN 0xFFFFFFFD bits 0–7 name + meaning (weak point 1 from
  Phase 5); c NEW: B with one FP instruction before blocking — EXC_RETURN, words by hardware / by
  PendSV, new T, saved-PC offset. Q2 PendSV A→B walk from psp_s 0x200084E0, lr 0xFFFFFFFD: r0–r3,
  PSP, PSPLIM, BASEPRI after each instruction (skipped ones named) to psp after bx r3; b BASEPRI 0x20
  window: SysTick / IRQ 39 preempt?, stack + EXC_RETURN if IRQ 39 does. Q3 idle dump (third launch):
  a label +412 … +508 (register, writer, stale / live) + one GDB read that proves which context is
  live; b decode xPSR 0x61000000, explain the stale pair 8 B lower from .su + SPREALIGN, sum to 100 B;
  c PSPLIM 0x20008A38: lowest legal PSP, whose word is at 0x20008A38, exception + CFSR bit + handler
  if PSP goes lower. Rules: every value sourced, field names + meanings, no symbolic values.
  Appended late (after PHASE 6 CLOSED): the block file was never downloaded.
### Session 27 end (2026-11-23 12:35)
Session ended at the user's request (fresh session next with a continuation prompt). State: image 6.2
  (31d7b5a, TASK_B_PRIO 2u) in flash; last launch (2026-11-22 22:40) ended halted at .c 252 after
  x/128wx — debug session state to confirm at intake. Log 358 headings before these blocks, LF only,
  HEAD = origin/main = 679b9b6. PHASE 6 CLOSED; 6.4 skipped. Field Guide doc 8724fa96 rev 64 (Phases
  0–6; card title still "Phases 0–2" — rename on claude.ai). Bench Map v250. Next: session-28 intake,
  then the user's choice — packaging early (READMEs, drill bank, resume bullets, MIT LICENSE,
  workspace_loc paths) or Phase 6 open items (6.4 FP task, &s_task_b_tcb read 0, 180-cycle split).
  Continuation prompt: continuation_prompt_session28.txt.
### Session 27 summary (2026-11-20 17:37 → 2026-11-23 12:35)
Intake: log 351 headings, sources matched; tutor read core_cm33 header in full, fetched FreeRTOS-Kernel
  V11.2.0 (lines = SDK copy). 6.3 (5½/8): paper Q1–Q4 with redos (H2 reason backwards; Q4c chains A 212
  / B 216 / idle 92 B); run with tutor errors (literal placeholders, unchecked read -> bp at 0x1E29 ->
  target error) and console issues (if block lost H4, while loop stalled); measured switch 250 / 252
  cycles vs 70, stack used A 160 / B 156 / idle 100 B, PSPLIM 8-aligned (D1.2.218 p.1814, found by
  user). 6.4 skipped. Phase 6 self-test 2.45/3 (EXC_RETURN meanings fixed; symbolic values, unread
  memory labels, stale line citations). Field Guide Phases 0–6 (tutor corrected its port.c 1618 ->
  1640). Paper and self-test answers twice carried another tool's marks (flagged). Self-test-issued
  block appended late by heredoc (file never downloaded). PHASE 6 CLOSED. Commits ae65605 … 679b9b6.
  Bench Map v244 -> v250.

### Session 28 intake (2026-11-23 12:40)
learning_log.md 5,084 lines, LF only (0 CR), newline at EOF; 360 "###" headings, all at column 1
  (0 indented), no duplicates; "^### Session 27 summary" 1 (last block), "^### 6.3" 3, late "Phase 6
  self-test issued" block once (after Field Guide Phase 6, on purpose) -> session-27 end blocks
  already appended, no block file needed. Sources = image 6.2 line map, md5 all match: .c 347 CRLF
  1fde6faa8ee9e8f71414ea47465b4135; .S 150 CRLF 80597389d9e13023d4ce6099ece1e29c; .ld 45 newlines
  CRLF no EOF newline 83f60f7ff0b472dccfacf54545d00f1c; FreeRTOSConfig.h 84 LF
  7d9e1b3f81ece5b8cca051d0d1811667. Bench Map v250 read -> v251 (Phase 6 chip "plan proposed" ->
  "done · self-test 2.45/3"). Asked: git log --oneline -5 + git status --short, Breakpoints view,
  leftover debug session, image in flash, wk-3 choice (packaging vs Phase 6 open items).
### Packaging chosen — session 28, 2026-11-23 12:45
Intake answers: HEAD = origin/main = e034011 "log: session 27 end + summary", git status clean;
  Breakpoints view empty; terminated sessions removed. Image in flash not confirmed (needed at P.7).
User choice: (a) packaging early (wk 3). Repo check (tutor, public clone at e034011): README 47 lines
  covers Phases 1-4.1, Build section stale (says image ends in MemManage; flash runs FreeRTOS 6.2);
  .cproject 113-114 already ${workspace_loc:/${ProjName}/source/freertos/...} -> item CLOSED;
  source/freertos/ has no LICENSE (MIT in every header; V11.2.0 LICENSE.md fetched, sha256
  508a77d2...). Phase-end commits: 6375ed1 (4.3), 2a202a9 (5.3a), 31d7b5a (6.2); Phases 0-4.1 only
  in root 4b89487. Plan proposed: P.1 decisions -> P.2 top README + licences + tags (24 Nov) -> P.3
  Phase 5/6 write-ups (25-27) -> P.4 Phases 0-4 (28-29) -> P.5 drill bank 30-40 Qs (30 Nov-2 Dec)
  -> P.6 resume/LinkedIn (3 Dec) -> P.7 fresh-clone build (4 Dec) -> 5 Dec buffer. Asked PD1-PD5.
  Log repair (13:45): these two blocks were missing at the first count (362 vs 364); heredoc paste
  did not create the scratch file twice -> sent as a download, inserted before "P.1 decided".
### P.1 decided — session 28, 2026-11-23 12:50
PD1 = B: short top README (results table + links) + docs/phase-0-1.md ... docs/phase-6.md (tutor
  recommendation). PD2 = MIT for own code (user: "your suggestion"; tutor suggested MIT, same as the
  kernel); source/freertos/LICENSE.md added regardless. PD3 = annotated tags phase-4 6375ed1,
  phase-5 2a202a9, phase-6 31d7b5a (Phases 0-3 untagged: inside root 4b89487). PD4 = R:
  docs/interview_drills.md in the public repo, answers folded in <details> (tutor recommendation,
  user asked; can change before P.5). PD5 = yes: resume + LinkedIn experience text attached at P.6.
### P.2 installed — session 28, 2026-11-23 13:08
Files (tutor-drafted): README.md 70 lines sha256 13911601f83b17cbb9b2169033ffa293615e46565003020b14f61514a629b488
  (Phases 1-6 table, layout incl. FreeRTOSConfig.h + source/freertos/, Build and run: 0/0, FLASH
  9028 B, RAMB 3136 B, VCOM Hello / IRQ 39 taken / Scheduler start / "B got N dt=0" every 504 ticks,
  tag table, licence section; docs links deferred to P.4); LICENSE 24 lines sha256
  2f590322b29fcc9318a90afa2b54ac0b58d282b0a447c8664ad66a713a6108e2 (MIT, Copyright (c) 2026
  Mohammed Hafiz, note excluding source/freertos/); source/freertos/LICENSE.md 19 lines sha256
  508a77d2e7b51d98adeed32648ad124b7b30241a8e70b2e72c99f92d8e5874d1 (= FreeRTOS-Kernel tag V11.2.0
  0adc196 LICENSE.md, MIT, no copyright line; per-file headers carry the Amazon notice). Tutor
  correction before issue: first draft said "one B line per second" — loop period is 504 ticks.
Install (user, 13:08): first ls "No such file" (files not yet downloaded; heredocs offered), then
  ls found all three in Documents -> cp; sha256 3/3 match, wc 70/24/19, git status " M README.md",
  "?? LICENSE", "?? source/freertos/LICENSE.md"; git diff README.md reviewed (LF->CRLF warning
  harmless).
### P.2 closed — session 28, 2026-11-23 13:57
Commits pushed: 305b2a5 "P.2: README Phases 1-6 + tags table, MIT LICENSE, FreeRTOS V11.2.0
  LICENSE.md" (3 files, +82 / -16) and e33f7d7 "log: session 28 intake, packaging chosen, P.1
  decisions, P.2"; HEAD = origin/main = e33f7d7. Annotated tags pushed and confirmed on GitHub
  (tutor git ls-remote): phase-4 -> 6375ed1, phase-5 -> 2a202a9, phase-6 -> 31d7b5a.
Log repair: first count 362 vs 364 — Session 28 intake + Packaging chosen not appended. Two heredoc
  pastes into Git Bash created no file (ls: No such file; sed 'r' with a missing file inserts
  nothing, silently). Blocks sent as a download s28_missing.md (23 lines, sha256 5d9e1757...),
  checked, inserted after line 5085 -> 364 headings, order 5086 / 5096 / 5109 / 5116, 0 CR, EOF
  newline restored (it had been lost when the P.1/P.2 blocks were pasted). Tutor slip: expected
  lines 5097/5110/5117 (intake block counted 11 lines, it is 10).
Process rule (new): tutor sends block files as downloads; user checks ls + sha256sum before cat/sed.
  Pasting blocks from the chat into a text editor stays fine.
### P.3 installed — session 28, 2026-11-23 15:39
Files (tutor-drafted from log blocks 4031-4630 and 4675-5049): docs/phase-6.md 117 lines sha256
  86e034aa6e3544f52933631daa85b1a8d044fb0834c6b960a2ccf57768c506e8 (D1-D7 table; first task: MSP
  0x2000_FFB8 -> 0x2001_0000, svc LR 0xFFFF_FFE9 / 104 B, CONTROL_S 0x2, BASEPRI 0, PSPLIM = base;
  event vs tick switch dt 0 / 504 vs dt 1 / 503, A preempted at vClearInterruptMask+8 vs task_a+70;
  switch 70 vs 250/252 cycles, 8 vs 10 saved words, 64 vs 72 B, BASEPRI window, two PendSV take
  points 0x1A0 / 0x1E4E; stack A 160 / B 156 / idle 100 B, .su + 72 not a bound, PSPLIM [2:0] RES0
  -> limit on the TCB's last word, one-word-overflow claim marked inference (IKDPG); open items;
  reproduce addresses). docs/phase-5.md 94 lines sha256
  7cd519c3ba8c352e0d787f8c0ca207575bf5917214888e47cc7a22af878251b0 (design table; 16-instruction
  PendSV listing from tag phase-5 .S 127; first start 0xFFFF_FFE9, main's 26-word MSP frame never
  popped, RA = isb, LSPACT 1 / FPCAR 0x2000_FFA8 left; time slicing: tail-chain, SPREALIGN A 1 / B 0,
  saved PSPs 0x8FB8 / 0x9FB8, 70 cycles, slice 4,800,954; 5.3b nesting proof + double switch; open
  items). Installed by user: ls OK, sha256 2/2, wc 117/94, git status "?? docs/". README docs links
  deferred to P.4.
### P.3 closed — session 28, 2026-11-24 11:16
Commits pushed: 7c62840 "P.3: docs/phase-6.md (FreeRTOS port) + docs/phase-5.md (own switcher)
  write-ups" and e0f8e3d "log: P.2 closed, P.3 installed"; HEAD = origin/main = e0f8e3d, status
  clean. Tutor pull: 366 headings, docs hashes 86e034aa... / 7cd519c3... on GitHub. Theory question
  (11:12): Phase 5 vs 6 — same M33 switch mechanism (PendSV lowest, PSP per task, hardware frame +
  software R4-R11, tail-chain from SysTick, own startup/.ld); FreeRTOS adds priority-based
  selection, blocking (delay, queue), idle task, BASEPRI 0x20 critical sections, per-task PSPLIM +
  EXC_RETURN (FP-capable), svc start with MSP reclaim — cost 250/252 vs 70 cycles, 72 vs 64 B.
### P.4 file 1 — session 28, 2026-11-24 11:45
docs/phase-0-1.md 106 lines sha256 230e968a2226d6735c386e1fa39949b24121fe380a697e5f8fc95e65332656b4
  (tutor-drafted from log lines 1-953: Phase 0 facts; 1a 0-byte image / 80 B / word1 0x49 / ROM BLX
  LR 0x1302_D94D / Secure privileged MSP; 1b-1c orphans in flash, g_zero 0xE before zeroing, NOCP
  CFSR 0x0008_0000 + FORCED, CPACR fix 3.0f, INVSTATE 26 vs 8 words; 1d ROM-handed 0x7FF, gated
  PORT error vs GPIO silent 0, IBE vs MUX, action registers, 15 cycles/iteration, 48 MHz; 1e six
  gates, BAUD 0x0F00_001A 115,384.6, CTRL 0x0008_0000, TDRE vs TC, &/== bug; lessons; self-tests
  2/5, 3.75/5). Tutor fix before issue: a '|' inside a table cell would have split the row.
Plan change: P.4 docs installed one by one, committed together with the README links at the end
  of P.4 (no dead links on GitHub); log blocks committed as they come.
### P.4 file 2 — session 28, 2026-11-24 12:05
docs/phase-2.md 100 lines sha256 62ed15ada7519fc4e7f864b71531a1c3824061045ed8b43e5481fba903d94d84
  (tutor-drafted from log blocks 2.1-2.6b + Phase 2 self-test, lines 988-1981: registers at main;
  IPR 0xFF -> 0xE0, L << 5; SysTick polled 48,005 / interrupt xPSR 0x0900_000F, ICSR 0x80F, LR
  0xFFFF_FFE9, 26 words, LSPACT 1, RETPSR 0x0910_0000; IRQ 39 pending-disabled ICSR 0x0040_0000 vs
  enabled 0x0837, ISPR -> IABR; level 0 preempts (ISRPREEMPT 1, 0xFF88 -> 0xFF68, 0xFFFF_FFF1) vs
  level 5 waits (ISRPREEMPT 0); debugger executes the breakpointed instruction (0x116 vs 0x114);
  C pend lands after dsb, before isb (0x226); tail-chain 23 < 32 = 21 + 17 - 6; core_cm33.h
  mapping; self-test 3.3/5).
### P.4 file 3 — session 28, 2026-11-24 12:20
docs/phase-3.md 70 lines sha256 96af65a3825c60bb52ed8e8aa80f6e527d4f2c35016bf1ade1cdac412eeddae7
  (tutor-drafted from log blocks 3.0 - Phase 3 closed, lines 2042-3460: alarm-panel table at main
  (CCR 0x201, SHCSR/CFSR/HFSR 0, MMFAR = BFAR 0x2000_FFFC); vector catch DEMCR 0x011007F0 (3.1e);
  fault table 3.1a udiv -> 0 / 3.1b HardFault FORCED CFSR 0x0200_0000 / 3.1c-d UsageFault SHCSR
  0x0004_0008 / 3.2a 0x0012_3456 / 3.2b CFSR 0x0100_0000 / 3.3 STKOF 0x0010_0000, SP = limit ->
  HardFault no lockup / 3.4 BusFault 0x8200 BFAR 0x500B_4030 / 3.5 MemManage 0x82 MMFAR
  0x2000_8040; MPU words RBAR 0x2000_8045 RLAR 0x2000_8041 MAIR0 0x44 CTRL 5, MPU_TYPE 0x800;
  findings; TRM/RM discrepancies; self-test 2.55/5 + GDB check). Log 369 headings at 11:36 (user).
### P.4 files 4-5 — session 28, 2026-11-24 12:35
docs/phase-4.md 96 lines sha256 571239714014406f21c34b4ff2a75505ad4b14893e5867602ec911dcda70bd6d
  (tutor-drafted from log blocks 4.0 - Phase 4 closed, lines 3455-3930: banked state at main
  CONTROL_S 0 / MSP_S 0x2000_FFF0 / PSP 0 / xPSR 0x6900_0000 / SHPR2 0; Thread on PSP 0x2000_B000 ->
  frame 0x2000_AF98, handler on MSP, EXC_RETURN 0xFFFF_FFED; unprivileged fetch fault CFSR 0x11
  IACCVIOL + MSTKERR, no frame word written, PSP moved, CONTROL_S 0x1 in handler; SVC_Handler
  listing from tag phase-4 .c 180; CONTROL_S 0xF -> 0x1 -> 0x0 -> 0xE; IPSR 11, SHCSR 0x0007_0080,
  RA 0x388; self-test 1.8/3). README.md 71 lines sha256
  9145efd9065d53c50313eff013a04918f106baf3ff3298758f07ed535b7d7e47 (sent as README_p4.md): Write-up
  column on all 7 phase rows + docs/phase-*.md layout line. P.4 docs + README committed together.
### P.4 installed — session 28, 2026-11-24 11:49
User check: sha256 5/5 match (README 9145efd9..., phase-0-1 230e968a..., phase-2 62ed15ad...,
  phase-3 96af65a3..., phase-4 57123971...), wc 71/106/100/70/96, git status M README.md + M
  learning_log.md + 4 x ?? docs/phase-*.md, log 371 headings. git diff --stat README.md 10+ / 9-.
Tutor slips in the 12:35 message: expected 9+ / 8- (header + separator + 7 rows = 9 changed lines,
  + 1 layout line = 10+ / 9-); README row of the expected-hash table carried a garbled
  self-correction ("9145efd9...dcda70bd6d? no:") — the right value 9145efd9...5b7d7e47 was in the
  same cell and matched.
### P.4 closed — session 28, 2026-11-24 12:00
Commits pushed: ef6b47c "log: P.3 closed, P.4 files 1-2", eb208b2 "P.4: docs/phase-0-1..phase-4
  write-ups + README Write-up links", f2212b3 "log: P.4 files 3-5"; HEAD = origin/main = f2212b3.
Tutor pull + link check: 371 headings; README + 7 docs hashes match; all relative links resolve
  (README -> docs/phase-0-1, -2, -3, -4, -5, -6, LICENSE, source/freertos/LICENSE.md,
  learning_log.md; Next: chain 0-1 -> 2 -> 3 -> 4 -> 5 -> 6). Tag deep links checked at drafting
  (phase-5 startup_m33.S L127, phase-4 .c L180). P.4 done ~4 days ahead of the 28-29 Nov target.
### P.5 issued — session 28, 2026-11-24 13:10
docs/interview_drills.md 404 lines sha256 7769e3208be21d9540b02d84c244431a852524239bfdfb47f1938bfacc993b58
  (tutor-drafted from the log and docs/phase-*.md): 36 questions, groups A boot/memory, B exceptions,
  C faults, D modes/privilege/SVC, E context switch, F FreeRTOS on the M33 (6 each); answers folded
  in <details> with measured values + log step; "Plain words" one-liner per answer for a
  non-firmware interviewer (user request 12:03); star on self-test weak points B2 EXC_RETURN, B4
  ICSR words, B6 SPREALIGN, D2 CONTROL entry/return, F4 PSPLIM; E6 FP cost marked derived (6.4 not
  run). PD4 = R confirmed (public repo, answers folded). README.md 72 lines sha256
  22a1384cf973cd39704d24a474d5c547c7f6deb1d05eb0d6d4e16c7bc65e6a77 (sent as README_p5.md): layout
  line for the drill bank.
### Phase 7/8 re-plan + 7.0 issued — session 28, 2026-11-24 17:30
User question (17:10): companies ask for CAN and Modbus; nothing to show at this depth. Tutor:
  prior Modbus (ESP32, Pico 2W, MCXN236 capstone) and capstone CAN exist but lack inside-out
  evidence. Board: FlexCAN with FD (RM ch. 52 p.1962); CAN1 on P4_16 TXD / P4_15 RXD -> TJA1057
  (U11) -> J13 (2 CANH, 4 CANL, 3 GND, 1 P5V0; UM12041 2.4 Tables 13-14); R25/R67 series 0 ohm.
Decisions (user = tutor recommendations): QD1 Modbus first, CAN second; QD2 Modbus on the Phase 6
  FreeRTOS image; QD3 CAN 2nd node = BeaglePlay (MCAN0 + MCP2562 SocketCAN, validated Jul 2026),
  loopback first; QD4 BeaglePlay bootable, jumpers + 120 ohm on hand. Plan: Phase 7 Modbus RTU
  25-27 Nov, Phase 8 CAN 28 Nov-2 Dec, P.6 resume 3 Dec, P.7 + docs/phase-7/8 + drill groups G/H
  4 Dec, buffer 5 Dec.
7.0 issued (paper, lighter format): D1 LPUART4 -> VCOM COM3 (TTL, no RS-485); D2 19200 8E1 (M 1,
  PE 1, PT 0); D3 idle-line end of frame IDLECFG 010 + ILT 1 + ILIE, STAT.IDLE bit 20; D4 RX ISR ->
  xQueueSendFromISR -> Modbus task, polled TX; D5 slave 1, holding regs 0-7 (0 g_cnt_a, 1 LED,
  2/3 tick, 4-7 scratch); D6 FC 03/06/16, exceptions 01/02/03, bad CRC / other address -> no reply;
  D7 all UART prints + IRQ 39 test pend removed, task_b -> Modbus task; D8 Python pymodbus master +
  raw mode. Q1 IRQ 39 priority vs MAX_SYSCALL; Q2 char time / t3.5 vs IDLECFG; Q3 BAUD word;
  Q4 replies for 01 03 00 04 00 02 and 01 03 00 08 00 01. Owed: Modbus specs (App. Protocol
  V1.1b3, Serial Line V1.02) attached; Python on Windows? RM fields opened (pdftotext p.1872-1888):
  CTRL RIE 21, ILIE 20, TE 19, RE 18, IDLECFG 10:8 (010 = 4), LOOPS 7, RSRC 5, M 4, ILT 2, PE 1,
  PT 0; STAT TDRE 23, TC 22, RDRF 21, IDLE 20 (W1C), OR 19, NF 18, FE 17, PF 16.
### Session 28 end (2026-11-24 18:22)
Session ended at the user's request (length); continuation in a new chat (session 29) with
  continuation_prompt_session29.txt. GitHub (tutor pull 18:25): HEAD = origin/main = 190ef93 "log:
  P.4 installed + closed, P.5 issued" (on 7497c74 P.5 code); 374 headings pushed, no EOF newline
  (restored in the session-29 file). Tags phase-4/5/6 on GitHub. Sources unchanged since session 26
  (image 6.2, 31d7b5a in flash, not reflashed in session 28; no board use). P.5 install: sha256 on
  GitHub match (docs/interview_drills.md 7769e320..., README 22a1384c...). 7.0 answers Q1-Q4 owed.
TUTOR CORRECTION (timestamps): the "P.4 file 1/2/3/4-5" block times 11:45 / 12:05 / 12:20 / 12:35
  were estimated ahead of the real clock; the files were issued between 11:23 and 11:43 (user
  messages 11:23, 11:30, 11:38, 11:43) — that is why "P.4 installed 11:49" sorts before "P.4 files
  4-5 12:35". From session 29 every block time = the timestamp of the message it answers.
### Session 28 summary (2026-11-23 12:36 -> 2026-11-24 18:22)
Intake: log 360 headings, all sources matched (md5), git e034011 clean, Breakpoints view empty;
  Bench Map v250 -> v251 (Phase 6 chip fixed). User chose (a) packaging early. P.1 decisions: PD1 B
  (top README + docs/phase-*.md), PD2 MIT, PD3 tags, PD4 R (drill bank in repo, folded), PD5 resume
  text at P.6. P.2: README Phases 1-6 + tag table, LICENSE (MIT), source/freertos/LICENSE.md (V11.2.0)
  -> 305b2a5; tags phase-4 6375ed1, phase-5 2a202a9, phase-6 31d7b5a pushed. Log repair: two blocks
  missing (362 vs 364), two heredoc pastes created no file -> blocks as a download + sed '5085r'.
  P.3: docs/phase-6.md, phase-5.md -> 7c62840. Theory: Phase 5 vs 6 (same M33 mechanism; FreeRTOS
  adds priorities, blocking, queues, BASEPRI, PSPLIM, MSP reclaim). P.4: docs/phase-0-1, -2, -3, -4 +
  README Write-up column -> eb208b2; tutor link check (all relative links resolve). P.5:
  docs/interview_drills.md (36 Qs, groups A-F, folded answers, "Plain words" one-liners per user
  request, stars on self-test weak points) -> 7497c74. Re-plan: Phase 7 Modbus RTU slave (on the
  FreeRTOS image, VCOM), Phase 8 CAN (FlexCAN CAN1 -> TJA1057 -> J13 -> BeaglePlay); P.6/P.7 moved to
  3-4 Dec. 7.0 paper issued (D1-D8, Q1-Q4). Tutor slips: README diff count 9/8 vs 10/9; garbled
  hash cell; expected line numbers off by one; estimated block times (corrected above). Commits:
  305b2a5, e33f7d7, 7c62840, e0f8e3d, ef6b47c, eb208b2, f2212b3, d8fba55, 7497c74, 190ef93.
  Bench Map v250 -> v264.
### Session 29 intake (2026-11-25 10:55)
learning_log.md attached = the session-28 file: 5,276 lines, LF only (0 CR), newline at EOF, sha256
  8be411c8187d62f91e0cb3ea091fe0ff18820832d226e601c64f6e14b63fa63c, md5 6cf4260cce9e911977d675413459c9b7;
  377 "###" headings, all at column 1 (0 indented), no duplicates; "^### P." 12 (P.1 decided ...
  P.5 issued); "^### Session 28" 3 (intake 5086, end 5249, summary 5260 = last block, once). P.4
  heading times out of order (installed 11:49 after files 4-5 12:35) = the logged session-28
  timestamp correction, not a defect.
Sources unchanged since session 26 (md5): .c 347 lines CRLF 1fde6faa8ee9e8f71414ea47465b4135,
  .S 150 CRLF 80597389d9e13023d4ce6099ece1e29c, .ld 45 newlines CRLF no EOF newline
  83f60f7ff0b472dccfacf54545d00f1c, FreeRTOSConfig.h 84 LF 7d9e1b3f81ece5b8cca051d0d1811667.
GitHub (tutor clone 10:55): HEAD = c20dafe "log: session 28 end + summary" (user, 10:44) on
  190ef93; learning_log.md 377 headings, sha256 8be411c8... = the attachment; repo .c/.S/.ld =
  attachments after CRLF -> LF; FreeRTOSConfig.h identical; tags phase-4, phase-5, phase-6.
Modbus specs attached: MODBUS Application Protocol Specification V1.1b3 (50 pages), MODBUS over
  Serial Line Specification and Implementation Guide V1.02 (44 pages, Dec 20 2006).
Bench Map v264 -> v265 (intake). Asked: git status --short, Breakpoints view empty, debug session
  left, python --version on Windows. Next: 7.0 Q1-Q4 answers.
### Python master environment — session 29, 2026-11-25 12:19
Intake commit pushed: 64a8899 "log: session 29 intake" (c20dafe..64a8899), log 378 headings.
  Breakpoints view empty, no debug session left (user, 11:06).
Python on Windows (PowerShell, 11:28): no py launcher; where.exe python -> C:\Espressif\tools\
  python\python.exe (ESP-IDF's native Windows build, 3.11.15) first, then the WindowsApps store
  stub. TUTOR CORRECTION: at 11:06 the tutor guessed "MSYS2/MinGW Python" from 3.11.15 — wrong;
  it is ESP-IDF's own native Windows Python (esptool uses pyserial on COM ports from it).
Venv (12:19): C:\Users\LENOVO\Documents\modbus_venv (python -m venv; ESP-IDF Python left
  untouched), called as modbus_venv\Scripts\python.exe (no activation script needed). Installed
  pymodbus 3.16.2 (BSD-3-Clause), pyserial 3.5. The tutor's master script targets pymodbus 3.16.2.
Next: 7.0 Q1-Q4 answers.
### 7.0 answers graded — session 29, 2026-11-25 14:39: 3/4
Q1 3/4: smallest IPR9 PRI_N3 byte (0xE000E427) = 0x20 (level 1; 3 bits, L << 5) correct with reason
  (BASEPRI 0x20 masks values >= 0x20, lower number = more urgent). Missed: the concrete level-0
  outcome in OUR build — xQueueSendFromISR (queue.c 1189 portASSERT_IF_INTERRUPT_PRIORITY_INVALID ->
  portmacrocommon.h 384 vPortValidateInterruptPriority) fails configASSERT(ucCurrentPriority >=
  ucMaxSysCallPriority) at port.c 2132 (0x00 < 0x20) -> FreeRTOSConfig.h 73-81: cpsid i,
  g_assert_line = 2132, park. IPR9 was never written (0 measured 2.5b-1), so the Phase 7 code must
  write it. port.c 2132 not cited although named in the question.
Q2 3/4: 11 bits (1 start, 8 data, 1 parity, 1 stop; Serial Line V1.02 p.12 §2.5.1), 572.92 us,
  t3.5 = 2.0052 ms (p.13 §2.5.1.1; timers "strictly respected" at <= 19200, fixed 1.750 ms only
  above 19200, p.13), IDLECFG 010 = 4 chars x 11 = 44 bit times = 2.2917 ms vs 38.5 = 2.0052 ms,
  +0.2865 ms — all values right. Source for IDLECFG wrong: log 1e.4c-2 composed IDLECFG 000
  (receiver off) and 1e.4d is the one-byte 'a' test; right sources RM p.1884 (IDLECFG 010b = 4) and
  RM p.1851 (full character time = start + data mode + stop bits, 9 to 13 bit times; M 1 = 9-bit
  data incl. parity -> 11).
Q3 1: SBR 156 (0x9C; 48e6 / (16 x 19200) = 156.25), actual 19,230.77 baud, +0.16 %, BAUD
  0x0F00_009C (OSR 01111b at 28:24, SBR 12:0); formula log 1e.4c-1 / line 606 (RM 50.5.5.6
  p.1871); within "better than 1 % in transmission ... 2 % in reception" (Serial Line p.20).
Q4 1/2: 01 03 00 04 00 02 -> 01 03 04 12 34 00 00 correct (App. Protocol V1.1b3 p.15 response,
  p.5 big-endian). 01 03 00 08 00 01 -> answered a normal reply "01 03 02 <Reg8_Hi> <Reg8_Lo>"
  (symbolic) — wrong: D5 has holding registers 0-7 only, so register 8 does not exist ->
  exception response 01 83 02 (p.15 "Error code 0x83, Exception code 01 or 02 or 03 or 04";
  p.16 state diagram "Starting Address + Quantity of Registers == OK" NO -> ExceptionCode = 02;
  p.48 02 ILLEGAL DATA ADDRESS).
Form: the answers again carried another tool's formatting (LaTeX $...$, stray "**", "Source:*",
  "not given in the prompt") — flagged once (session-27 weak point 6); graded as submitted.
Tutor checks (opened with pdftotext): port.c V11.2.0 2095-2133 (2132 = the assert), queue.c 1189,
  portmacrocommon.h 384; Serial Line p.12, p.13, p.20; App. Protocol p.5, p.15, p.16, p.48;
  RM p.1851, p.1884 (IDLECFG), p.1885 (ILT), p.1854 (REIR[IDTIME] = idle in bits since the last
  stop bit, replaces ILT/IDLECFG — not used), p.1871 (SBR).
Design additions proposed (D9-D12, answer owed): D9 IPR9 PRI_N3 = 0x20; D10 one 256-byte RX
  buffer, ISR drops bytes while the task owns a frame; ISR clears OR/FE/PF (W1C) and marks the
  frame bad; D11 broadcast address 0: FC 06/16 executed, no reply; D12 write to RO register
  (0, 2, 3) -> exception 02; FC 03 quantity 1-125 and FC 16 quantity 1-123 else exception 03.
  Gap stated: t1.5 (859 us) inter-character timeout not detected (IDLE needs 4 chars) — a
  frame with a 1.5-3.5 char gap is caught only by the CRC.
### 7.1 issued — session 29, 2026-11-25 15:12 (D9-D12 accepted: "go")
7.0 D1-D12 accepted as proposed (user "go", 15:12; model answers + plain-words versions of Q1-Q4
  given at 14:49 on request).
Files (tutor-drafted, lighter format):
  source/frdmmcxn236_m33_scratch.c 534 lines CRLF sha256
  b79ffa48e95fbb2fa2d55ae47bc61e09092ba4eecac3136cf3486de79e07dcdb md5 d8bb234163267cb121298276f8b8c56d
  (diff vs 6.2: +286 / -99). Changes: BAUD 0x0F00_009C (19200), CTRL 0x003C_0216 (RIE 21, ILIE 20,
  TE 19, RE 18, IDLECFG 010, M 1, ILT 1, PE 1, PT 0); LP_FLEXCOMM4_IRQHandler = RX bytes into
  s_rx_buf[256], OR/NF/FE/PF W1C -> frame bad, IDLE W1C -> xQueueSendFromISR(len | bad bit 31) +
  portYIELD_FROM_ISR, buffer owned by the task until the reply is sent (bytes dropped meanwhile);
  task_modbus (prio 2, replaces task_b): CRC-16 (init 0xFFFF, poly 0xA001, full-frame CRC = 0),
  address 1 -> mb_process (FC 03/06/16, checks in App. Protocol state-diagram order 01 -> 03 -> 02;
  wrong request length -> no reply), address 0 + FC 06/16 -> execute, no reply, other -> count;
  reply by polled uart4_putc with CRC low byte first; task_a only counts (LED now = register 1);
  IPR9 PRI_N3 0xE000E427 = 0x20 + ISER1 bit 7 after the tasks are created (BASEPRI 0x20 from the
  first critical section masks IRQ 39 until the first task runs — port.c 556 ulCriticalNesting
  0xaaaaaaaa, inference); DEMCR TRCENA + DWT_CTRL CYCCNTENA set in main (CYCCNT without debugger);
  counters g_mb_* and CYCCNT stamps (last byte, idle, reply) for GDB. Removed: every UART print,
  the IRQ 39 test pend, uart4_puts, uart4_put_u32, 6.2 queue + task_b + its globals, unused
  macros (GPIO4_PTOR, LPUART4_DATARO, SYST_*, SCB_SHPR3_*, SCB_ICSR*, NVIC_ISPR1*, MPU_*).
  .S, .ld, FreeRTOSConfig.h unchanged.
  tools/mb_master.py 168 lines LF sha256 4c73c3a1ab4b671fb09b8cec1ee3c45f0e89bd79e5f8a2a95b840e25caad8551
  (pymodbus 3.16.2 ModbusSerialClient 19200 8E1, device_id=1, retries 0; modes demo / read / write
  / writem / raw [--nocrc|--badcrc]; demo T1-T12 = reads, LED off/on, FC16, reg 8, RO write, the two
  7.0 Q4 requests, bad CRC, address 2, FC 04, quantity 0, broadcast).
Tutor checks: trial build arm-none-eabi-gcc 13.2.1 (newlib headers, -O0 -g3 -Wall -fno-builtin
  -fstack-usage, -nostdlib --gc-sections --sort-section=alignment, our .ld): 0 warnings, text 10364
  data 8 bss 3680 (same toolchain on the 6.2 source: text 9104 data 8 bss 3128; the IDE's GCC 14.2.1
  gave 9018 for 6.2 — sizes differ by compiler); slot 55 = LP_FLEXCOMM4_IRQHandler | 1; .su ISR 24,
  mb_process 56, task_modbus 32. Host test of the frame logic: found and fixed a length bug before
  issue (task passed n - 2, mb_process checks n with CRC); then all 12 demo cases against a
  simulated slave on a socat pty pair (parity off on the pty) gave the designed replies.
Next: install + hash + git diff + Select-String, then ONE prediction message R1-R8 before the build.
### 7.1 predictions LOCKED — session 29, 2026-11-26 12:19 (before build)
R1 FLASH Used 9828 (6.2 9028 = 9018 + 8 + 2 pad, + 800 B net .text/.rodata).
R2 LP_FLEXCOMM4_IRQHandler 0x0000_0180, .isr_vector word at 0xDC 0x0000_0181 (6.2 handler 0x14C
  after uart4_putc 0xE0 + 0x6C, shifted +0x34).
R3 BAUD 0x0F00_009C, CTRL 0x003C_0216 (main writes, no later writes).
R4 IPR9 PRI_N3 0x20 (main REG8 write; bits 4:0 RAZ/WI, 2.2a).
R5 T7: 01 03 04 12 34 00 00 A3 D5 and 01 83 02 C0 F1.
R6 g_mb_ok 10, g_mb_exc 3, g_mb_crc_bad 0, g_mb_other_addr 1 (per-request list T1..T12b + read 0 1;
  "ok + exc = 13 prior to the 14th mb_send entry").
R7 g_mb_cyc_idle - g_mb_cyc_last_byte = 109,824 (4 x 11 bits x 2496 cycles/bit).
R8 LED off from T2 until T3 turns it on; g_assert_line 0.
Lock flags (contradictions / form only; no addendum sent at lock time):
  R1 "+800 B net" is an estimate, not a per-function count.
  R2 0x14C / uart4_putc 0xE0 + 0x6C are image-3.x/4.x addresses (log: uart4_putc 0xE0 size 0x34,
     LP_FLEXCOMM4 0x14C on images 2.5a-4.3), not image 6.2.
  R3/R4/R5/R7/R8 cite "frdmmcxn236_m33_scratch_2.c" / "learning_log_2.md" — not our file names.
  R5 cites mb_master.py lines 121-122 (= T6); T7 is lines 125-127.
  R6 the four values do not match the row's own per-request list (recount it), and "13 prior to
     the 14th" contradicts the row definition (.c 455 increments before mb_send at 456).
Addendum accepted until the build is started.
### 7.1 measured + graded — 7.1 CLOSED — session 29, 2026-11-26 13:52: 3¾/8
Build (IDE GCC 14.2.1, 12:38): 0 errors / 0 warnings; FLASH 10288 B (text 10279 + data 8 + 1 pad),
  RAMB 3688 B; size text 10279 data 8 bss 3680 (6.2: 9018 / 8 / 3128). IDE link order (line 40):
  port.o portasm.o list.o queue.o tasks.o frdmmcxn236_m33_scratch.o startup_m33.o -> kernel first
  in each alignment group. nm: LP_FLEXCOMM4_IRQHandler 0x1A80 (0x13C), mb_send 0x1D64 (0x74),
  task_modbus 0x206C (0x130); g_mb_rx_bytes 0x2000_8104 ... g_mb_regs_rw 0x2000_8130,
  g_mb_crc_rx 0x2000_8E60. .isr_vector: slot 55 (0xDC) 0x1A81, slot 11 0x65D, 14 0x5FD, 15 0x229,
  defaults 0x23A5, word0 0x2001_0000, word1 0x2351.
Run (13:25-13:52): Temporary breakpoint 1 at main line 477 (pc 0x21A2); break mb_send -> bp 2 at
  0x1D6E (line 358), ignore 13; continue; demo + read 0 1 from PowerShell (venv pymodbus 3.16.2).
  COM3 19200 8E1 works through the MCU-Link VCOM (open question closed).
  Demo: T1 regs 0x0152 0x0001 0x9374 0x0002 0 0 0 0 (g_cnt_a 338, tick 0x0002_9374 = 168,820 ->
  338 x 500 ms consistent); T2 write 0 -> read-back reg1 0x0000; T3 write 1; T4 writem ok, read
  0x1234 0x0000; T5 reg 8 -> exception 2 (fc 131); T6 write reg 0 -> exception 2 (fc 134);
  T7 RX 01 03 04 12 34 00 00 BE 85 and 01 83 02 C0 F1; T8 bad CRC -> nothing in 300 ms; T9 address 2
  -> nothing; T10 FC04 -> 01 84 01 82 C0; T11 quantity 0 -> 01 83 03 01 31; T12 broadcast -> nothing,
  then read reg 5 -> 01 03 02 00 55 78 7B. First reply byte 137-192 ms after flush (inference:
  GDB's ignore count halts and resumes the core at every mb_send hit; not the slave's latency).
  read 0 1 -> NO REPLY (board halted in mb_send, as planned).
  At bp 2 (14th hit): pc 0x1D6E, buf = s_tx_buf 0x2000_8D60 "01 03 02 02 0C" n 5 (reg0 = 524);
  BAUD 0x0F00_009C, CTRL 0x003C_0216, IPR9 PRI_N3 0x20; g_mb_ok 9, g_mb_exc 5, g_mb_crc_bad 1,
  g_mb_other_addr 1, g_mb_err_frames 0, g_mb_dropped 0, g_mb_rx_bytes 141 (16 x 8 + 13 = 17
  frames), g_lpflexcomm4_irq_count 158 (= 141 RDRF + 17 IDLE: one interrupt per byte, IDLE
  separate), g_mb_cyc_idle - g_mb_cyc_last_byte 109,820 (44 bit x 2496 = 109,824 - 4),
  g_mb_regs_rw {0x1234, 0x55, 0, 0} (broadcast write executed), g_assert_line 0, basepri_s 0.
  LEDs: D13 red ON at the end (reg1 = 1 after T3); D13 not watched during T2 (off state inferred
  from the T2 read-back); D3 green (3V3), D6 green (USB_ACTIVE) ON; a blinking red LED = MCU-Link
  heartbeat, D7 ISP_EN per UM12041 Table 31 p.35 (user named it D8; D8 is green VCOM_ACTIVE).
Grades: R1 0 (9828 vs 10288: +1261 B text not counted; "+800 net" estimate); R2 0 (0x180/0x181 vs
  0x1A80/0x1A81: base 0x14C from images <= 4.3; IDE link order puts the kernel first); R3 3/4
  (both words right; source "frdmmcxn236_m33_scratch_2.c" not our file); R4 3/4 (right; same name
  slip); R5 1/2 (second line right; first CRC A3 D5 vs BE 85 — the p.39 algorithm was not
  back-checked); R6 1/4 (other_addr 1 right; ok 10 / exc 3 / crc_bad 0 vs 9 / 5 / 1 — contradicted
  the row's own list, flagged at lock, no addendum); R7 3/4 (109,824 vs 109,820, derivation right;
  name slip); R8 3/4 (g_assert_line 0 right, LED path right but not observed; name slip).
Proof targets met: PC master reads/writes registers; CRC checked both ways (bad CRC ignored,
  every reply CRC ok); illegal address -> exception 02; idle-line frame end measured in CYCCNT
  (109,820 cycles = 2.288 ms after the last byte vs t3.5 2.005 ms).
Weak points (7.1): lock flags left unanswered again (R6 own-list contradiction, R2 base image);
  file names with "_2"; sizes estimated; link order not read from the build line.
Strengths: R7 derivation within 4 cycles; R3/R4 composed words exact; second CRC exact; T-list
  walk for R6 itself was right.
### 7.2 issued — session 29, 2026-11-26 14:04 (no code change; latency check)
Commits pushed (user, 14:04): de94afc "7.1: Modbus RTU slave on LPUART4 (19200 8E1, idle-line RX
  IRQ, FC 03/06/16) + pymodbus master" (.c + tools/mb_master.py, 454+ / 99-), 8e321eb "log: 7.1
  issued, locked, measured + graded" (95 lines = 33 + 20 + 42); HEAD = origin/main = 8e321eb,
  status clean; log 383 headings. Debug session Terminated after the 7.1 halt (user).
7.2 question: is the 137-192 ms first-byte time in the 7.1 demo the slave, or GDB's ignore-count
  halts (inference in 7.1)? Same image (de94afc), request 01 03 00 04 00 02 sent 5 times with
  mb_master.py raw in three setups: (A) standalone after USB replug, no debugger; (B) debug session,
  no breakpoints, free run; (C) debug session, break mb_send + ignore 100.
  Predictions R1-R3 = median first-byte time (ms) per setup, one value each, before the run.
### Session 29 end (2026-11-26 14:13)
Session ended at the user's request (length); continuation in a new chat (session 30) with
  continuation_prompt_session30.txt. State: image 7.1 (de94afc) in flash, debug session Terminated
  after the 7.1 halt; Breakpoints view holds bp 2 (break mb_send) from the console unless removed —
  Remove All before the next launch. GitHub HEAD = origin/main = 8e321eb, clean; 7.2 issued block
  appended locally (384 headings) but not committed. 7.2 predictions R1-R3 owed (median first-byte
  ms for setups A standalone / B debug free run / C debug with break mb_send + ignore 100).
  Plain-words recap of Phases 0-7 and the plan given on request (14:10).
### Session 29 summary (2026-11-25 10:55 -> 2026-11-26 14:13)
Intake clean (377 headings, all sources matched, GitHub c20dafe already pushed); intake block
  64a8899. PC master environment: ESP-IDF's native Windows Python 3.11.15 (tutor guessed MSYS —
  corrected), venv C:\Users\LENOVO\Documents\modbus_venv with pymodbus 3.16.2 + pyserial 3.5.
  7.0 answers 3/4 (Q1 port.c 2132 assert not named; Q2 IDLECFG source wrong; Q3 right; Q4 register 8
  -> exception 01 83 02 missed); model answers + plain-words versions given on request; D9-D12 added
  (IPR9 0x20, RX buffer ownership + error flags, broadcast, RO-write / quantity exceptions).
  7.1: tutor drafted the .c (534 lines) and tools/mb_master.py (168), trial build GCC 13.2.1 and a
  host test of the frame logic (found a length bug before issue; 12/12 cases on a pty simulator).
  Board: Modbus RTU slave works over the VCOM at 19200 8E1 — every demo reply as designed; idle
  frame end 109,820 cycles after the last byte (predicted 109,824); 158 interrupts = 141 bytes +
  17 IDLE; IDE link order puts the kernel first (handler 0x1A80); FLASH 10288 B. Predictions
  3 3/4 of 8 (R1/R2 wrong; R6 own-list contradiction flagged at lock, no addendum). 7.1 CLOSED.
  7.2 latency check issued. Tutor slips: Python "MSYS2" guess; trial-build placement used a
  different link order than the IDE. Commits 64a8899, b598fec (7.0 graded), de94afc (7.1 code),
  8e321eb (7.1 log). Bench Map v264 -> v275.
### Session 30 intake (2026-11-26 14:24)
learning_log.md attached = the session-30 file: 5,469 lines, LF only (0 CR), newline at EOF, sha256
  ae751c1fa228e918837ded33e2ba0c5b7a30c3170bfcb1f23dd5dd6a04646e75, md5 c8e3bf2fa8fb75b64cc8db675dcb0e0f;
  386 "###" headings, all at column 1 (0 indented), no duplicates; "^### Session 29" 3 (intake 5277,
  end 5446, summary 5454 = last block, once); "^### 7.1" 3 (issued, LOCKED, measured + graded);
  first 5,435 lines sha256 239c04553ac9... = GitHub 8e321eb learning_log.md (383 headings).
Sources = image 7.1 (md5): .c 534 CRLF d8bb234163267cb121298276f8b8c56d, .S 150 CRLF
  80597389d9e13023d4ce6099ece1e29c, .ld 83f60f7ff0b472dccfacf54545d00f1c, FreeRTOSConfig.h 84 LF
  7d9e1b3f81ece5b8cca051d0d1811667; tools/mb_master.py 168 LF sha256 4c73c3a1...
GitHub (tutor clone 14:24): HEAD = 8e321eb on de94afc; repo .c/.S/.ld/.h = attachments after
  CRLF -> LF; mb_master.py identical; tags phase-4, phase-5, phase-6.
Bench Map v275 -> v276 (intake). Owed: commit the session-30 log ("log: 7.2 issued + session 29
  end + summary", 386), then this block ("log: session 30 intake", 387); Breakpoints view Remove All
  (console bp 2 from 7.1). Next: 7.2 predictions R1-R3.
### 7.2 predictions LOCKED — session 30, 2026-11-26 17:05 (before run)
R1 A standalone 11.1 ms (8 request chars 4.576 + idle 2.288 + first reply char 0.572 + assumed
  USB/PC 3.7). R2 B debug free run 11.1 ms (core never halts, same as A). R3 C bp mb_send + ignore
  100: 11.1 ms (ignore 100 never used up; core never halts before hit 101).
Lock flags (no addendum sent): R1 reply "A3 D5" vs logged 7.1 BE 85; "log ends at Session 25"
  (it ends with the session-30 intake); "~3.7 / ~11.1" hedges. R2 "Session 13 theory Q&A" =
  placeholder source. R3 reason contradicts itself ("ignore counts still halt the target" vs "core
  never halts") and the logged session-29 Tooling note (every hit halts the core, GDB resumes it).
Intake commit: e6d57ee "log: 7.2 issued + session 29 end + summary + session 30 intake" (one commit
  instead of the planned two; 387 headings on GitHub, tutor-checked). Breakpoints view empty,
  terminated sessions removed (user, 15:30).
### 7.2 measured + graded — 7.2 CLOSED — session 30, 2026-11-26 17:43: 0/3
Image 7.1 (de94afc), no code change. Request 01 03 00 04 00 02 85 CA x5 per setup (mb_master.py
  raw; first-byte time = s.flush() return -> first byte read, lines 55-63). Every reply
  01 03 04 00 00 00 00 FA 33, CRC ok (regs 4/5 = 0: .bss cleared by the cold power-on in A and the
  reset at launch; 7.1's BE 85 belonged to regs 0x1234 / 0).
A standalone after USB replug (17:20): 7.8 / 7.8 / 8.0 / 7.7 / 9.2 ms -> median 7.8 ms.
B debug free run (17:26; launch "Temporary breakpoint 1, main () … :477"; bp 2 break mb_exception
  at 0x1DE8 line 370, never reached by the 5 requests — only to end the run halted; first B loop
  output not pasted, B redone from the first mb_exception halt): 8.4 / 7.8 / 8.6 / 9.3 / 7.7 ms ->
  median 8.4 ms. Halt by raw 01 03 00 08 00 01 (exception 02): "Breakpoint 2, mb_exception (fc=3,
  code=2)", PowerShell "nothing in 300 ms".
C (17:43; break mb_send = bp 3 at 0x1D6E line 358, ignore 100; the step-9 console lines were not
  pasted — info breakpoints shows the setup): 165.5 / 188.1 / 188.0 / 186.4 / 191.7 ms -> median
  188.0 ms. info breakpoints at the end: bp 2 hit 3 times; bp 3 hit 6 times, "ignore next 94 hits"
  (6 = 1 exception reply from the B halt + 5 requests).
Slave side (bp 4 at line 362 = 0x1DA0, exception frame, n 3): g_mb_cyc_reply - g_mb_cyc_idle = 4348
  cycles = 90.6 us at 48 MHz (IDLE stamp in the ISR -> queue -> task -> CRC over 8 B -> mb_process
  -> CRC over 3 B -> stamp at line 361; includes one halt/restart at bp 2, ~6 cycles, inference
  from 2.6). g_mb_ok 10 (5 B + 5 C), g_mb_exc 3 (counted before mb_send, .c 455), g_assert_line 0.
  Terminated at 362.
Result: A 7.8 ~ B 8.4 (within each other's spread 7.7-9.3) -> an idle debugger adds nothing; C 188.0
  = about 180 ms more per reply = one halt + GDB ignore-count check + resume per mb_send hit over
  MCU-Link CMSIS-DAP / LinkServer (inference: the hit count advances, so each hit halted). The 7.1
  137-192 ms was this debugger cost (7.1 inference CLOSED). Slave reply latency 90.6 us is ~1 % of A;
  the rest of A is the request/idle/reply-char time plus PC/USB (split not measurable here: if flush
  returns before the 8 request chars leave, PC/USB ~ 0.4 ms; if after, ~ 4.9 ms).
Grades: R1 0 (11.1 vs 7.8; idle 2.288, reply char 0.572 and "negligible CPU latency" right —
  measured 90.6 us — but the 3.7 ms USB part has no source and the row was worth "no prediction"
  for that part or a number from the 7.1 run); R2 0 (11.1 vs 8.4; the relation "B = A" was right
  within noise; placeholder source); R3 0 (11.1 vs 188.0; reason contradicted itself and the logged
  Tooling note — flagged at lock, no addendum).
Weak points (7.2): lock flags unanswered a third step in a row (7.1 R2/R6, 7.2 R1/R2/R3); a logged
  Tooling note (ignore counts halt the core) read and then reasoned against; "the log ends at
  Session 25" = the old file copy, not the current one. Process: B loop and step-9 console lines
  missing from the first pastes. Strengths: timing parts derived from our own numbers (2.288 ms =
  44 bit times, 0.572 ms/char) and the A = B relation right.
### Phase 7 self-test issued — session 30, 2026-11-26 18:39 (paper, open-book, 3 Qs)
7.2 log commit pushed: deb4d9a "log: 7.2 locked, measured + graded (7.2 closed)" (tutor clone: 389
  headings, no duplicates).
Q1 frame end by idle line: request 01 03 00 04 00 02 85 CA sent (a) with a 5-character silence
  between byte 4 and byte 5, (b) with a 2-character silence there. For each: reply bytes or "none";
  change of g_lpflexcomm4_irq_count, g_mb_rx_bytes, g_mb_crc_bad, g_mb_ok; cite .c lines + RM
  IDLECFG page; (a) needs the CRC values the task computes; (b) name the Serial Line rule (page)
  that our slave does not meet.
Q2 FromISR and the yield: (a) IPR9 PRI_N3 = 0x00 instead of 0x20 — what happens at the first
  frame (function chain with file:line, g_assert_line value, state of the board); (b) IPR9 0x20 but
  .c line 269 portYIELD_FROM_ISR deleted — what makes task_modbus run, and the worst-case extra
  cycles over the measured 4348 (one value, with FreeRTOS V11.2.0 file:line for each step and our
  config values).
Q3 debugger and CRC: (a) why 7.2 C shows bp 3 "hit 6 times" and why the ~180 ms per reply in C
  does not appear in g_mb_cyc_reply - g_mb_cyc_idle; (b) back-check the 7.2 reply 01 03 04 00 00 00
  00 FA 33 by the p.39 algorithm (value of crc16 over all 9 bytes, and the .c line that uses it),
  and say why 7.1 T7 ended BE 85 for the same request.
### Phase 7 self-test graded — session 30, 2026-11-27 11:38: 1.85/3
Q1 0.75: (a) reply none, irq +10 (8 RDRF + 2 IDLE), rx_bytes +8, crc_bad +2, ok +0 all right;
  buffer free before byte 5 right (IDLE 4 chars after byte 4, byte 5 RDRF ~2 chars = 54,912 cycles
  later vs 4348 measured slave time). mb_crc16 values wrong: 0x7557 / 0x933D vs 0x1BF0 (01 03 00 04)
  / 0x2343 (00 02 85 CA) — CRC not back-checked (3rd time: 7.1 R5, 7.2 R1 reply bytes). Lines: CTRL
  macro is .c 85-86 (96-98 = MMFAR macros); irq_count ++ 229, IDLE test 257, rx_bytes 249,
  crc_bad 442/444, ok 455 (cited 232/259/251/447-449/459); IDLECFG is RM p.1884 (p.1885 = ILT).
  (b) 01 03 04 00 00 00 00 FA 33 right; t1.5 rule Serial Line V1.02 p.13 quoted verbatim (checked
  with pdftotext).
Q2 0.6: (a) chain shape, g_assert_line 2132, no reply, task_a stops (PRIMASK 1 in Handler mode)
  right. Lines wrong: xQueueGenericSendFromISR queue.c 1160 (cited 969), assert macro queue.c 1189
  (log 7.0; cited 994); FreeRTOSConfig.h configASSERT 73-81 (cpsid 76, file 77, line 78, loop 79;
  cited 61-69), MAX_SYSCALL line 55 (cited 47 = SECURE_ONLY). (b) mechanism right (unblocked task
  prio 2 > idle 0 -> xYieldPendings[0] = pdTRUE; next SysTick -> xTaskIncrementTick sees it ->
  xSwitchRequired -> PendSV) and worst case 48,000 cycles right. Lines wrong throughout (V11.2.0,
  tutor-checked): queue.c 1279/1281 (cited 1058/1060), xTaskRemoveFromEventList tasks.c 5394 with
  the priority test 5449 and xYieldPendings 5458 (cited 3666/3712-3722), xTaskIncrementTick 4725
  with the check 4914/4916 (cited 3183/3333/3335), prvIdleTask 5801 (cited 4066);
  configIDLE_SHOULD_YIELD is FreeRTOSConfig.h 20 (cited 19), TASK_MB_PRIO .c 111 (cited 104).
Q3 0.5: (a) "hit 6 times" wrong: answered from the 7.1 demo (T1-T4, g_mb_ok 6); in 7.2 bp 3 was set
  at the B halt in mb_exception, so 6 = 1 exception reply on that continue + 5 requests (g_mb_ok 10
  measured). CYCCNT part right, both log quotes genuine (1d.4 line 485; Theory Q&A 2.5c-1 line
  1441). g_mb_cyc_reply is .c 361 (cited 360). (b) crc over 9 bytes 0x0000 right (CRC of 7 bytes
  0x33FA), BE 85 explanation right (T4 wrote 0x1234 before T7; CRC 0x85BE). Lines: the check is .c
  442 (cited 447), g_mb_regs_rw .c 147 (cited 137), "mb_master_2.py:114-121" -> tools/mb_master.py,
  T4 116-118, T7 125-127.
Pattern: values and mechanisms mostly right; nearly every line number wrong by 2-5 (.c) or from
  another FreeRTOS version (tasks.c 3xxx) -> take every line from Select-String on the current file;
  "_2" file name again; LaTeX "$t_{1.5}$" formatting again (flagged once).
Note: the 7.2 R2 lock flag called "Session 13 theory Q&A" a placeholder; the block exists (Theory
  Q&A during 2.5c-1 composition, session 13, line 1441) — tutor correction: the source was real but
  named without the heading; a full heading would have avoided the flag.
### Phase 7 closed — Field Guide Phases 0-7 — session 30, 2026-11-27 12:29 ("go")
Plain-words model answers to the self-test given on request (11:45).
Field Guide doc 8724fa96 rev 64 -> rev 72 (heading "M33 Field Guide: Phases 0-7 in Plain Words",
  intro "end of Phase 7 (sessions 1-30)"): four new sections after "Stack use" — "A Modbus slave on
  the VCOM (Phase 7)" (path PC -> VCOM -> LPUART4 -> ISR -> queue -> task, settings table, the
  BE 85 / FA 33 replies), "Where a frame ends: the quiet line" (IDLECFG 010 + ILT, 109,820 cycles,
  one interrupt per byte + IDLE, pause-inside-a-frame table 1.5 / 2 / 5 chars, t1.5 gap),
  "The interrupt hands the frame to a task" (0x20 vs assert port.c 2132, yield vs next tick
  tasks.c 5449/5458/4914, 4,348 cycles, buffer ownership, CRC residue 0), "What a breakpoint costs
  (7.2)" (A/B/C table, ~180 ms per ignored hit, CYCCNT stops when halted, A's 7.8 ms split);
  Lessons "Phase 7 additions" (7 items) + self-test line; Quick reference "Phase 7 numbers"
  (11 rows); Still open "Phase 7 open" (4 items). The doc-list title could not be changed by the
  tool (rename it on claude.ai: still "Phases 0-5" there).
PHASE 7 CLOSED (2026-11-27, on plan): 7.0 3/4, 7.1 3 3/4 of 8, 7.2 0/3, self-test 1.85/3.
Next: Phase 8 CAN — 8.0 paper (FlexCAN bit timing for 500 kbit/s from our clock, one TX mailbox +
  one RX mailbox/filter, clocks/pins CAN1 P4_15/P4_16, FRDM-side termination on schematic sheet
  SENSOR_CAN_QSPI before any wiring).
### Session 30 end (2026-11-27 16:20)
Session ended at the user's request (length); continuation in a new chat (session 31) with
  continuation_prompt_session31.txt and the session-31 learning_log.md. State: image 7.1 (de94afc)
  in flash, unchanged since session 29; last launch (2026-11-26 17:43) ended halted at .c 362
  (bp 4) -> Terminated, Remove All Terminated (user). Console bps of that launch (2 mb_exception,
  3 mb_send, 4 line 362) were deleted with `delete` before Terminate; Breakpoints view to be checked
  empty before the next launch. GitHub HEAD = origin/main = d3443fc, 392 headings, clean (tutor
  clone 15:03). Field Guide doc 8724fa96 rev 72 (Phases 0-7; doc-list title still "Phases 0-5" —
  rename on claude.ai). Bench Map v280.
Tutor correction (14:31): the expected count for grep -c "^### Phase 7" was given as 3; the pattern
  also matches the session-28 block "### Phase 7/8 re-plan + 7.0 issued" -> right count 4. Lesson:
  for an expected count, grep the pattern in the current log first and add the new blocks.
Next: Phase 8 CAN — 8.0 paper (not yet issued).
### Session 30 summary (2026-11-26 14:24 -> 2026-11-27 16:20)
Intake clean: session-30 log 5,469 lines / 386 headings / sha256 ae751c1f... (first 5,435 lines =
  GitHub 8e321eb), sources = image 7.1 (all md5s), mb_master.py 4c73c3a1...; one commit e6d57ee
  for the session-29 end blocks + session-30 intake (387). 7.2 latency (no code change): predicted
  11.1 / 11.1 / 11.1 ms, lock flags (R3 self-contradiction vs the logged ignore-count note) not
  answered; measured medians A standalone 7.8 ms, B debug free run 8.4 ms, C break mb_send + ignore
  100 188.0 ms (bp 3 hit 6, ignore next 94 -> every hit halts + resumes, ~180 ms each); slave time
  IDLE -> first reply byte 4,348 cycles = 90.6 us; 7.1's 137-192 ms = debugger cost (closed);
  0/3. New GDB method: an unreached bp (break mb_exception) + one exception request ends a free run
  halted. Phase 7 self-test 1.85/3 (values and mechanisms mostly right; line numbers wrong
  throughout, fragment CRCs wrong, Q3a answered from the 7.1 demo); plain-words model answers on
  request. Field Guide Phases 0-7 (rev 72: 4 sections, lessons, numbers, open). PHASE 7 CLOSED
  27 Nov on plan. Tutor slips: "Session 13 theory Q&A" flagged as a placeholder although the block
  exists; "^### Phase 7" expected count 3 vs 4. Commits e6d57ee, deb4d9a, 54b4e24, 04ca902,
  d3443fc. Bench Map v275 -> v280.
### Session 31 intake (2026-11-27 18:51)
learning_log.md attached = the session-31 file: 5,624 lines, LF only (0 CR), newline at EOF, sha256
  a92ca20de3a827cb3d572835d7e733c007418822f1c56fa2ccae044bb80087e2, md5 908792be4a06550cadeeab0bb35410fa;
  394 "###" headings, all at column 1 (0 indented), no duplicates; "^### Session 30" 3 (intake,
  end, summary = last block, once); "^### 7.2" 3; "^### Phase 7" 4; first 5,596 lines = GitHub
  d3443fc (392 headings, tutor clone 18:51).
Sources = image 7.1 (md5): .c 534 CRLF d8bb234163267cb121298276f8b8c56d, .S 150 CRLF
  80597389d9e13023d4ce6099ece1e29c, .ld 45 CRLF 83f60f7ff0b472dccfacf54545d00f1c, FreeRTOSConfig.h
  84 LF 7d9e1b3f81ece5b8cca051d0d1811667; repo copies identical after CRLF -> LF; tools/mb_master.py
  sha256 4c73c3a1... = repo.
User (22:38): sha256 a92ca20d... + 394 in the project folder; commit 44836d3 "log: session 30 end +
  summary" pushed (d3443fc..44836d3), git status clean; Breakpoints view empty, terminated session
  removed. Bench Map v280 -> v281.
### 8.0 issued — session 31, 2026-11-27 22:38
Sources opened (pdftotext, PDF page = printed page): RM ch. 52 FlexCAN p.1962 (CAN0 + CAN1, 10 Mbps
  max), 52.3.1.1.1 Freeze mode p.1966-1967 (requested by MCR[HALT] OR "when the chip is put into
  Debug mode", needs MCR[FRZ] 1; TX recessive, RX ignored; ECR writable), 52.3.2 transmission
  p.1969-1970 (ID, payload, then CS word last; CODE Ch = send), 52.3.4 receive p.1973 (ID, then
  EMPTY 0100b; service = read CS, check BUSY, read, clear IFLAG, read TIMER to unlock), 52.3.8.3 lock
  p.1981 (reading an RX MB CS word locks it), 52.3.11.7 bit timing p.1996-2001 (Tq = (PRESDIV+1) /
  fCANCLK; CTRL1 TSEG1 = PROPSEG+PSEG1+2 = 2-16 Tq, TSEG2 = PSEG2+1 = 2-8 Tq, IPT 2, bit 8-25 Tq;
  Table 406 p.2001 Bosch ranges), 52.3.12.1 clock domains p.2006-2007 (bus clock > PE clock; "1:1
  ratio ... is not allowed"; Table 411 min 16 peripheral clocks per bit; PE clock >= 8 x bit rate),
  52.3.13 reset p.2010 (MDIS 0 -> automatic Freeze), 52.5.1 init sequence p.2015-2016, 52.6.1
  p.2016 (invalid access -> bus error; initialise all FlexCAN memory + masks before reading RAM
  registers), memory map p.2018-2019 (CAN1 400D_8000h; MCR D890_000Fh, CTRL1 0, ECR 1Ch, ESR1 20h,
  IMASK1 28h, IFLAG1 30h, CTRL2 34h, CBT 50h, RXIMRn 880h + 4n), MCR p.2020-2026 (MDIS 31, FRZ 30,
  RFEN 29, HALT 28, NOTRDY 27, SOFTRST 25, FRZACK 24, LPMACK 20, SRXDIS 17, IRMQ 16, AEN 12, FDEN 11,
  MAXMB 6:0), CTRL1 p.2026-2030 (PRESDIV 31:24, RJW 23:22, PSEG1 21:19, PSEG2 18:16, BOFFMSK 15,
  ERRMSK 14, bit 13 reserved, LPB 12, SMP 7, BOFFREC 6, LBUF 4, LOM 3, PROPSEG 2:0), ECR p.2035-2036
  (single node: ACK errors raise TXERRCNT until Error Passive, "The chip never goes into the Bus
  Off state"), ESR1 p.2036-2043 (error flags clear on read; FLTCONF 5:4 00 active / 01 passive /
  1x bus off; SYNCH 18, IDLE 7, TX 6, RX 3), IFLAG1 p.2045-2046 (W1C), RXIMR p.2059-2060 (Freeze
  only, reset u), MB structure p.2097-2103 (CS: CODE 27:24, SRR 22, IDE 21, RTR 20, DLC 19:16,
  TIMESTAMP 15:0; ID std 28:18; data byte 0 = bits 31:24 of word 8h; RX codes INACTIVE 0000 /
  EMPTY 0100 / FULL 0010 / OVERRUN 0110; TX INACTIVE 1000 / DATA 1100), Table 429 (8-byte MBs at
  80h + 10h x n). SoC: RM Table 15 p.34 (CAN1 = vector 79, IRQ 63, NVIC n 1, IPR 15); Table 21
  p.53 (CAN1 400D_8000); SYSCON 14.4.1.8 PRESETCTRL2 108h p.256-257 (bit 15 FLEXCAN1_RST, reset 0),
  14.4.1.14 AHBCLKCTRL2 208h p.269-271 (bit 15 FLEXCAN1), SET 220h-22Ch / CLR 140h-14Ch (p.241-243),
  14.4.1.53 FLEXCAN1CLKSEL 5A8h p.314-315 (011b FRO_HF; reset 111b none), 14.4.1.54 FLEXCAN1CLKDIV
  5ACh p.315-316 (UNSTAB 31, HALT 30, RESET 29, DIV 7:0; reset 4000_0000h); 24.3.18 Fig 84 p.769;
  Table 64 p.112 (P4_15 ALT11 CAN1_RXD, P4_16 ALT11 CAN1_TXD; analog pins). Board: UM12041 2.4
  p.16-17 (only CAN1; Table 14 J13 1 P5V0, 2 CAN1_H, 3 GND, 4 CAN1_L); schematic sheet 11
  SENSOR_CAN_QSPI: R184 62 ohm + R189 62 ohm in series CAN1_H-CAN1_L (split termination, midpoint
  C105 0.01 uF DNP) -> FRDM side IS terminated (124 ohm); U11 TJA1057GTK/3Z pin 8 S pulled to GND
  by R185 100k (pull-up R181 10k DNP; not MCU-driven), VCC = P5V0 via R179, VIO = VDD_BOARD via
  R180; J13 pin 1 = P5V0 via R182 0 ohm (do not wire to the BeaglePlay); D14 NUP2105L ESD.
  Doc discrepancy: Table 414 p.2012 lists MCR "Bus error" in Normal/Freeze/Low-power, the memory map
  p.2018 lists MCR RW (open; 8.1 will read MCR).
Decisions issued (tutor): D1 CAN1 at Secure alias 0x500D_8000, P4_16 TXD / P4_15 RXD ALT11 (PCR16
  0x5011_A0C0 MUX 1011b; PCR15 0x5011_A0BC MUX 1011b + IBE); D2 AHBCLKCTRLSET2 0x5000_0228 bit 15,
  PRESETCTRLCLR2 0x5000_0148 bit 15, FLEXCAN1CLKSEL 0x5000_05A8 = 011b (FRO_HF 48 MHz), FLEXCAN1CLKDIV
  0x5000_05AC DIV from Q1 (released last); D3 Classical CAN 2.0B only (FDEN 0, CBT BTF 0, CTRL1
  timing), standard IDs, DLC 8; D4 MAXMB 1: MB0 TX at +0x80, MB1 RX at +0x90, ID 0x123 both, IRMQ 1
  + RXIMR1 (all other MB CS words INACTIVE, all RXIMR + RXMGMASK/RX14MASK/RX15MASK/RXFGMASK written);
  D5 500 kbit/s from CTRL1 (Q2); D6 polled task_can on the FreeRTOS image 7.1 (Modbus kept), IRQ 63
  not enabled in 8.1; D7 init order RM 52.5.1 (clear MDIS -> Freeze -> MCR -> CTRL1 -> MBs -> RXIMR
  -> HALT 0 -> wait FRZACK 0 / NOTRDY 0); D8 FRZ stays 1; D9 8.1 = CTRL1.LPB 1 internal loopback,
  proof = MB1 FULL with the sent ID/data, IFLAG1 bits 0 and 1, ECR 0, CYCCNT TX->RX. GDB rule (new):
  never read ESR1 from GDB unless the step asks (error flags clear on read, p.2037); a GDB read of an
  RX MB CS word locks it (p.1981, inference for DAP reads).
Questions: Q1 FLEXCAN1CLKDIV DIV, fCANCLK, clocks-per-bit check; Q2 PRESDIV/PROPSEG/PSEG1/PSEG2/RJW
  for 500 kbit/s nearest 87.5 % inside CTRL1 + Table 406, Tq/bit, sample point %, CTRL1 word with
  LPB 1 + back-decode; Q3 MB0 CS/ID, data word for bytes 11 22 33 44, MB1 CS/ID, RXIMR1, write order;
  Q4 (a) GDB halt with FRZ 1 during 8.2, (b) FRDM transmitting alone: FLTCONF + TXERRCNT end values,
  bus off or not, vs the July BeaglePlay note "alone -> bus-off".
### 8.0 graded — session 31, 2026-11-30 18:56
First answer message (18:44): Q1 complete; Q2, Q3, Q4(a) sent as methods without values (text
  read as another tool's coaching notes: "How I'd do it", "I don't know the scenario"); Q3 said
  "DLC 4 here" against D3 (DLC 8) — flagged in the check round (18:44 reply) with the items owed.
Second message (18:56, attachment): Q2 candidate table, Q3 words, Q4(a), Q4(b) FLTCONF.
Q1 1/1: DIV 1 -> /2 -> fCANCLK 24 MHz (p.315); p.2006 "1:1 ratio ... is not allowed" + bus clock
  must be greater (48:24); Table 411 96 >= 16 (16-MB row used for 2 MBs labelled inference); p.2007
  minimum 8 Tq per bit, 24 MHz >= 8 x 500 kHz.
Q2 1/1: candidate table (24 MHz, 48 CANCLK per bit): PRESDIV 1 24 Tq 15+8 only 66.67 %; PRESDIV 2
  16 Tq 11+4 ... 8+7, 75 % best (87.5 % 13+2 and 81.25 % 12+3 fail Table 406); PRESDIV 3 12 Tq
  9+2 83.33 % ... ; PRESDIV 5 8 Tq 5+2 75 %. Tutor re-checked every row against Table 406 p.2001 and
  the CTRL1 TSEG1 <= 16 limit: all right. Chosen PRESDIV 3, RJW 1 (2 Tq, row TS2 2 "1 to 2"), PSEG1
  4 (5 Tq), PSEG2 1 (2 Tq = IPT, p.1999), PROPSEG 3 (4 Tq), LPB 1, SMP 0, BOFFREC 0 (automatic
  recovery, p.2029), LOM 0 -> CTRL1 0x0361_1003, back-decoded; Equation 24 p.2001: 2 x 4 x 12 = 96 =
  Q1. Sample point 83.33 % = 10/12. Note: the 25-Tq upper bound is p.1999 (8 ... 25 time quanta),
  not p.2007.
Q3 0.85/1: MB0 CS 0x0C44_0000 ❌ — DLC 4 kept after the flag; D3/Q3 = DLC 8 -> 0x0C48_0000 (SRR 1,
  allowed: Table 425 p.2101 "Write 1 to SRR for transmission", cited as Table 422 p.2098 = wrong
  table/page); MB0 ID 0x048C_0000 ✅; data at +0x8 0x1122_3344 (byte 0 = bits 31:24) ✅; MB1 CS
  0x0400_0000 EMPTY ✅; MB1 ID 0x048C_0000 ✅; RXIMR1 0x1FFC_0000 + EACEN 0 (p.2050: IDE always
  compared, RTR never) ✅; write order Freeze init (unused CS INACTIVE, MB0 TX INACTIVE 0x0800_0000,
  MB1 ID then CS EMPTY, RXIMR1, HALT 0 -> FRZACK 0) + transmit p.1969-1970 (IFLAG -> ID -> payload
  -> CS last) ✅.
Q4 0.9/1: (a) ✅ debug halt with FRZ 1 requests Freeze (p.1966 "or when the chip is put into Debug
  mode"); node ignores RX, TX recessive, prescaler stopped (p.1967 steps 3-4), resyncs on 11
  recessive bits after exit; GDB-halt = chip Debug mode labelled inference with a test idea.
  (b) FLTCONF 01b Error Passive (ESR1 p.2043), TXERRCNT 128, never Bus Off (ECR p.2035 quoted), +8
  per ACK error labelled ISO 11898-1 (not in our docs) ✅; comparison with the July BeaglePlay note
  "alone -> bus-off" not made (-0.1).
8.0 TOTAL 3.75/4 (first message alone would have been ~1.6/4).
Open question (new): the July 2026 BeaglePlay MCAN0 "alone -> bus-off" contradicts the single-node
  ECR rule on p.2035 (ACK errors stop counting at Error Passive) — that bus-off needed bit/stuff
  errors (wiring, transceiver mode, missing termination — inference); test in 8.3 with FRDM alone.
For 8.1 (tutor): CTRL1 = 0x0361_1003 (LPB 1); MB0 CS 0x0C48_0000 (DLC 8); FLEXCAN1CLKDIV DIV 1.
### 8.1 issued — session 31, 2026-11-30 19:13
Tutor drafted the .c (image 7.1 + 181 lines, 0 deletions; 715 lines CRLF, sha256
  7908bb2cead58be59b08822d79e40423ddf6700d399a1bcb49bffea498df0295, md5 950e1683f6a4818f3f6770582da53c91):
  header 37-39; CAN macros 118-160 (CAN1_BASE 128, CTRL1 0x0361_1003 at 149, MB0 TX CS 0x0C48_0000
  at 152, TASK_CAN_PRIO 1 at 160); globals g_can_init_step 194 ... g_can_ecr 208; s_task_can_tcb 219
  / stack 220; can1_init 540 (CLKDIV 548, MDIS clear 556, waits LPMACK 0 / FRZACK 1, memory init
  32 MBs + RXIMR0-31 + ERFFEL0-31 + 4 global masks, MCR IRMQ|MAXMB 1, CTRL1, MB0 TX INACTIVE, MB1
  ID + EMPTY, RXIMR1, g_can_mcr_frz 585, HALT 0 at 587, wait FRZACK 0 + NOTRDY 0, step 4 at 592);
  task_can 597 (IFLAG1 W1C, ID, data 0x1122_3344 + seq, CS last at 612, poll IFLAG1 bit 1 with a
  10 ms CYCCNT timeout, MB1 CS until BUSY 0, read, IFLAG1 W1C, TIMER read 635, ECR, vTaskDelay 500 at
  648); main 652: can1_init() 694 after the fault enables, xTaskCreateStatic task_can 705.
Trial build: arm-none-eabi-gcc NOT available this session (apt has no package; running a downloaded
  xPack toolchain was refused by the session's permission check) -> compile + link checked with
  clang 18 --target=thumbv8m.main-none-eabihf + ld.lld with our .ld, --sort-section=alignment and the
  IDE object order (0 errors; only "unknown attribute optimize" from clang on memset/memcpy). Sizes
  from clang are NOT the IDE's; R rows use the IDE build. Host check of the macros: MB1 0x500D_8090,
  RXIMR1 0x500D_8884, ERFFEL31 0x500D_B07C, CTRL1 decode 3/1/4/1/LPB/3, CS decode C/SRR 1/DLC 8,
  ID 0x048C_0000, PCR15 0x0000_1B00, MCR model write (from reset D890_000F) 0x5891_0001.
Reasoning questions Q1-Q3 issued (bus error at the MCR access; IFLAG vs CODE polling and the TIMER
  read; MAXMB value and why masks are written with IRMQ 1); predictions R1-R8 after the answers.
### 8.1 reasoning Q1-Q3 graded — session 31, 2026-12-01 12:52
Process (2026-11-30 22:50-22:55): the 8.1 issued block was first appended with PowerShell `cat >>`
  inside source\ -> stray source/learning_log.md (3,842 B, likely UTF-16), real log unchanged (397);
  removed in Git Bash, re-appended -> 398. Rule: log appends only in Git Bash at the project root.
Q1 0.8/1: first fault at line 556 (the MCR load of the RMW) ✅; BusFault_Handler directly because
  BUSFAULTENA is set first ✅; g_cfsr 0x0000_8200 PRECISERR + BFARVALID, g_bfar 0x500D_8000 ✅ (log
  "3.4 board run 1 — session 20"); g_can_init_step 0 ✅ but the reason cites lines 538/539 (= no CAN
  code; right: 556/557, own first line said so) and "disabled-fault escalation recorded in 3.4"
  (escalation was 3.1b; 3.4 had BUSFAULTENA 1).
Q2 0.5/1: part 1 ❌ — the quoted sentence "When a message is received into an MB, the corresponding
  bit in the IFLAG register is set..." is NOT on p.1973 (invented quotation; real: "To verify frame
  reception, the CPU should poll the status flag bit for that specific message buffer in one of the
  IFLAG registers, not the CODE field of that message buffer. Polling the CODE field does not work
  in this case." — because a serviced MB stays FULL and a new frame leaves it FULL, Table 423 p.2099);
  "EMPTY -> BUSY (0001b)" wrong (BUSY = CODE[0] while a frame moves in from the RX SMB, p.1981).
  Part 2 ✅: without the TIMER read MB1 stays locked; a new frame waits in the RX SMB (p.1981), so
  IFLAG1 bit 1 does not set and the poll times out — and the sharp catch: line 646 (cited as 626)
  reads MB0's CS word, which unlocks MB1 anyway ("reads the Control and Status word of another
  message buffer, regardless of its code", p.1981). Line 628 cs read ✅.
Q3 1/1: MAXMB = "number of the last message buffer" (p.2026) -> 1 for MB0 + MB1 ✅; global masks: p.2016
  NOTE (parity: initialise all FlexCAN memory and RXMGMASK/RX14MASK/RX15MASK/RXFGMASK), Table 416
  (masks not affected by hard or soft reset) ✅.
Total 2.3/3. Tutor correction: Q1 text said "SHCSR at line 690"; the SHCSR RMW is line 688.
Next: Select-String check, then R1-R8 locked before the build.
### 8.1 predictions LOCKED — session 31, 2026-12-01 18:28
R1 bss 4880 · R2 g_can_init_step 4 · R3 g_can_mcr_frz 0x5903_0001 · R4 g_can_mcr_run 0x5081_0001 ·
  R5 g_can_iflag 0x3 · R6 g_can_rx_cs & 0xFFFF0000 0x0248_0000 · R7 g_can_tx_cs & 0xFFFF0000
  0x0848_0000 · R8 g_can_cyc 10656. Halt = first hit of bp at .c line 648 (task_can vTaskDelay).
Lock flags (none answered, no addendum, Build pressed): reason cells cut off mid-expression and
  "Wait:" in R3 (another tool's text); R1 TCB 116 B vs logged 6.2 nm "TCBs 0x44 B"; R2 line 571 vs
  592; R3 value vs own R4 reason (0x5981_0001), UPE and SUPV both "bit 23", lines 554-556 vs 576-579;
  R4 back-decode 0x5 = bits 30 + 28 -> HALT 1 vs reason "HALT cleared", line 567 vs 587; R5 lines
  593/595/613 vs 616/619/634, IFLAG1 p.2042 vs p.2045-2046; R6/R7 lines 138 / 136-137 = address
  macros; R8 listed fields sum to 101 not 111, two counts (111/118), value excludes the "~20-40"
  overhead the reason adds, "last bit of EOF" not on p.1973.
### 8.1 build + board measured + graded — session 31, 2026-12-02 09:52-12:55
Build (IDE, 09:52): 0 errors / 0 warnings; FLASH 11192 B, RAMB 4840 B; size text 11184 data 8 bss
  4832 (7.1: 10279 / 8 / 3680). nm: can1_init 0x219C (0x1D8), task_can 0x2374 (0x180); g_can_init_step
  0x2000_8138 ... g_can_ecr 0x2000_8170 (15 words); s_task_can_tcb 0x2000_8C90 (0x44), s_task_can_stack
  0x2000_8CD4 (0x400). Line 648 bp = 0x2474.
Board (12:55): Temporary breakpoint 1 at main line 654; Breakpoint 2 at 0x2474 hit once.
  Result (raw): g_can_init_step 0x4; g_can_mcr_frz 0x5981_0001; g_can_mcr_run 0x4081_0001;
  g_can_iflag 0x3; g_can_rx_cs 0x0208_02F7; g_can_tx_cs 0x0848_02F7; g_can_cyc 11278;
  g_can_rx_id 0x048C_0000; g_can_rx_d0 0x1122_3344; g_can_rx_d1 0x0; g_can_ecr 0x0; g_can_tx 1;
  g_can_rx 1; g_can_timeout 0; g_can_bad 0; g_cfsr 0x0; g_assert_line 0.
LOOPBACK PASS: MB0 sent ID 0x123, 8 bytes; MB1 (RXIMR1 0x1FFC_0000) received the same ID and data
  (11 22 33 44 / seq 0), both IFLAG bits, ECR 0, no fault, no assert.
Decodes: MCR in Freeze 0x5981_0001 = FRZ 30, HALT 28, NOTRDY 27, FRZACK 24, SUPV 23, IRMQ 16,
  MAXMB 1 (MDIS 0, LPMACK 0); running 0x4081_0001 = FRZ, SUPV, IRMQ, MAXMB 1 (HALT/NOTRDY/FRZACK 0).
  RX CS 0x0208_02F7 = CODE 0010 FULL, SRR 0, IDE 0, RTR 0, DLC 8, TIMESTAMP 0x02F7; TX CS
  0x0848_02F7 = CODE 1000 INACTIVE (after TX), SRR 1 kept, DLC 8, TIMESTAMP 0x02F7 — same timestamp
  in both MBs (one frame; written at the 2nd ID bit, p.1973 move-in step 3).
Frame length (tutor, CRC-15 0x4599 computed): SOF..CRC 98 bits + 7 stuff bits = 105; + CRC delim,
  ACK, ACK delim + 7 EOF = 115 bits = 11,040 cycles at 96/bit; measured 11,278 = 117.5 bit times ->
  238 cycles beyond the end of EOF = start latency + move-in + poll/CYCCNT overhead (not split;
  inference). IFLAG1 is set before the 3-bit intermission ends (115 + 3 = 118 -> 11,328 > 11,278).
Closed: RM Table 414 p.2012 "MCR Bus error" is wrong for this chip — MCR read and written in Freeze
  and Normal with CFSR 0 (memory map p.2018 RW is right). SRR of a received standard frame reads 0
  (the TX MB keeps the written 1).
Grades: R1 ❌ (4832: 3680 + 60 + 68 TCB + 1024; TCB taken as 116, flagged); R2 ½ (4 right, line 571
  vs 592); R3 ❌ (0x5981_0001 — own R4 reason had it); R4 ❌ (0x4081_0001 — HALT 0, as flagged);
  R5 ½ (0x3 right, lines and IFLAG1 page wrong); R6 ❌ (0x0208_0000: SRR 0 on reception); R7 ½
  (0x0848_0000 right; lines 136-137 = address macros); R8 ❌ (11278; 101-bit field sum, no stuff
  bits). 8.1 TOTAL 1.5/8. Every miss had a lock flag; no addendum (4th step in a row).
Terminate after the run: to confirm.
### Session 31 end (2026-12-02 13:58)
User asked for a new chat (length). State at the end: image 8.1 (e344d44) in flash; last launch
  (12:55) halted at .c 648 (bp 2, 0x2474) -> Terminated + Remove All Terminated + Breakpoints view
  emptied (user, 13:57). GitHub HEAD = origin/main = 0186dcf (401 headings), working tree clean
  (13:12). Open decision for session 32: A = 8.2 real bus to the BeaglePlay now (CTRL1 LPB 0 ->
  0x0361_0003, J13 pins 2/3/4 only, candump/cansend, FRDM side already terminated 2 x 62 ohm), then
  Phase 8 self-test + Field Guide Phase 8 before P.6; 8.3 after 6 Dec — or B = close Phase 8 at 8.1
  (self-test + Field Guide now), 8.2 after 6 Dec. Bench Map v286 -> v287 (session end).
### Session 31 summary (2026-11-27 18:51 -> 2026-12-02 13:58)
Intake clean (394 headings, all md5s, GitHub d3443fc); commit 44836d3 (session 30 end + summary).
8.0 CAN paper: tutor opened RM ch. 52 (FlexCAN), SYSCON CAN1 gate/reset/clock, Table 64, UM12041
  2.4 + Table 14, schematic sheet 11 (FRDM split termination R184 + R189 = 2 x 62 ohm, TJA1057 S
  pulled low, J13 pin 1 = P5V0); decisions D1-D9; answers 3.75/4 (first send = method notes without
  values, second send complete; DLC 4 kept after the flag). Plain-words versions of 8.0 Q1-Q4 and
  8.1 Q1-Q3 given on request; J13 vs U11 explained (connector vs transceiver).
8.1 internal loopback: tutor drafted the .c (+181 lines); ARM GCC not available in the tutor sandbox
  (apt none; running a downloaded xPack toolchain refused by the session permission check) -> clang
  18 + ld.lld compile/link check + host macro check. Q1-Q3 2.3/3 (invented p.1973 quotation in Q2).
  Predictions R1-R8 locked with flags on every miss, no addendum -> 1.5/8. Board: PASS (MCR
  0x5981_0001 -> 0x4081_0001, IFLAG1 0x3, MB1 0x0208_02F7 / 0x048C_0000 / 0x1122_3344, ECR 0,
  11,278 cycles = 115-bit frame + ~238). RM Table 414 "MCR bus error" closed as a doc error.
Process: a PowerShell `cat >>` in source\ created a stray UTF-16 source/learning_log.md (removed).
Commits: 44836d3, 120cb98, 9054484, e344d44 (8.1 code), 0186dcf. Bench Map v280 -> v287.

### Session 32 intake (2026-12-02 16:31)
Log: learning_log.md 5,832 lines, LF only, newline at EOF, sha256 186e24ceeba40ae879d14f27032106789afb630f796cbf3a7c997b86548610e2,
  md5 27b7a1b5be3fd1218be05220e0032810 = the session-32 file. 403 "###" headings, all at column 1, no duplicates, no indented "###".
  "^### Session 31" = 3 (intake 5625, end 5810, summary 5818 = last block, once); "^### 8.1" = 4; "^### 8.0" = 2.
  First 5,809 lines sha256 68c4fad3487946f201a7528840458fa1c2973501548fdeddd6baf559cb0706e2, 401 headings = GitHub 0186dcf (tutor clone).
Sources = image 8.1: frdmmcxn236_m33_scratch.c 715 lines CRLF md5 950e1683f6a4818f3f6770582da53c91 / sha256 7908bb2c...;
  startup_m33.S 150 CRLF md5 80597389d9e13023d4ce6099ece1e29c / sha256 4a5586a2...a878e2; m33_scratch.ld 45 newlines CRLF,
  no EOF newline, md5 83f60f7ff0b472dccfacf54545d00f1c; FreeRTOSConfig.h 84 LF md5 7d9e1b3f81ece5b8cca051d0d1811667 / sha256 5e810ec2...;
  tools/mb_master.py (repo) sha256 4c73c3a1ab4b671fb09b8cec1ee3c45f0e89bd79e5f8a2a95b840e25caad8551.
  Repo copies: .c and .S identical after LF -> CRLF; .ld same content.
GitHub: HEAD 0186dcf "log: 8.1 locked, measured + graded (loopback PASS)", 401 headings -> the session-31 end blocks are not yet
  committed. Owed: commit "log: session 31 end + summary" (expect 403), then this block (expect 404).
Bench Map v287 -> v288 (intake result). Open: Breakpoints view empty?, debug session left?, decision A (8.2 real bus) or B (close Phase 8 at 8.1).

### 8.2 issued — session 32, 2026-12-02 17:34
Decision (user 17:34 "your recommendation"): A = 8.2 real bus now, cutoff 3 Dec 12:00 (not passing by then -> B: Phase 8
  self-test + Field Guide, P.6 same afternoon). GitHub 2e3392e (404 headings), status clean, Breakpoints empty, no session left.
Design (tutor draft, from 8.0 D1-D9 + RM opened this session with pdftotext):
  E1 CTRL1 0x0361_0003 = 8.0 timing with LPB 0. RM p.2028 LPB: in Loopback "The RX CAN input pin is ignored and the TX CAN
     output goes to the recessive state" -> the real bus needs LPB 0.
  E2 MCR SRXDIS 1 (RM p.2024: "frames transmitted by the module are not stored in any MB"; Freeze-only write) -> set in the
     can1_init step-1 RMW (was cleared in 8.1).
  E3 TX ID 0x123 from MB0 (FRDM -> BeaglePlay); MB1 RX ID 0x321 (BeaglePlay -> FRDM), RXIMR1 0x1FFC_0000 unchanged.
  E4 task_can every 500 ms: launch only when the previous frame's IFLAG1 bit 0 was seen (pending flag; a launched MB0 is
     never rewritten while FlexCAN retries it); W1C bit 0 only (an unread MB1 flag survives); poll bit 0 up to 10 ms ->
     g_can_tx_ok / g_can_timeout; if IFLAG1 bit 1 -> service MB1 (CS until BUSY 0, ID, data, W1C bit 1, TIMER read)
     -> g_can_rx, CODE 0110 -> g_can_rx_ovr; g_can_tx_cs, g_can_ecr each loop. g_can_bad removed.
Files: frdmmcxn236_m33_scratch.c 730 lines CRLF, sha256 31add7ec904e36bd47aa2318b90c288ce0a81666aaba94157784951da3dc8727,
  md5 12b1277d24ecd5e7db54b2d4c6bd9632 (8.1 715 + header 3, macros +4, globals +1, can1_init RMW, task_can rewritten).
  Lines: SRXDIS 149, CTRL1_500K 152, CAN_TX_ID 159, CAN_RX_ID 160, CAN_CS_CODE 161, g_can_tx_ok 204, g_can_rx_ovr 206,
  MCR RMW 585, CTRL1 write 587, MB1 ID 589, task_can 606, launch 622-628, tx_ok 639, rx_ovr 659, vTaskDelay 663, main 667,
  can1_init() 709, vTaskStartScheduler 726.
Tutor trial build: clang 18.1.3 --target=thumbv8m.main-none-eabihf (GCC not in the sandbox), kernel from the repo, ld.lld
  -T m33_scratch.ld --gc-sections --sort-section=alignment in the IDE object order: 0 errors, 2 warnings (clang ignores
  GCC's optimize attribute on memset/memcpy); clang text 12596 / data 8 / bss 4836 (NOT the IDE's numbers).
  Host check: 0x0361_0003 -> PRESDIV 3, RJW 1, PSEG1 4, PSEG2 1, LPB 0, PROPSEG 3; 0x321 << 18 = 0x0C84_0000; 0x123 << 18 = 0x048C_0000.
Bench: J13 pin 2 CAN1_H, pin 4 CAN1_L, pin 3 GND only (pin 1 = P5V0, never wired); 120 ohm at the BeaglePlay end only
  (FRDM end = R184 + R189 split, 124 ohm). BeaglePlay: ip link set can0 type can bitrate 500000; ip -details link show can0.
Questions (one message): Q1 SRXDIS/LPB; Q2 sample-point offset vs RJW; Q3 Freeze-on-halt prediction method. Then R1-R8 locked before Build.

### 8.2 reasoning Q1-Q3 graded — session 32, 2026-12-03 00:16
Answers received 00:16 (attachment). Tutor checked every quote/section against pdftotext of RM p.1960-2110.
Q1 1/2 — content right: with MB1 = 0x321 and RXIMR1 0x1FFC_0000 our 0x123 frame matches no MB, so SRXDIS changes
  nothing; SRXDIS matters when an RX MB ID/mask covers our own TX ID; LPB 1 -> TX pin recessive, RX pin ignored ->
  candump empty. BUT both "quotes" are not the RM text: p.2024 reads "Determines whether FlexCAN can receive frames
  transmitted by itself. If 1, frames transmitted by the module are not stored in any MB, regardless of whether the MB is
  programmed with an ID that matches the transmitted frame. No interrupt flag or interrupt signal is generated due to the
  frame reception."; p.2028 reads "Configures FlexCAN to operate in Loopback mode. ... The RX CAN input pin is ignored and the
  TX CAN output goes to the recessive state (logic 1)." ("This bit defines whether ..." / "Loop Back mode" do not occur in
  the RM.) Section numbers wrong: the registers are in 52.6.2.n (52.6.2.1 = CAN memory map p.2018), not 52.6.1.2/52.6.1.3.
Q2 3/4 — values right: Tq 166.67 ns, RJW 2 Tq (333.33 ns), FRDM SP 1666.67 ns (10 Tq), offset 83.33 ns = 0.5 Tq, fits.
  Misses: decoded 0x0361_1003 (8.1 value) instead of the asked 0x0361_0003 (timing fields equal, LPB differs); cited
  "frdmmcxn236_m33_scratch_2.c line 134" ("_2" name; the macro is line 152 in 8.2, 149 in 8.1); 52.3.11.7 is
  "Protocol timing" p.1996 (not "Resynchronization"); no page.
  TUTOR CORRECTION (question framing): RJW limits how far a node shifts its OWN bit timing on a resync edge to absorb clock
  drift/phase error; a sample-point difference between two nodes is not a phase error RJW absorbs. Both nodes hard-sync on
  SOF and resync on recessive->dominant edges; each samples at its own point. What matters is that both sample points lie
  after the propagation segment and before the next edge (both do at 1666.7 / 1750 ns of 2000 ns). The user's parenthesis
  ("samples the exact same bit value") already said this.
Q3 0.6/1 — ACK no: right (Freeze on Debug mode with FRZ 1, p.1966-1967; TX recessive). g_can_rx +1, CODE 0010 FULL right
  (Table 423 p.2099 — not 52.6.2.1). Misses: TEC/state taken from ISO 11898-1:2015 12.1.4.2, a document NOT attached
  (citation rule -> 1/2 cap on that part); the rule asked "which controller it covers": our only opened rule is RM p.2035,
  which covers FlexCAN, not the BeaglePlay M_CAN; the July 2026 BeaglePlay-alone measurement (bus-off, tx 248) contradicts
  "stays 128, no Bus Off" and was not compared (logged open question, session 31). g_can_rx reason used the 8.1 logic
  ("on a valid ID and data match"); in 8.2 g_can_rx++ is unconditional after MB1 service (line 658).
Total 1.85/3. Process: answers again read as another tool's output (verbatim-looking quotes from another FlexCAN manual
  version, "_2.c", "MCXN23xRM.pdf section") — flagged once. Steps 1-2 outputs (install hash, 405 headings) not yet pasted.

### 8.2 paused at the cutoff + Phase 8 self-test issued — session 32, 2026-12-03 12:42
Install check (12:42): source/frdmmcxn236_m33_scratch.c sha256 31ADD7EC...3DC8727, 730 lines = the 8.2 file; log 699c976 pushed
  (406 headings). BeaglePlay not brought up and not wired by the 12:00 cutoff (agreed 2026-12-02 17:34) -> option B:
  8.2 NOT built, NOT run; R1-R8 issued 10:00, no predictions sent. The 8.2 .c is parked on branch can-8.2 (draft, unbuilt);
  main goes back to image 8.1 (e344d44). 8.2/8.3 resume after 6 Dec from branch can-8.2.
Phase 8 self-test (open book: log, objdump, RM; no hardware), 3 questions, 1 point each:
  Q1 Init/Freeze: (a) decode every set bit of the measured MCR 0x5981_0001 (Freeze) and 0x4081_0001 (running) with RM page;
     (b) why the MBs, RXIMR0-31, ERFFEL and the four global masks are written before HALT 0 (two RM reasons, with pages);
     (c) RM Table 414 p.2012 vs what 8.1 measured, and which reading of the RM tells you the measurement wins.
  Q2 Bit timing: 250 kbit/s from the same 24 MHz FlexCAN clock, keeping 12 Tq and the 8.0 segment split: PRESDIV, Tq (ns),
     sample point, and the CTRL1 word with LPB 0 composed from the field table (PRESDIV 31:24, RJW 23:22, PSEG1 21:19,
     PSEG2 18:16, LPB 12, PROPSEG 2:0) and back-decoded; peripheral clocks per bit vs Table 411's minimum.
  Q3 Receive + errors: (a) the p.1973 RX service steps in order and what each step prevents (one line each, p.1973/p.1981);
     (b) decode the 8.1 MB1 CS 0x0208_02F7 (CODE, SRR, IDE, RTR, DLC, TIMESTAMP; Table 423 p.2099, p.2097-2103) and say why
     SRR reads 0 although MB0 sent SRR 1; (c) the FRDM ALONE on a real bus (8.3 plan): FLTCONF and TXERRCNT after many
     unacknowledged frames (p.2035, p.2043), and why that differs from the July BeaglePlay-alone result (tx 248, bus-off).

### Phase 8 self-test graded — session 32, 2026-12-04 11:32
Answers received 2026-12-04 11:32 (attachment). Model values checked with a host decode.
Q1 0.4/1 — (a) bit list wrong: 0x5981_0001 = bits 30, 28, 27, 24, 23, 16, 0 (not "7": 0x81 sits in bits 23:16 -> bits 23
  and 16); bit 30 called "FD or mode bit" (it is FRZ, p.2020-2026, 8.0 D8); bit 23 SUPV missed; no meaning pages given
  ("RM pages beyond 219 not loaded"). 0x4081_0001 = FRZ 30, SUPV 23, IRMQ 16, MAXMB 1 (HALT/NOTRDY/FRZACK 0) — FRZ and
  SUPV not named. (b) reason 1 ~ right (p.2016 NOTE: initialise all FlexCAN memory + masks before use — parity / invalid
  access); reason 2 vague: the concrete rule is that RXIMRn (p.2059-2060), and CTRL1 LPB / MCR SRXDIS (p.2024, p.2028)
  are writable only in Freeze. (c) Table 414's claim ("Bus error" for MCR) not stated; principle (measurement wins) right.
Q2 0.6/1 — PRESDIV 7, Tq 333.33 ns, 96 clocks/bit right; CTRL1 0x0761_0003 given only in a parenthesis and the back-decode
  was of 0x0361_0003 (right decode of 0x0761_0003: PRESDIV 7, RJW 1, PSEG1 4, PSEG2 1, LPB 0, PROPSEG 3); sample point
  muddled ("NTq = 24 ... 83.33 ns/Tq" — wrong; 12 Tq, SP 10/12 = 83.33 % = 3333.3 ns); Table 411 minimum not given
  (>= 16 peripheral clocks per bit, p.2006-2007 -> 96 >= 16).
Q3 0.55/1 — (a) 4 steps in the right order and purposes right (CS until BUSY 0, read, W1C IFLAG, TIMER unlock; p.1973,
  p.1981 not cited; "line 394" wrong: 8.1 line 635). (b) decode wrong: IDE is bit 21, RTR bit 20 (= 0), DLC 19:16 = 8;
  "RTR bit 19 = 1" is DLC bit 3. Right decode: CODE 0010 FULL, SRR 0, IDE 0, RTR 0, DLC 8, TIMESTAMP 0x02F7. SRR reason
  not given (measured 8.1: SRR 0 on reception; MB0 kept SRR 1 — log 8.1 measured block). (c) FLTCONF 01, TXERRCNT 128,
  no Bus Off right; cited "prompt section" instead of p.2035 / p.2043; the July difference left open (fair: no M_CAN
  document attached; the logged inference is bit/stuff errors, not ACK errors).
Total 1.55/3. Process: the answers came from a tool that had only RM pages 1-219 loaded ("pages outside the loaded
  pages"), so every page past 219 is missing; "prompt section 4/5" is not a source. For the drill bank, use the log
  blocks and pdftotext pages.

### Phase 8 closed (Field Guide Phases 0-8) — session 32, 2026-12-04 11:32
Field Guide doc 8724fa96 rev 72 -> 76, title "Phases 0-8 in Plain Words", intro "Phase 8 (sessions 1-32)". Five sections after
  Phase 7 ("What a breakpoint costs"): CAN on the FRDM (clock-to-connector table); Freeze mode (init order, MCR 0x5981_0001 /
  0x4081_0001, Table 414 doc error); Bit timing 500 kbit/s from 24 MHz (12 Tq, 83.33 %, CTRL1 0x0361_0003 / _1003, 250k =
  0x0761_0003, 87.5 % vs 83.33 % harmless, RJW = drift); Message buffers (CS/ID/data words, send/receive/service order,
  8.1 measured MB1 0x0208_02F7, 11,278 cycles vs 115-bit frame, MB0 CS read unlocks MB1); Errors and a lone node (ECR,
  FLTCONF, ESR1 clear-on-read, p.2035 vs July tx 248; 8.2 design on branch can-8.2). Lessons "Phase 8 additions" (7) + self-test
  line; "Phase 8 numbers" (9 rows); "Phase 8 open" (5). Doc-list title rename to "Phases 0-8" on claude.ai if it still shows
  an older name. PHASE 8 CLOSED at 8.1 (option B): 8.0 3.75/4, 8.1 Q 2.3/3 + 1.5/8 (PASS), 8.2 Q 1.85/3 (not run), self-test
  1.55/3. Next: P.6 resume/LinkedIn (planned 3 Dec, now 4 Dec), P.7 fresh-clone build + docs/phase-7.md, phase-8.md + drill
  groups G/H (5 Dec, buffer used), travel 6 Dec.

### P.7 issued (docs Phases 7-8, drill groups G/H, README) — session 32, 2026-12-04 11:49
Re-plan (user, 11:44-11:49): resume/LinkedIn (P.6) moves to the very end, written once with final numbers; rest day
  wanted (cold) -> Sat 5 Dec off, Sun 6 Dec travel; 8.2 real bus and P.6 after the trip. P.7 today ("Give today's").
Files drafted by the tutor from log blocks 5229-5609 (Phase 7) and 5638-5948 (Phase 8), sent as downloads:
  docs/phase-7.md 101 lines sha256 484284a4... (D1-D12, paper numbers, CRC residue 0, 7.1 demo T1-T12 table, counters at
    the 14th reply, IDLE 109,820 cycles, 7.2 A/B/C 7.8/8.4/188.0 ms + slave 90.6 us, gaps, scores);
  docs/phase-8.md 117 lines sha256 f1668591... (clock-to-connector table, Freeze init order + MCR 0x5981_0001/0x4081_0001,
    Table 414 doc error, bit timing 12 Tq / 83.33 % / 0x0361_0003, MB words + service order, 8.1 measured table, lone-node
    rule vs July Bus Off, 8.2 design on branch can-8.2, scores);
  docs/interview_drills.md 520 lines sha256 192d8ac0... (36 -> 47 questions: G1-G5 Modbus, H1-H6 CAN; stars G3 CRC,
    H3 MCR decode, H5 CS decode = self-test misses; every CRC quoted back-checked by the tutor: BE 85 residue 0, C0 F1,
    82 C0, 01 31);
  docs/phase-6.md 119 lines sha256 d7713fd7... (+ "Next:" link to phase-7.md);
  README.md 80 lines sha256 d3708176... (intro + rows 7/8, layout: tools/mb_master.py + 47 questions, Build and run =
    image 8.1: FLASH 11192 B, RAMB 4840 B, Modbus on COM3, CAN loopback; tag rows phase-7 de94afc, phase-8 e344d44).
  Tutor link check: every relative link in README + docs resolves; de94afc and e344d44 exist.
Owed (user): install + hash check, commit, annotated tags phase-7 / phase-8 + push --tags; fresh-clone build check (new
  workspace, import the clone, build: expect text 11184 data 8 bss 4832) — may wait until after the trip.

### P.7 fresh-clone build check PASS — session 32, 2026-12-07 11:02
Clone (Git Bash, 2026-12-07 10:53): git clone https://github.com/hafeezmhd/cortex-m33-bare-metal-mcxn236.git into
  ~/Documents/cortex-m33-bare-metal-mcxn236 (the folder-name argument "fresh_clone_check" was split onto its own line
  by the paste -> git's default name used; harmless). HEAD ebfacb6.
IDE: new empty workspace C:\Users\LENOVO\Documents\ws_fresh; Import -> Existing Projects into Workspace, root = the clone,
  "Copy projects into workspace" unticked (first view = Welcome page covering the Project Explorer; closed it).
Build (Project -> Clean, Build Debug, 11:02:35): 0 errors, 0 warnings, 875 ms. Include paths resolved to the clone
  (-I"C:\Users\LENOVO\Documents\cortex-m33-bare-metal-mcxn236\source" + freertos/include + ARM_CM33_NTZ/non_secure) ->
  .cproject's ${ProjName}/workspace_loc paths are location-independent. Link line: -nostdlib --gc-sections
  --sort-section=alignment -T m33_scratch.ld -L .., objects port.o portasm.o list.o queue.o tasks.o
  frdmmcxn236_m33_scratch.o startup_m33.o (same order as the working project).
Result: FLASH 11192 B, RAMB 4840 B; text 11184 data 8 bss 4832 = image 8.1 (e344d44) exactly.
  -> The public repo builds from a clean clone with no local files. P.7 CLOSED.
Not flashed from the clone workspace. Next: switch back to the original workspace; 8.2 real bus (branch can-8.2)
  when the bench is ready; P.6 resume/LinkedIn last.

### 8.2 Part A — BeaglePlay bring-up + July Bus Off solved (TX/RX swap) — session 32, 2026-12-07 16:20 to 2026-12-08 13:03
Breadboard audit (2026-12-07 18:41 -> 2026-12-08 09:20): MCP2562 VIO (pin 5) had only its capacitor (no supply) -> now mikroBUS
  +3.3 V; a 9.91 kohm pull-up (3.3 V -> INT) with INT also tied to the USB-TTL GND removed with the INT wire; console GND
  moved to the BeaglePlay UART header G; STBY (8) GND, VSS (2) GND, VDD (3) +5 V + cap, 120 ohm across pins 6-7.
  Multimeter (unpowered): pin 1 - GND no beep, pin 5 - pin 3 no beep, pin 6 - pin 7 119 ohm.
Console: PuTTY COM4 115200 8N1 (Session -> Connection type Serial was the missing setting). Poky 5.0.19, login root.
A8 can0 at 500 kbit/s: ERROR-ACTIVE, berr 0/0. M_CAN timing: clock 80 MHz, brp 1 -> tq 12.5 ns; 1 + prop 69 + ph1 70 + ph2 20
  = 160 tq = 2000 ns; sample point 140/160 = 0.875; sjw 10 tq = 125 ns (FRDM: 83.33 %, RJW 333 ns). restart-ms 0.
A9 (BeaglePlay alone, cansend can0 321#AABBCCDD, wiring as July: mikroBUS TX -> MCP TXD pin 1, RX -> RXD pin 4):
  predicted P1 ERROR-ACTIVE, P2 0, P3 1, P4 0, no reasons (lock flag: P1/P2 vs P3 contradiction, no addendum).
  Measured: BUS-OFF, berr tx 248 rx 0, error-pass 1, bus-off 1, bus-errors 0 (berr-reporting off) = July result again.
  Grade 1/4 (P3 1/2, P4 1/2 — right values, no reasons).
A10 (no prediction sent -> ungraded): berr-reporting on + candump -e: every error = protocol-violation
  {tx-dominant-bit-error} (controller drove dominant, read recessive) + lost-arbitration at bit 0; 12 bus errors,
  13 arbit-lost, TX errors 25, error-pass 2, bus-off 2; tx 144 at the first printed frame -> 248 -> Bus Off.
  Bit errors raise TEC by 8 even when error passive -> Bus Off. NO ack errors: the node never put SOF on the bus.
  Cause (inference from July pad notes, confirmed by A11): pad 0x01d8 = MCAN0_TX = UART5_RXD (mikroBUS silkscreen "RX"),
  pad 0x01dc = MCAN0_RX = UART5_TXD (silkscreen "TX") -> the July "straight-through" wiring put MCAN0_TX into the MCP2562
  RXD OUTPUT and MCAN0_RX on its TXD input.
A11 swap (2026-12-08 ~13:00): mikroBUS RX -> MCP2562 pin 1 TXD, TX -> pin 4 RXD. Same commands (no prediction -> ungraded).
  Result: endless retries, every error = protocol-violation{{}{acknowledge-slot}} (ACK error), one per ~183 us
  (~91.5 bit times per try; inference: frame to the ACK slot + passive error flag + delimiter + intermission + suspend
  transmission), state ERROR-PASSIVE, berr tx 128 rx 0, error-pass 1, bus-off 0, bus-errors 548,927, TX errors 1,097,856.
  -> A lone node with correct wiring stops at TEC 128 (Error Passive) and never goes Bus Off — the same behaviour RM p.2035
  states for FlexCAN. OPEN QUESTION CLOSED: the July "alone -> Bus Off tx 248" was the TX/RX swap at the transceiver,
  not the lone-node rule. The memory note "straight-through per schematic" was wrong; the pad note was right.
  Still open: candump prints lost-arbitration at bit 0 after every error with no other node on the bus (driver/LEC
  reporting artefact — inference, not studied). can0 left DOWN.
Next: Part B (J13 pin 1 by multimeter), Part C (J13 2/4/3 -> MCP2562 7/6/2), then the R1-R8 issued 2026-12-03 10:00, build
  from branch can-8.2, run.

### 8.2 locked, measured + graded — REAL BUS PASS (FRDM J13 <-> BeaglePlay can0) — session 32, 2026-12-08 13:07 to 16:40
Part B (13:53-14:26): J13 is a 2x2 header (schematic sheet 11, HDR 2X2: 1 2 / 3 4) — TUTOR CORRECTION: I first said
  "4 pins in a row". Meter probes did not reach the FRDM header sockets (floating 0-0.16 V) -> male jumpers in GND/3V3
  (3.29 V). J13 vs FRDM GND: pin 1 4.74 V (P5V0 via R182 0 ohm), pin 3 0 V, pins 2/4 2.36 V (idle CAN bias); first
  reading "three pins 4.74 V" = jumper touching pin 1. On the board pins 1 and 3 are adjacent (square turned 90 deg).
Part C: J13 2 -> MCP2562 7 (CANH), 4 -> 6 (CANL), 3 -> blue GND rail, 1 open. Unpowered: pins 6-7 = 61.2 ohm
  (120 || 124 = 60.8) -> both terminations on the bus.
R1-R8 locked 15:53 (lock flags R1, R3, R5, R7 (ID vs own reason, DLC vs command), R8 (two values, vs A11, placeholder
  source); no addendum).
Build (16:04, branch can-8.2 8a1dc69, .c 31add7ec...): 0 errors / 0 warnings; FLASH 11224 B, RAMB 4844 B;
  text 11216 data 8 bss 4836 (+32 / 0 / +4 vs 8.1).
Debug: FRDM moved to another USB port -> "LinkServer not found / No probes found" (Windows showed only COM4) -> back
  to the original cable/port -> OK. BeaglePlay: can0 500 kbit/s, berr-reporting off, candump -t d can0 &.
  Stop at main 669 (8.2 lines). bp 2 = .c 663 at 0x2496; bp 3 = .c 659 at 0x2470.
First halt (bp 2): g_can_tx 1, g_can_tx_ok 1, g_can_timeout 0, g_can_cyc 11200 (CS write -> IFLAG1 bit 0 on the real bus;
  8.1 loopback to bit 1: 11278), g_can_ecr 0, g_can_tx_cs 0x0848_02F7 (INACTIVE, SRR 1, DLC 8, ts 0x02F7), g_can_iflag 0x1,
  g_assert_line 0, g_cfsr 0. The seq-0 candump line was lost (PuTTY reconnected after a USB move).
Free run (bp 2 disabled, bp 3 armed): candump "can0  123   [8]  11 22 33 44 00 00 00 DF" ... "00 00 01 19" every
  498.8 ms (BeaglePlay clock; vTaskDelay(500) + loop work > 500 ms -> FRDM FRO ~0.25 % fast — inference), no gaps,
  seq 0x100 = 00 00 01 00 (bytes 4-7 big-endian). BeaglePlay cansend can0 321#AABBCCDD -> halt at 659: g_can_rx 1,
  g_can_rx_cs 0x0204_586D (FULL, SRR 0, IDE 0, RTR 0, DLC 4, ts 0x586D), g_can_rx_id 0x0C84_0000 (0x321 << 18),
  g_can_rx_d0 0xAABB_CCDD, g_can_rx_ovr 0.
Freeze test (FRDM halted at 659): cansend can0 321#11 -> BeaglePlay ERROR-PASSIVE, berr tx 128, TX packets 1 (frame not
  delivered) -> a GDB halt freezes FlexCAN (FRZ 1, RM p.1966): no ACK while halted. OPEN QUESTION CLOSED.
  continue from 659 only reached 663 in the same pass (tutor procedure slip: no time to receive); one more continue
  (full loop): g_can_rx 2, g_can_rx_cs 0x0201_F195 (FULL, DLC 1, ts 0xF195), g_can_rx_d0 0x1100_0000; BeaglePlay TX
  packets 2, berr tx 127, state ERROR-WARNING, RX packets 283 -> the retried frame was delivered as soon as the FRDM
  resumed.
Grades: R1 0 (no prediction where the log gave a base) · R2 1 · R3 0 (11278 copied from the 8.1 RX-flag context; 11200)
  · R4 1 · R5 0 (value written, not after TX; 8.1 logged 0x0848_02F7) · R6 1 (format + bytes; seq-0 line itself not
  captured, byte order confirmed by 00 00 01 00) · R7 1/2 (rx 1, FULL, d0 right; DLC 8 vs 4, ID 0x048C_0000 vs 0x0C84_0000)
  · R8 1/2 (ERROR-PASSIVE right; tx 136 vs 128 — A11 had measured the 128 stop). Total 4/8; every miss was lock-flagged.
8.2 PASS: two-node CAN at 500 kbit/s between FlexCAN1 (FRDM, SP 83.33 %) and M_CAN (BeaglePlay, SP 87.5 %), both
  directions, ECR 0 on the FRDM, no FRDM errors over ~281 frames.

### 8.2 docs: README, docs/phase-8.md, drills H6/H7, Field Guide — session 32, 2026-12-08 16:47
After the merge (9f0a31a) and the log commit (029bd80, 413 headings) + tag phase-8.2 -> 8a1dc69 (user, 16:47, clean):
  README.md 82 lines sha256 ee13167a... (row 8: real two-node bus result, Freeze-on-halt, July cause; Build and run =
    image 8.2: FLASH 11224 B, RAMB 4844 B, J13 pins, needs a second node to ACK; tag row phase-8.2 = current main code;
    48 interview questions);
  docs/phase-8.md 138 lines sha256 3f0ef596... (Tag 8.2 line; intro; section 6 July Bus Off = TX/RX swap; section 7 =
    8.2 measured: bench, J13 2x2, 61.2 ohm, frames both ways, 11,200 cycles, BeaglePlay timing, Freeze test; open items;
    scores 8.2 predictions 4/8);
  docs/interview_drills.md 530 lines sha256 4a43c9f2... (H6 updated with the 8.2 result; NEW H7 "lone node went Bus Off —
    how did you find the cause" -> 48 questions).
Field Guide doc 8724fa96 rev 76 -> 78 (direct edits): lone-node paragraph (July cause found), "8.2: the real bus works" +
  "A debugger halt freezes FlexCAN on a live bus" paragraphs, Phase 8 numbers +2 rows, Phase 8 open list rewritten
  (238 cycles, 498.8 ms, lost-arbitration reporting, 8.3), self-test line "8.2 Q 1.85/3 + predictions 4/8 (real bus PASS)".
PHASE 8 COMPLETE (8.0, 8.1 loopback, 8.2 real bus). Remaining: P.6 resume/LinkedIn (one pass, final numbers); 8.3 optional.

### Session 32 end — 2026-12-08 17:09
User asked to continue in a new chat ("This has been too long"). Continuation prompt session 33 issued with the
  session-33 learning_log.md (= GitHub 47d4b86, 414 headings, + this block and the summary -> 416).
State: GitHub main 47d4b86 clean (414 headings); branch can-8.2 8a1dc69 merged into main by 9f0a31a; tags phase-4 ...
  phase-8, phase-8.2 (-> 8a1dc69). Image in flash = 8.2 (main .c 730 lines, sha256 31add7ec..., md5 12b1277d...); last
  launch halted at .c 663 (bp 2) -> user to Terminate (confirm at intake). BeaglePlay can0 left UP with candump in the
  background; shutdown advised: ip link set can0 down, sync, unplug USB-C. Bench wiring kept: J13 2/4/3 -> MCP2562 7/6/2,
  mikroBUS RX -> MCP2562 TXD (pin 1), TX -> RXD (pin 4), VIO pin 5 -> +3.3 V, STBY GND, 120 ohm across 6-7.
  Bench Map v298; Field Guide rev 78 "Phases 0-8". Clone folder ~/Documents/cortex-m33-bare-metal-mcxn236 and workspace
  ws_fresh may be deleted (not part of the project).
Owed at intake: replace learning_log.md with the session-33 file and commit "log: session 32 end + summary" (expect 416).
Next: P.6 resume + LinkedIn (one pass, final numbers) — user attaches the resume and the LinkedIn About/Experience text.

### Session 32 summary (2026-12-02 16:31 -> 2026-12-08 17:09; details in the blocks above)
Intake clean (403 headings, all md5s, GitHub 0186dcf). Decision A (8.2 now, cutoff 3 Dec 12:00) on the tutor's
  recommendation; 8.2 .c drafted (730 lines) + clang trial build; 8.2 Q1-Q3 1.85/3 (quotes from another FlexCAN manual,
  decoded the 8.1 CTRL1 word; tutor correction: RJW absorbs drift, not a sample-point difference). Cutoff passed with the
  BeaglePlay not up -> option B: 8.2 parked on branch can-8.2; Phase 8 self-test 1.55/3; Field Guide Phases 0-8 (rev 76).
  Re-plan (user): resume/LinkedIn moved to the very end; rest day 5 Dec, travel 6 Dec. P.7: docs/phase-7.md, phase-8.md,
  drill groups G/H (47 Qs), README, tags phase-7/8 (ebfacb6); fresh-clone build PASS 7 Dec (= image 8.1 exactly).
  8.2 Part A (7-8 Dec): breadboard audit (VIO unpowered, stray INT pull-up, console GND) fixed; BeaglePlay alone still
  Bus Off tx 248 (A9 1/4); candump -e showed tx-dominant-bit-error at bit 0 -> TX/RX swapped at the MCP2562 -> after the
  swap: ACK errors only, Error Passive tx 128, never Bus Off -> July question CLOSED. Part B: J13 = 2x2 header (tutor
  correction: "4 pins in a row"), meter via jumpers; Part C: 61.2 ohm bus. 8.2 run: build text 11216, frames both ways,
  ECR 0, TX flag 11,200 cycles, Freeze-on-halt CONFIRMED (BeaglePlay Error Passive while the FRDM was halted, delivered
  on resume); predictions 4/8 (every miss lock-flagged). Merged to main, tag phase-8.2, docs + drills H6/H7 (48 Qs) +
  Field Guide rev 78. PHASE 8 COMPLETE. Tutor slips: J13 shape; 8.2 step 7 continue from 659 ended in the same pass;
  Q2 RJW framing. Process slips (user): commands run in the clone folder (push rejected, undone); FRDM on another USB port
  -> probe not found; A10/A11 run without predictions. Commits 3298283, 2e3392e, 699c976, f0d5a34, 8a1dc69 (branch),
  1f5e95d, ebfacb6, c864982, 687a717, 9f0a31a, 029bd80, 47d4b86. Bench Map v287 -> v298.

### Session 33 intake (2026-12-08 17:25)
Log: learning_log.md 6,098 lines, LF only, newline at EOF, sha256 70961a52ea4a0d48db63c227ce2032213f1992618bd72adc29a360c154cd3dd1,
  md5 ff150ac17e3c1b79562164b895ffca48 = the session-33 file. 416 "###" headings, all at column 1, no duplicates, no indented "###".
  "^### Session 32" = 3 (intake 5834, end 6069, summary 6082 = last block, once); "^### 8.2" = 6; "^### Phase 8" = 2; "^### P.7" = 2.
  First 6,067 lines sha256 92718a40ff75900e308e480fbeb84e718190874723b08c781fa0aea6105fbf8b, 414 headings = GitHub 47d4b86 (tutor clone).
Sources = image 8.2: frdmmcxn236_m33_scratch.c 730 lines CRLF md5 12b1277d24ecd5e7db54b2d4c6bd9632 / sha256 31add7ec...;
  startup_m33.S 150 CRLF md5 80597389d9e13023d4ce6099ece1e29c / sha256 4a5586a2...a878e2; m33_scratch.ld 45 newlines CRLF,
  md5 83f60f7ff0b472dccfacf54545d00f1c; FreeRTOSConfig.h 84 LF md5 7d9e1b3f81ece5b8cca051d0d1811667 / sha256 5e810ec2...;
  tools/mb_master.py (repo) sha256 4c73c3a1ab4b671fb09b8cec1ee3c45f0e89bd79e5f8a2a95b840e25caad8551.
  Repo copies of .c, .S, .ld = the attachments after CRLF -> LF.
GitHub: HEAD = origin/main 47d4b86, 414 headings; branch can-8.2 8a1dc69 still on GitHub (merged); annotated tags phase-4 -> 6375ed1,
  phase-5 -> 2a202a9, phase-6 -> 31d7b5a, phase-7 -> de94afc, phase-8 -> e344d44, phase-8.2 -> 8a1dc69.
  Owed: commit "log: session 32 end + summary" (expect 416), then this block (expect 417).
Bench Map v299 -> v300 (intake result). Open: debug session Terminated?, Breakpoints view empty?, BeaglePlay shut down?;
  P.6 inputs (current resume + LinkedIn About/Experience text).

### Log repair — session 33, 2026-12-08 18:07
At intake, cp ~/Documents/learning_log.md copied an OLD file (the session-31 log: sha256 a92ca20d..., 394 headings) over the
  repo log; the sha256 check printed a92ca20d... (expected 70961a52...) and the count 394 (expected 416), but the commit ran
  anyway: 1ddc7b2 "log: session 32 end + summary" (443 deletions) + 2b1db67 "log: session 33 intake" (+16) were pushed.
  GitHub's log was truncated to 395 headings between those commits and this repair.
Repair: the tutor rebuilt the full file = the session-33 attachment (70961a52..., 416) + the session-33 intake block + this
  block -> 418 headings; committed as a new commit (pushed history not rewritten).
Lesson: when a hash or count check does not match, STOP before git commit. Give every downloaded log a session-specific name
  (Documents already holds older learning_log.md copies).

### P.6 resume + LinkedIn CLOSED — session 33, 2026-12-09 13:10 to 2026-12-10 12:27
Inputs: current resume (Mohammed_Hafiz_Resume.docx), LinkedIn headline/About, old pre-Transight resume (reference only).
Working doc: "Resume and LinkedIn — Mohammed Hafiz (P.6)" (Claude Docs, https://claude.ai/artifact/P9eQ16SBeaTDg7mGkDpRnk).
Corrections to the old resume (user-confirmed): experience 3.5+ years (not 4); CAN at Transight only on the modem side
  (EC200U frames -> JSON), no bus/controller claim; eSIM work owned (AT handling, failover, SIM lock, EC200U integration);
  RA2L1-EC200U link = existing company UART frame protocol (used, not designed); FOTA extended + post-restart crash fixes
  (not written from scratch); TLS = server verification only; railway client unnamed; security-gateway and keyword-spotting
  projects dropped; BeaglePlay kept as the Yocto CAN bring-up only (GPIO driver unfinished, left out); M.Tech 2012-2014;
  "Earlier: GIS and research roles, 2014-2018" (generic); Aug 2018 - Oct 2022 not on the resume (spoken answer prepared).
Every project number traced to the repo docs / log (70 / 250 cycles, 19200 8E1, 90.6 us, 7.8 vs 188.0 ms, 500 kbit/s 12 Tq
  83.33 %, ~280 frames ECR 0, 48 drills).
Deliverable: Mohammed_Hafiz_Resume.docx / .pdf built on the user's own Word template (2 pages, single column, no tables,
  text boxes or headers; pdftotext order checked; metadata title/author set). India-only: Germany version removed from the
  doc (recoverable from its history), Bengaluru dropped from the resume at the user's request; "Available immediately".
LinkedIn: new headline (+ FOTA), About, Transight entry, Featured + Projects entry for the repo; upload steps given.
Next: interview prep, one topic per session (story; Transight deep-dive; Cortex-M/FreeRTOS drills; CAN + Modbus/RS-485;
  Embedded Linux refresher; IIoT/MQTT/TLS; behavioural + mock).

### Session 33 end — 2026-12-10 13:17
User asked to continue in a new chat ("This has been too long"). Continuation prompt session 34 issued with learning_log_s34.md
  (= GitHub d9d786f, 418 headings, + P.6 closed block + this block + the summary -> 421). The file has a session-specific name
  because ~/Documents holds older learning_log.md copies (cause of the 8 Dec slip).
State: GitHub main d9d786f clean (418 headings) unless the user already appended the P.6 block (then 419). Image 8.2 in flash, debug
  session Terminated, Breakpoints view empty, BeaglePlay shut down (user, 8 Dec 18:10). No source change in session 33.
Career deliverables: Mohammed_Hafiz_Resume.docx / .pdf (India, 2 pages, ATS-checked, built on the user's template); LinkedIn
  headline/About/Transight/Featured text in the doc "Resume and LinkedIn — Mohammed Hafiz (P.6)"
  (https://claude.ai/artifact/P9eQ16SBeaTDg7mGkDpRnk). Bench Map v303.
Interview prep started: resume-driven technical questions, area 1 (Transight send path), question 1 issued, no answer yet.
Owed at intake: cp ~/Documents/learning_log_s34.md learning_log.md, check sha256 + 421, commit "log: P.6 closed + session 33 end + summary".

### Session 33 summary (2026-12-08 17:25 -> 2026-12-10 13:17; details in the blocks above)
Intake clean (416 headings, all md5s, GitHub 47d4b86, tags). Log slip: cp ~/Documents/learning_log.md copied an OLD session-31 log
  (a92ca20d..., 394); the hash/count mismatch was printed but the commits ran and were pushed (1ddc7b2, 2b1db67) -> repaired with a
  full rebuilt file (d9d786f, 418, sha256 1baeba02...). Tutor slip: expected "+459" insertions, real 484. Bench closed (Terminated,
  BP empty, BeaglePlay off). Plain-words recap of Phases 0-8 + bench diagram; why stop at 8.2; CAN interview gaps (arbitration,
  error types, interrupts, CAN FD, CANopen/J1939); BeaglePlay side = SocketCAN commands, no code. Past chats found: ESP32 MQTT
  (PubSubClient, HiveMQ public 1883, then HiveMQ Cloud TLS 8883 with setInsecure() — cert verification never fixed).
  P.6: resume + LinkedIn rebuilt with the user's facts (3.5+ yrs; CAN only modem-side at Transight; eSIM owned; FOTA extended;
  railway client unnamed; gateway + KWS projects dropped; BeaglePlay = Yocto CAN bring-up; Earlier GIS line; gap off the resume,
  spoken answer drafted); India only (Germany removed); Bengaluru dropped; ATS check. User chose resume-driven technical prep
  before general prep. Commits 1ddc7b2, 2b1db67, d9d786f. Bench Map v299 -> v303.

### Session 34 intake (2026-12-10 13:55 -> commit 2026-12-12 11:13)
learning_log_s34.md: 6,166 lines, LF, newline at EOF, sha256 2f4d21c2... / md5 6c27da6e...; 421 headings at column 1, no
  duplicates; "^### Session 33" 3 (summary last, once), "^### P.6" 1, "^### Log repair" 2; first 6,124 lines = GitHub d9d786f
  (418, sha256 1baeba02..., tutor clone). The second attachment learning_log.md = the d9d786f copy (not used).
Sources = image 8.2: .c 730 12b1277d..., .S 150 80597389..., .ld 45 83f60f7f..., FreeRTOSConfig.h 84 7d9e1b3f...; tags
  phase-4 ... phase-8.2 on GitHub.
User (Git Bash, project root, main): cp learning_log_s34.md -> sha256 2f4d21c2... and 421 checked BEFORE the commit ->
  a5770ce "log: P.6 closed + session 33 end + summary" (+42 = 6,166 - 6,124), pushed, status clean. Session-33 lesson applied.
Bench Map v305. Interview prep area 1 (Transight send path) Q1 re-asked: "Walk me through how one GPS record goes from your
  device to the server."

### Interview prep area 1 (Transight send path) — session 34, 2026-12-17 11:07 to 17:15
Revision sheet: Claude Docs doc "Interview revision sheet — Mohammed Hafiz" (https://claude.ai/artifact/17eN9rcqhEDYpvBM2BJYee),
  one section per area; area 1 complete, Q1–Q4 + Q6 agreed, Q5 (TLS) folded into Q1/Q2/Q6.
Facts confirmed by the user (new truth constraints): GPS = separate Quectel L89 GNSS -> UART -> EC200U (spare UART; one UART
  is debug); RA2L1 restarts the whole device if it hangs (plus PWRKEY power-on, spare GPIOs, work split); railway upload hourly
  ("ping"), other trackers continuous; railway firmware = variant of the legacy app, JSON built on the device in the railway's
  format, NO batch packets; protocol per client: railway MQTTS, a state pollution-control board HTTPS with no certificate
  (client stated it), most products plain HTTP/TCP, rarely MQTT; railway MQTTS = MUTUAL TLS, written by the user (colleagues
  made small changes later); store-and-forward + PPFS + SPI flash driver pre-existing (not his code); history erased only after
  the server acknowledgment; LIFO default (customers want the current position), FIFO per client.
Source files read by the tutor (company code, copyright Transight; nothing copied into the sheet or the repo): legacy app
  (JSON on device, batch <= 10, history saved last-to-first), new packet-sender task (per-destination format: ASCII for
  government/emergency, binary for others; peek-then-delete after ACK; PPFS partitions by packet class with per-destination
  read positions), railway MQTT client (connect-publish-disconnect per send, QoS 1, keep-alive 60 s, packet timeout 10 s,
  3 retries, persistent session, no LWT, SNI on; downlink commands -> IPC to RA2L1: NavIC on/off, eSIM profile switch, FOTA URL).
Corrections to earlier claims: "real time" -> hourly for railway; "Winbond APIs" -> in-house SPI flash driver; "3 partitions per
  server" -> partitions per packet class; "server verification only" -> mutual TLS (resume understates it).
Improvement points (user's own code): TLS ignores not-trusted/expired/future certificate errors (likely clock at boot); failed
  publish freed without retry and result flag read before the callback; keys compiled into firmware.
Security note: the MQTT file contained real private keys and certificates; tutor quoted none; user advised not to share it,
  to delete the upload/chat when done, and that rotating leaked keys is standard practice (his call to tell Transight).
Privacy: a real server-side packet (IMEI, vehicle number, phone number) was pasted; kept out of the sheet.
Owed: resume TLS line -> mutual TLS (resume doc P9eQ16SBeaTDg7mGkDpRnk), on the user's go. Next: area 2 (eSIM, AT, failover, SIM lock).

### Session 34 end — 2026-12-18 10:57
User asked to continue in a new chat ("This has been too long"). Continuation prompt session 35 issued with learning_log_s35.md
  (= GitHub 5d88740, 422 headings, + the area-1 block + this block + the summary -> 425).
State: GitHub main 5d88740 "log: session 34 intake" (422) clean; the area-1 block (s34_area1.md) was issued but not yet committed
  -> it is inside learning_log_s35.md. Image 8.2 still in flash; no source or board change in session 34. Bench Map v306.
Career documents: revision sheet "Interview revision sheet — Mohammed Hafiz" (https://claude.ai/artifact/17eN9rcqhEDYpvBM2BJYee,
  doc id 00ed7d4b-a33f-4933-8f15-b6545c2da1cb, body node 86790746-c13d): area 1 complete, areas 2–9 pending blocks. Resume doc
  (https://claude.ai/artifact/P9eQ16SBeaTDg7mGkDpRnk): TLS wording changed to mutual TLS (resume bullet + LinkedIn entry),
  2026-12-17 18:48; the user still has to carry the change into his .docx/.pdf and live LinkedIn.
Owed at intake: cp ~/Documents/learning_log_s35.md learning_log.md, check sha256 + 425, commit "log: session 34 area 1 + end + summary".

### Session 34 summary (2026-12-10 13:55 -> 2026-12-18 10:57; details in the blocks above)
Intake clean (421, all md5s, GitHub d9d786f); intake commits a5770ce (421) and 5d88740 (422) — hash and count checked BEFORE each
  commit (session-33 lesson applied). Break 12–16 Dec (personal). Interview prep area 1 (Transight send path) done on 17 Dec:
  Q1 walk-through (first attempt ~25 s, no names, no ownership, "real time" risk) -> agreed 7-point answer; follow-up why an MCU
  (PWRKEY power-on, whole-device restart on hang, work split, spare GPIOs) and why the L89 goes to the EC200U (spare UART); Q2
  MQTTS vs HTTPS = client-specific; Q3 store-and-forward (live packets in RAM, history in SPI flash under PPFS, erase only after
  ACK, LIFO default) scoped to standard trackers — railway had no batch packets; Q4 packet content and why JSON (a real server
  packet checked: 272 chars, 54 fields, XOR checksum incl. '$' = 0x6D, ~8 s fix-to-server); Q6 MQTT from the source: connect per
  send, QoS 1, keep-alive 60 s, persistent session, no LWT, mutual TLS written by the user, downlink commands -> IPC (NavIC,
  eSIM profile switch, FOTA URL); improvement points (TLS ignores not-trusted/expired/future, publish failure not retried, keys
  compiled in). Company source files shared by the user (legacy app, packet-sender task, railway MQTT client) — copyright
  Transight, one with real private keys: nothing quoted or copied; user advised. Resume TLS line -> mutual TLS. Commits a5770ce,
  5d88740. Bench Map v305 -> v306.

### Session 35 intake

- Date: 2026-12-18 to 2026-12-22.
- learning_log_s35.md verified: sha256 bffbb68bc0f93ad46039ee194669df7a9843e7200d267d35ade8f750eac48e69, 6,226 lines, 425 "###" headings, 0 duplicates, 0 CR, newline at EOF. First 6,177 lines match GitHub 5d88740.
- Owed commit done by Hafiz: fe89f14 "log: session 34 area 1 + end + summary". GitHub copy re-checked after the commit: 425 headings, sha256 bffbb68b..., PASS.
- Lesson repeated: paste the sha256 and grep checks BEFORE committing, not after.
- Sources verified unchanged: frdmmcxn236_m33_scratch.c (730 lines), startup_m33.S (150), m33_scratch.ld, FreeRTOSConfig.h (84), core_cm33_sdk26.6.h (3245).
- Resume and LinkedIn: mutual TLS wording for the railway MQTTS link carried into the resume PDF and LinkedIn; both checked (PDF stays 2 pages; LinkedIn description 1,588 characters).
- Revision sheet: truth rule now allows "mutual TLS" for the railway link; Q1 "words to avoid" no longer lists it.
- Resume doc: SIM lock is now described as a firmware lock that detects a replaced eSIM chip by its ICCID and suspends service (not "hardware"). Still owed by Hafiz: carry that bullet into the .docx/PDF (keep 2 pages) and LinkedIn.

### Interview prep area 2

Area 2 (eSIM, AT commands, failover, SIM lock) is complete: Q1-Q6 agreed and recorded in the revision sheet, 21-22 Dec 2026.

- Q1 What the eSIM work was: plastic SIM replaced by multi-profile eSIM; cellular state machine for registration, profile switching and vendor swap/revert; firmware SIM lock.
- Q2 How AT commands were driven: OpenCPU RIL calls on the 2G MC20/M66 (separate cellular task with a message loop), QuecOpen APIs plus a raw-AT wrapper on the 4G EC200U; sequences first tested by hand in QCOM with a tester, then wrapped into per-activity functions.
- Q3 Failover: a switch is triggered after about 5 minutes unregistered (configurable) or repeated send failures; switching only between the two enabled profiles; sending paused during a switch; data kept by store-and-forward in flash meanwhile. Known gap: if both networks are weak it keeps switching every 5 minutes; a longer back-off would have been better. Forced switch available over server, SMS and UART (written by Hafiz).
- Q4 SIM lock: ICCIDs learned on first boot; with the lock on, a non-matching ICCID turns off the subscription, which stops the government-server route an AIS-140 device needs. Unlock by command restores the apps, saves config, restarts, and re-maps flash partitions. Off on most devices; enabled by FOTA for troublesome clients.
- Q5 MC20/M66 to EC200U: same menu path, different STK commands (raw toolkit responses vs AT+QSTKGI / AT+QSTKRSP); STK-enable check added at start-up; profile recognised by ICCID prefix instead of SPN (SPN unreliable on 4G, found by trial); landed-profile check lost in the port. EC200U-CN for AIS-140 in India, EU for clients abroad (Omantel, Ncell planned).
- Q6 Bug story: vendor's STK sequence gave a network AT error and no profile change; found by two people trying orderings in QCOM; cause was step order; confirmed manually on four devices, then in automatic firmware switching on the same four; caught before release.

Corrections made during the area (Hafiz's first answers vs the code):
- "Threshold 12": the failover trigger is a 300 s timeout; 12 is 12 x 5 s in the first-boot ICCID collection.
- "Restarting with CFUN is the switch": the STK sequence is the switch; CFUN is the modem refresh after it.
- "Jumps to the third profile": it switches between the two enabled profiles.
- "Hardware SIM lock": it is a firmware lock.
- "If none of the CCIDs match, run the collection state machine": that runs when the stored list is incomplete (first boot).
- "The STK sequence is the same on both platforms": the menu path is the same; the commands differ.

Improvement points to name if asked "what would you change?" (found on code review, not hit in the field):
- The SIM-lock ICCID check joins three "not equal" tests with OR, so with the lock on a genuine chip also fails; it should be "matches none".
- The first-boot wait stores whatever ICCID is active even if the switch failed; learn ICCIDs at the factory or bench instead.
- An operator check compares strings with == (pointers, not text).
- The EC200U port drops the landed-profile check and some per-command result checks.
- The unlock path does not directly restore the tracking app's mode.
- Back-off when both networks are weak, instead of switching every 5 minutes.

Security note: Hafiz shared company source files to settle facts. Only what each question needed was read; no company code, keys, server addresses or personal data were copied into the sheet, resume doc, this log or the repo. The railway client stays unnamed.

Next: Area 3, one question at a time.
