---
document_type: asic_ip_design_specification
document_id: "FPT-WDT-SPEC"
title: "WDT Hardware Design Specification"
ip_name: "WDT"
version: "2.1"
status: "Draft for user review — not approved; RTL update required"
language: "English"
rtl_rules: "WDT_RTL_Naming_Rule.md, version 1.1"
csr_spec: "WDT_CSR.xlsx"
---

# WDT Hardware Design Specification

> Revision 2.1 is a draft that updates the approved v2.0 target. It sets both clocks to 600 MHz, adds the user decisions of 2026-12-25, resolves contradictions found in v2.0 and adds module specifications. The supplied `rtl/` directory is unchanged and remains the as-built baseline; it does not implement this target. Waveforms come from a cycle model of this specification, not from RTL simulation. Open points are in [section 20](#20-assumptions-dependencies-and-decisions). The v2.0 files are kept in `archive/spec_v2.0/`.

## Document map

1. [Purpose, scope, and product context](#1-purpose-scope-and-product-context)
2. [Normative references and precedence](#2-normative-references-and-precedence)
3. [Requirements and traceability](#3-requirements-and-traceability)
4. [Features and configurations](#4-features-and-configurations)
5. [Architecture](#5-architecture)
6. [External interfaces and ports](#6-external-interfaces-and-ports)
7. [Clock, reset, and power](#7-clock-reset-and-power)
8. [Parameters and elaboration configurations](#8-parameters-and-elaboration-configurations)
9. [Data representation and arithmetic](#9-data-representation-and-arithmetic)
10. [Detailed functional behavior](#10-detailed-functional-behavior)
11. [Register and programming model](#11-register-and-programming-model)
12. [Error handling and recovery](#12-error-handling-and-recovery)
13. [Performance, power, and area](#13-performance-power-and-area)
14. [RTL implementation contract](#14-rtl-implementation-contract)
15. [Verification specification](#15-verification-specification)
16. [DFT and testability](#16-dft-and-testability)
17. [Physical design and timing integration](#17-physical-design-and-timing-integration)
18. [Security, safety, and reliability](#18-security-safety-and-reliability)
19. [Requirement-to-verification traceability](#19-requirement-to-verification-traceability)
20. [Assumptions, dependencies, and decisions](#20-assumptions-dependencies-and-decisions)
21. [Glossary](#21-glossary)
22. [References used to shape this template](#22-references-used-to-shape-this-template)

## 1. Purpose, scope, and product context

### 1.1 Purpose and scope

The WDT monitors a programmable 32-bit down-counter. A real first timeout sets a sticky raw cause and, when enabled, asserts the interrupt. If the real timeout is not serviced before the next expiration, the WDT can raise an active-high reset request, which stays high until the WDT itself is reset. Software independently controls the watchdog engine and its interrupt output and injects an interrupt cause for test. An external lock protects the configuration but never blocks a service or a reload.

**Included:** APB programming/readback, APB-to-WDT CDC, watchdog enable, timeout service, standardized interrupt enable/raw/status/injection registers, reset request held until reset, reload register, external configuration lock, pending and lock status, and software-controlled halt.

**Excluded:** SoC reset distribution, firmware scheduling, APB base decode, live processor-debug indication, clock generation, monitoring of `i_wdt_clk` (done by another IP of the SoC, REQ-CLK-001), and recovery after resetting only one domain.

The target changes are specified here for a later RTL update. This revision changes no RTL source.


### 1.2 Deployment assumptions

| Item | Specification |
|---|---|
| Target SoC / product class | Assumed embedded controller with an APB control plane; exact product not supplied |
| Technology / library | ASIC standard cells; the signoff DFF branch (`VLSIT_SIGNOFF`) uses SC7P5T_DFFRQX4_CSC20L. Library delay data and corners are not supplied |
| Workload | Software configures, enables, services, reads status and clears first-timeout state |
| Clocks | `i_wdt_pclk` 600 MHz and `i_wdt_clk` 600 MHz, from independent asynchronous sources (user, 2026-12-25) |
| Security | No external PPROT; `i_wdt_other_unlock` gates configuration writes after synchronization. It should come from the SYSREG of the block that integrates the WDT; default unlocked (ASM-022) |
| Dependencies | APB requester, independent APB/WDT clocks, coordinated reset control, WDT clock source, a clock monitor for `i_wdt_clk` in another IP and signoff DFF library |

### 1.3 Feature summary

| Feature ID | Feature | Required / optional | Target behavior | Requirements |
|---|---|---|---|---|
| FEAT-001 | 32-bit down-counter and software reload | Required | Controlled by independent `WDT_EN` | REQ-FUNC-001/002 |
| FEAT-002 | Standard interrupt control and status | Required | Separate enable, raw, masked status, and injection registers | REQ-IRQ-001/002 |
| FEAT-003 | Two-stage timeout response | Required | First real timeout sets IRQ cause; an unserviced later timeout may request reset | REQ-FUNC-003/004 |
| FEAT-004 | Reset request held until reset | Required | `o_wdt_rst` stays high until `i_wdt_rst_n` is asserted | REQ-FUNC-005 |
| FEAT-005 | APB access with CDC handshake | Required | APB/WDT clocks may be asynchronous | REQ-IF-001, REQ-CDC-001 |
| FEAT-006 | Software-controlled halt | Optional use | `DBGEN` directly halts the counter | REQ-FUNC-006 |
| FEAT-007 | External configuration lock | Optional use | A configuration write while unlock is low is rejected with PSLVERR; W1C and reload are always accepted | REQ-CSR-001, REQ-CSR-004 |
| FEAT-008 | Pending and lock status | Required | Two read-only bits in `wd_dbg_stat` | REQ-OBS-002 |


### 1.4 Real-world applications of the features

The product that uses this IP is not named yet. The CMS32F030x microcontroller is a reference for the function only: it has a 32-bit watchdog down-counter, but its watchdog clock is 40 kHz (REF-006). The values below are calculated for the 600 MHz clock of this IP.

| Feature ID | Named application / example | Need | Typical value at 600 MHz | Failure if wrong | Requirements | Source |
|---|---|---|---|---|---|---|
| FEAT-001 | Embedded control unit, CMS32F030x class | Detect a stalled firmware service loop | 1 s interval: LOAD = 599,999,999 (0x23C345FF); longest interval 7.158 s | A stalled loop stays undetected, or a healthy loop is reported | REQ-FUNC-001 | ASM-001, ASM-014 |
| FEAT-002 | Same control unit | Warn firmware after the first missed interval | One level interrupt per unserviced timeout | Firmware loses its recovery window | REQ-FUNC-003, REQ-IRQ-001 | ASM-001 |
| FEAT-003 | Same control unit | Recover through a SoC reset after the second missed interval | 2 s with a 1 s interval | A hung system stays hung | REQ-FUNC-004 | ASM-001 |
| FEAT-004 | Same control unit | The SoC reset controller must not miss the request | A level that is held until the reset; any controller clock works, 26 MHz in this project | A missed request leaves a hung system, because the counter has stopped | REQ-FUNC-005, REQ-RESET-002 | ASM-007, ASM-015, ASM-023 |
| FEAT-005 | Same control unit | Keep the watchdog running when the APB clock stops | 2 asynchronous 600 MHz domains; 10 to 11 APB wait cycles | Unsynchronized crossings corrupt requests or read data | REQ-IF-001, REQ-CDC-001/002 | User, 2026-12-25 |
| FEAT-006 | Debug-capable control unit | Stop the watchdog during debug | DBGEN 0 or 1; no live debug pin | The watchdog resets the system at a breakpoint | REQ-FUNC-006 | ASM-006 |
| FEAT-007 | Control unit with SoC-managed register lock | Reject configuration writes while unlock is low, but keep the service path open | One level input, two synchronizer stages per domain | An accidental write disables the watchdog | REQ-CSR-001, REQ-CSR-004 | ASM-016, ASM-024 |
| FEAT-008 | Same control unit | Tell a real timeout from an injected one, and explain a rejected write | Two status bits | Software takes the wrong recovery action | REQ-OBS-002 | ASM-027 |

## 2. Normative references and precedence

### 2.1 Normative references

| Ref ID | Document / revision | Clauses | Notes |
|---|---|---|---|
| REF-001 | Arm AMBA APB Protocol Specification IHI 0024 Issue D; APB4 feature set is Issue C | §§3.1–3.4; Appendix A | Protocol authority; APB5-only additions excluded. Local copy: C:/Users/PC/.codex/skills/vlsit-asic-ip-microspec/reference/md_doc/vlsit_apb_amba_apb_ihi0024d.md |
| REF-002 | Supplied FTEL_CDC_WDT_Hardware_Design_Specification_v1.2.docx.pdf | §§2, 4–9 | Legacy intent; superseded by RTL on conflicts; confidential source not reproduced |
| REF-003 | WDT_RTL_Naming_Rule.md v1.1, this directory | Entire file | User-selected rule derived from this RTL |
| REF-004 | IEEE 1800-2017 SystemVerilog | Synthesizable subset | Language reference |
| REF-005 | WDT_CSR.xlsx, this directory | Configuration/register sheets | Normalized map; not a replacement for custom legacy CSR RTL |
| REF-006 | CMS32F030x User Manual V1.53, vendor Chinese manual | §3.2 | Reference clock/application scale, not normative: https://www.mcu.com.cn/uploads/img1/tupian/%E6%89%8B%E5%86%8C%E4%B8%8B%E8%BD%BD/CMS32F030x%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C_V1.53.pdf |
| REF-008 | APB-CSR-Generator v3.7, commit a5ec92e (2026-11-24), https://github.com/nguyenquanicd/APB-CSR-Generator | APB4 asynchronous profile, register event sideband | Generates the CSR RTL from REF-005; behavior in 11.4 was read from RTL generated from the v2.1 workbook |
| REF-007 | OpenTitan AON Timer Technical Specification 2.1.0 and programmer guide | Watchdog overview and programming | Architecture comparison only: https://opentitan.org/book/hw/ip/aon_timer/ |

### 2.2 Source-of-truth and conflict handling

**Naming rule:** `WDT_RTL_Naming_Rule.md`, version 1.1. Module names use the prefix `m_vlsit_`, as in the supplied RTL (user decision, 2026-12-25).

1. Arm IHI 0024 defines APB protocol behavior; this IP uses the documented APB4 profile with full-word writes.
2. This HDS v2.1 defines the target behavior for a future implementation. Its explicit target decisions take precedence over the supplied RTL snapshot.
3. The files under `rtl/` are the as-built reference. They currently use `CNT_EN`, `INTEN`, `RESDIV`, `wd_raw_stat`, `wd_int_mask_stat`, and `wd_int_clr`; those do not implement the new target CSR model.
4. The legacy v1.2 HDS is not authoritative where it conflicts with the supplied RTL or this target HDS.
5. `WDT_CSR.json` and `WDT_CSR.xlsx` describe the target register model. They are not a statement that the current RTL already implements it.
6. `REF-003`, not the default microspec naming rule, governs future names.


## 3. Requirements and traceability

These requirements define the target implementation. The supplied RTL does not satisfy them until it is updated. A *commit* is the WDT clock edge at which the CSR updates a register for an accepted write. An *expiration* is a WDT cycle in which the counter is 0, `WDT_EN=1`, `DBGEN=0`, no reload is being applied and no reset has been requested.

| Requirement ID | Requirement | Source | Config | Verification |
|---|---|---|---|---|
| REQ-FUNC-001 | The WDT shall use a 32-bit unsigned down-counter. An accepted `wd_cnt_ld` write shall reload the live counter from the new LOAD value one WDT period after the commit, also while `DBGEN=1`. The reload shall suppress an expiration in the same cycle and shall not clear the raw cause or the pending state. The same rules shall apply to a reload through `wd_cnt_rld` (REQ-CSR-004). | User, 2026-12-25; ASM-013, ASM-017, ASM-021 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-FUNC-002 | `WDT_EN=0` shall stop timeout counting, hold the counter at LOAD, clear the pending state and preserve the raw cause. Enabling shall start a full interval of LOAD + 1 WDT periods. | Approved v2.0 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-FUNC-003 | An expiration without a pending timeout shall set the raw cause and the pending state and reload the counter. | Approved v2.0 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-FUNC-004 | An expiration with a pending timeout and `RESEN=1`, without a service in the same cycle, shall request a reset once and stop the counter until `i_wdt_rst_n` is asserted. The interrupt enable shall not affect this. With `RESEN=0` the counter shall reload and the cause and pending state shall remain. | Approved v2.0; ASM-017 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-FUNC-005 | `o_wdt_rst` shall rise one WDT period after the reset request and shall stay high until `i_wdt_rst_n` is asserted. No register write shall end or shorten it. | User, 2026-12-25; ASM-023 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-FUNC-006 | `DBGEN=1` shall stop the decrement and suppress expirations. LOAD reload and W1C service shall still act. No live debug input is defined. | Approved v2.0; ASM-017 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-IRQ-001 | The IRQ registers shall provide a `timeout` field at the same bit position for enable (`rw`), raw (`w1c`), masked status (`ro`) and injection (`rw`). Status shall equal raw AND enable. `o_wdt_int` shall be the registered status, one WDT period later. | Approved v2.0; ASM-018 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-IRQ-002 | A rising edge of the injection field shall set the raw cause only. It shall not change the counter or the pending state. | Approved v2.0 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-CSR-001 | A write to a configuration register (`wd_cnt_ld`, `wd_cnt_ctrl`, `wd_irq_en`, `wd_irq_inj`) shall update state only when the synchronized `i_wdt_other_unlock` is high in the APB SETUP phase. While it is low, the write shall be rejected with PSLVERR and shall change no state. Writes to `wd_irq_raw` and `wd_cnt_rld`, and all reads, shall not depend on the unlock. | User, 2026-12-25; ASM-016, ASM-024 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-CSR-002 | W1C of the raw cause while a timeout is pending (a *service*) shall clear the raw cause and the pending state and reload the counter. W1C without a pending timeout shall clear the raw cause only. A hardware set in the same cycle shall win over the clear. | Approved v2.0 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-CSR-003 | A service in the same cycle as an expiration shall prevent the reset request. The expiration shall be recorded as a new first timeout: raw cause and pending state stay set and the counter reloads. | User, 2026-12-25 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-CSR-004 | A write of 1 to `wd_cnt_rld.reload` shall reload the live counter from the stored LOAD value, with the same timing and priority as a `wd_cnt_ld` write. It shall not change LOAD, the raw cause or the pending state. A write of 0 shall have no effect. The field shall read 0. | User, 2026-12-25; ASM-024, ASM-026 | CFG-WDT-TGT-2P1 | Simulation, formal |
| REQ-IF-001 | An accepted APB access shall complete only after the WDT-domain operation has finished. PSLVERR shall identify rejected accesses. | REF-001 §§3.1, 3.4 | CFG-WDT-TGT-2P1 | APB checker |
| REQ-IF-002 | PADDR shall be a 16-bit local byte address; the SoC shall supply base decode externally. | Approved v2.0 | CFG-WDT-TGT-2P1 | Integration |
| REQ-CDC-001 | Every single-bit crossing shall use a two-stage synchronizer. Address, write data and control bundled with a request shall stay stable until its acknowledge. | Approved v2.0 | CFG-WDT-TGT-2P1 | CDC, simulation |
| REQ-CDC-002 | Read data shall be captured in a WDT-domain register before the read acknowledge is sent and shall stay stable until the APB domain has captured it. No WDT-domain signal shall enable an APB-domain register without synchronization. | Finding in the supplied RTL, section 14.4 | CFG-WDT-TGT-2P1 | CDC, simulation |
| REQ-RESET-001 | The SoC shall assert both reset inputs together and release each synchronously to its clock. | User, 2026-11-14 | CFG-WDT-TGT-2P1 | RDC, reset test |
| REQ-RESET-002 | The SoC reset controller shall capture and hold a request from `o_wdt_rst` and shall then assert both WDT reset inputs. | User, 2026-12-25 | CFG-WDT-TGT-2P1 | Integration |
| REQ-CLK-001 | The SoC shall monitor `i_wdt_clk` with a clock monitor in another IP. The WDT shall contain no clock-failure detector. When `i_wdt_clk` stops, the monitor shall first raise an interrupt. If `i_wdt_clk` does not recover within a time limit, it shall request a system reset without software help. The time limit shall be measured with a clock that is independent of `i_wdt_clk`. | User, 2026-12-25; ASM-028 | CFG-WDT-TGT-2P1 | Integration |
| REQ-ERR-001 | Misaligned and unmapped addresses shall return PSLVERR without updating state. | Approved v2.0 | CFG-WDT-TGT-2P1 | APB error test |
| REQ-OBS-001 | `wd_cnt_val` shall return a coherent counter sample; the raw cause shall be independent of the interrupt enable. | Approved v2.0 | CFG-WDT-TGT-2P1 | Simulation |
| REQ-OBS-002 | `wd_dbg_stat.timeout_pending` shall return the pending state. `wd_dbg_stat.locked` shall return 1 when the unlock, synchronized to the WDT domain, is low. Both fields shall be read-only. | User, 2026-12-25; ASM-027 | CFG-WDT-TGT-2P1 | Simulation |
| REQ-PPA-001 | The IP shall meet 600 MHz on `i_wdt_pclk` and on `i_wdt_clk`, with at most 12 logic levels between two registers in each domain. | User, 2026-12-25 | CFG-WDT-TGT-2P1 | Synthesis, STA |
| REQ-RULE-001 | Names in the HDS and diagrams shall follow `WDT_RTL_Naming_Rule.md`. | User | All | Review |

## 4. Features and configurations

| Configuration ID | State | Enabled | Interfaces / widths | Notes |
|---|---|---|---|---|
| CFG-RTL-1P3 | Supplied baseline | Existing APB waits/CDC, counter, legacy timeout IRQ/reset, lock | APB 16-bit address/32-bit data; separate clocks | As-built only; not the target configuration |
| CFG-WDT-TGT-2P1 | Target of this draft | Independent WDT/IRQ enables, standardized IRQ register group, reset request held until reset, reload register, configuration lock, injection | Same APB and top-level ports; separate clocks | RTL update required before implementation claims |

Target control behavior:

- `WDT_EN` controls counting and timeout reset. `IRQ_EN` only masks the interrupt output/status.
- A raw cause remains pending when `IRQ_EN=0`; enabling the IRQ later exposes it. If WDT is disabled while raw is set and `IRQ_EN=1`, `o_wdt_int` remains high until software clears the raw cause.
- A real timeout cause and the internal pending state are distinct. Disabling WDT clears the pending state but preserves the raw cause for software diagnosis.
- W1C on a real raw cause services the watchdog; injection alone never changes WDT counting.
- The old `INTEN`, `CNT_EN`, `RESDIV`, and `WD_INT_CLR` programming model is retired in the target map.
- `PSTRB` remains tied high; sparse writes remain unsupported.


## 5. Architecture

The hierarchy of the supplied RTL is preserved, except that `m_vlsit_wdt_rst_pulse` is merged into `m_vlsit_wdt_int_rst` (ASM-029). The diagrams in this revision show the target connections.

### 5.1 Functional paths

1. The APB SETUP phase captures address and write data in the APB domain. Address errors and the write lock are decided in this phase.
2. Read and write requests cross into the WDT domain through two-stage synchronizers.
3. The WDT domain commits a write once, or captures the read data in a WDT-domain register.
4. The acknowledge returns through a synchronizer. The APB domain then captures the stable read data and asserts PREADY.
5. Counter, timeout, interrupt and reset-request logic use `i_wdt_clk` only.
6. `o_wdt_rst` goes to the SoC reset controller, which resets both WDT domains (REQ-RESET-002).

### 5.2 Block diagram

![Target structure of m_vlsit_wdt_top](figures/wdt_top_function_diagram.svg)

*Figure 5-1. Target structure of `m_vlsit_wdt_top`. Editable source: [wdt_top_function_diagram.drawio](figures/wdt_top_function_diagram.drawio), [data](figures/wdt_top_function_diagram_spec.json).*

### 5.3 Other diagrams

- [Wrapper boundary](figures/wdt_top_diagram.svg) ([draw.io](figures/wdt_top_diagram.drawio), [data](figures/wdt_top_diagram_spec.json)).
- [Watchdog core](figures/wdt_core_diagram.svg) ([draw.io](figures/wdt_core_diagram.drawio), [data](figures/wdt_core_diagram_spec.json)).
- Function-block diagrams of the leaf modules are in the module specifications of section 14.2.

### 5.4 Invariants

| ID | Invariant | Requirement |
|---|---|---|
| INV-001 | Until a reset is requested, a pending timeout implies that the raw cause is set. | REQ-FUNC-003, REQ-CSR-002 |
| INV-002 | Injection never changes the counter or the pending state. | REQ-IRQ-002 |
| INV-003 | At most one reset request occurs between two assertions of `i_wdt_rst_n`. | REQ-FUNC-004 |
| INV-004 | After a reset request the counter value does not change until `i_wdt_rst_n` is asserted. | REQ-FUNC-004 |
| INV-005 | One accepted APB write commits exactly once. | REQ-CDC-001 |
| INV-006 | After a reset request `o_wdt_rst` stays high until `i_wdt_rst_n` is asserted. | REQ-FUNC-005 |

## 6. External interfaces and ports

### 6.1 Interface summary

| ID | Type/revision | Role | Direction | Clock | Required | Config |
|---|---|---|---|---|---|---|
| IF-APB | AMBA APB4 profile, IHI 0024 Issue D document / Issue C features | Completer | Request/response | i_wdt_pclk | Yes | All |
| IF-WDOG | Custom watchdog control/status | SoC control in; IRQ/reset out | Both | i_wdt_clk; unlock async at pin | Yes | All |

### 6.2 Top-level port table

| Port | Direction | Width | Meaning | Clock domain | Signal type | Reset/idle | Sampling |
|---|---|---:|---|---|---|---|---|
| i_wdt_pclk | Input | 1 | APB clock | APB | Clock | No reset value | Rising edge |
| i_wdt_preset_n | Input | 1 | Active-low APB reset | APB | Reset | 0 | Async assert; SoC sync release |
| i_wdt_clk | Input | 1 | WDT clock | WDT | Clock | No reset value | Rising edge |
| i_wdt_rst_n | Input | 1 | Active-low WDT reset | WDT | Reset | 0 | Async assert; SoC sync release |
| i_wdt_other_unlock | Input | 1 | External unlock of the configuration registers: 1 = unlocked, 0 = locked. Should be connected to a SYSREG field of the block that integrates the WDT | Asynchronous | Level | Default 1 (unlocked), set by the SYSREG reset value; 0 blocks configuration writes | Two-stage synchronizer in the APB domain, used in the SETUP phase; a second one in the WDT domain for the status bit |
| i_wdt_apb_paddr | Input | 16 | Local APB byte address | APB | data (address) | No fixed idle value | Stable through completion |
| i_wdt_apb_psel | Input | 1 | APB select | APB | level (control) | 0 idle | APB setup/access |
| i_wdt_apb_penable | Input | 1 | APB access phase | APB | level (control) | 0 outside access | Setup then access |
| i_wdt_apb_pwrite | Input | 1 | APB direction | APB | level (control) | No fixed idle value | Stable through completion |
| i_wdt_apb_pwdata | Input | 32 | APB write data | APB | data | No fixed idle value | Stable through completion |
| o_wdt_apb_prdata | Output | 32 | APB read data | APB | data | 0 on reset | Valid with completion |
| o_wdt_apb_pready | Output | 1 | APB completion / wait control | APB | level (ready) | 0 on reset | Low while CDC pending |
| o_wdt_apb_pslverr | Output | 1 | APB error response | APB | level (error) | 0 on reset | Valid with PREADY |
| o_wdt_int | Output | 1 | Registered copy of `wd_irq_sts.timeout` | WDT | Level | 0 on reset | One WDT period after the status |
| o_wdt_rst | Output | 1 | Active-high reset request | WDT | Level | 0 on reset | Registered; high until `i_wdt_rst_n` is asserted |

**Write-unlock connection.** `i_wdt_other_unlock` should be connected to a 1-bit field in the system registers (SYSREG) of the block that integrates the WDT IP. The reset value of this field is 1, so the WDT is unlocked by default and software can program it after reset. Software writes 0 to the field to lock the WDT configuration and 1 to unlock it. A W1C of `wd_irq_raw` and a reload through `wd_cnt_rld` work in both states. The field belongs to the integrating block and is not part of the WDT register map; its name and address are defined there. The WDT has no internal default for this pin, so the pin must not be left open (ASM-022).

PSTRB and PPROT are not wrapper ports. The CSR PSTRB input is tied to `4'b1111`, so partial writes are not supported. Bit 1 of the CSR PPROT input carries the local address error (section 11.3); no external privilege attribute is received.

### 6.3 APB timing

| Case | Wait cycles at 600/600 MHz | Response |
|---|---|---|
| Accepted read or write | 10 to 11 | Data or update, no error |
| Configuration write while locked | 0 | PSLVERR, no update |
| Misaligned or unmapped address | 0 | PSLVERR |

The requester holds PADDR, PWRITE and PWDATA while PREADY is 0 (REF-001 §3.1). The wait count comes from a cycle model of the generated request/acknowledge logic with random clock phase. Each of the four synchronizer passes can add one more cycle when a flop resolves late. If the WDT clock runs slower than the APB clock, the wait grows to about 4 to 6 WDT periods.

## 7. Clock, reset, and power

### 7.1 Clock domains

| Domain | Clock | Frequency | Relationship | Reset |
|---|---|---|---|---|
| CLK-APB | `i_wdt_pclk` | 600 MHz (1.667 ns) | Asynchronous to CLK-WDT | `i_wdt_preset_n` |
| CLK-WDT | `i_wdt_clk` | 600 MHz (1.667 ns) | Asynchronous to CLK-APB; independent source | `i_wdt_rst_n` |

The equal nominal frequency gives no phase relationship. The WDT keeps counting when `i_wdt_pclk` stops. There is no clock gating, power-good, retention or clock-failure detector. If `i_wdt_clk` stops, the counter stops and an APB access to the WDT holds PREADY low without limit, so the WDT cannot protect the system. In this project another IP monitors `i_wdt_clk` (REQ-CLK-001). It raises an interrupt first and requests a system reset if the clock does not recover in time. The reset is needed because the processor can be blocked on an APB access to the WDT and then cannot handle the interrupt. The 32-bit counter toggles at 600 MHz while enabled; a slower WDT clock would lower power and lengthen the maximum interval (ASM-014).

### 7.2 Clock-domain crossings

| Crossing ID | From → to | Signals | Structure | Verification |
|---|---|---|---|---|
| CDC-001 | APB → WDT | Read request, write request | Level request, two-stage synchronizer each | CDC, TEST-002/003 |
| CDC-002 | WDT → APB | Read acknowledge, write acknowledge | Two-stage synchronizer each | CDC, TEST-002/003 |
| CDC-003 | APB → WDT | Address, write data, byte mask; PADDR and PWDATA bit 0 into the event decode | Bundled data, stable from the SETUP phase to PREADY and qualified by the synchronized write request | CDC, max-delay constraint |
| CDC-004 | WDT → APB | Read data (32 bits) | Captured in the WDT domain; bundled with the acknowledge | CDC, max-delay constraint, TEST-016 |
| CDC-005 | Asynchronous → APB | `i_wdt_other_unlock` | Two-stage synchronizer in the APB domain | CDC, TEST-010 |
| CDC-006 | Asynchronous → WDT | `i_wdt_other_unlock` | Separate two-stage synchronizer in the WDT domain, for `wd_dbg_stat.locked` only | CDC, TEST-021 |

### 7.3 Reset

| Reset ID | Port | Assertion | Deassertion | Scope |
|---|---|---|---|---|
| RST-APB | `i_wdt_preset_n` | Active-low, asynchronous | Synchronous to `i_wdt_pclk`, by the SoC | APB-domain state |
| RST-WDT | `i_wdt_rst_n` | Active-low, asynchronous | Synchronous to `i_wdt_clk`, by the SoC | Registers, counter, timeout and reset-request state |

The SoC asserts both resets together. Reset of one domain during a transfer is not supported.

**Reset loop.** After a reset request the counter stays stopped until `i_wdt_rst_n` is asserted, so the SoC must reset the WDT itself (REQ-RESET-002). Asserting `i_wdt_rst_n` also clears `o_wdt_rst` at once. The SoC reset controller must therefore store the request before it resets the WDT, and it must set the length of the system reset itself. 

**Request capture.** The reset controller runs at 26 MHz (38.46 ns), asynchronous to the WDT clock, and samples `o_wdt_rst` through its own synchronizer. Because `o_wdt_rst` stays high until the WDT is reset, the controller cannot miss it and no minimum width applies (ASM-023). If the SoC never asserts `i_wdt_rst_n`, `o_wdt_rst` stays high and the WDT stays stopped. When the reset is asserted, `o_wdt_rst` falls, but the synchronizer of the controller can still hold the old value. The controller should therefore accept a new request only after it has sampled `o_wdt_rst` low; otherwise one request can cause two resets.

A direct combinational path from `o_wdt_rst` to `i_wdt_rst_n` would let the request clear itself and create a glitch. It is not allowed.

## 8. Parameters and elaboration configurations

The supplied wrapper is fixed at `PARA_APB_ADDR_WIDTH=16`, `PARA_APB_DATA_WIDTH=32`, and `PARA_WD_DATA_WIDTH=32`. Its legacy `PARA_RESDIV_WIDTH` and `PARA_RESDIV_MAX` support only the as-built power-of-two pulse encoding and are removed from the target behavior. The target has no pulse-width setting, neither as a parameter nor as a register field (ASM-023, ASM-025).

Leaf parameters do not make the complete hierarchy safely width-generic.


## 9. Data representation and arithmetic

The counter and LOAD are unsigned. With the WDT frequency $f=600$ MHz and LOAD value $L$:

$$
T_{timeout}=\frac{L+1}{f}
$$

| Quantity | Field value | Result at 600 MHz |
|---|---|---|
| Timeout | L = 0 | 1.667 ns; a reset follows one period after the first timeout, so this value is not usable with `RESEN=1` |
| Timeout | L = 599,999 (0x000927BF) | 1 ms |
| Timeout | L = 599,999,999 (0x23C345FF) | 1 s |
| Timeout | L = 0xFFFFFFFF | 7.158 s, the longest interval |

Choose L larger than the worst-case time that software needs to service the interrupt. The hardware part of a service (APB SETUP to commit) is 3.3 ns to 5.0 ns after the SETUP phase at 600/600 MHz.

## 10. Detailed functional behavior

### 10.1 Modes

- **Disabled:** `WDT_EN=0`; the counter is held/reloaded at `WD_CNT_LD`, the pending state is cleared, and raw IRQ causes are preserved.
- **Counting:** `WDT_EN=1` and `DBGEN=0`; count decrements and reloads at timeout.
- **Halted:** `DBGEN=1`; the count holds regardless of processor debug state. A LOAD write, a `wd_cnt_rld` write or a service still reloads it.
- **Real timeout pending:** the first expiration sets the raw cause and the pending state. The interrupt output depends only on `IRQ_EN`.
- **Stopped:** after a reset request the counter holds its value until `i_wdt_rst_n` is asserted.
- **Injection-only cause:** software injection sets raw IRQ cause but does not set the pending state or affect the counter.
- **Reset request:** a later real expiration while a timeout is pending and `RESEN=1` raises `o_wdt_rst`. It stays high until `i_wdt_rst_n` is asserted, also if `WDT_EN` or `RESEN` is cleared.

The timeout state has no encoded FSM; it is two flags (pending, stopped). The diagram shows their behavior while `i_wdt_rst_n` is high.

```mermaid
stateDiagram-v2
    [*] --> Disabled
    Disabled --> Counting: WDT_EN = 1
    Counting --> Disabled: WDT_EN = 0
    Counting --> Pending: expiration / set raw, reload
    Pending --> Counting: service / clear raw, reload
    Pending --> Disabled: WDT_EN = 0 / keep raw
    Pending --> Pending: expiration with service, or RESEN = 0 / keep raw, reload
    Pending --> Stopped: expiration, RESEN = 1, no service / raise o_wdt_rst
    Stopped --> [*]: i_wdt_rst_n asserted
```

**Counter priority.** The first true condition in a WDT cycle decides the next counter value.

| Priority | Condition | Next counter value |
|---|---|---|
| 1 | `i_wdt_rst_n` low | 0xFFFFFFFF |
| 2 | Reset requested in this or an earlier cycle | Hold |
| 3 | `WDT_EN=0` | LOAD |
| 4 | Reload strobe (`wd_cnt_ld` or `wd_cnt_rld` write) | LOAD |
| 5 | Service | LOAD |
| 6 | `DBGEN=1` | Hold |
| 7 | Counter is 0 | LOAD |
| 8 | Otherwise | Counter − 1 |

**Simultaneous events.**

| Events in one cycle | Result | Requirement |
|---|---|---|
| Expiration with pending timeout, and service | No reset; raw and pending stay set; reload | REQ-CSR-003 |
| Counter is 0, and reload strobe | No expiration; reload; raw and pending unchanged | REQ-FUNC-001 |
| First expiration, and W1C of an injected cause | Raw and pending set; reload | REQ-CSR-002 |
| Injection edge, and W1C | Raw stays set | REQ-CSR-002 |


### 10.2 Operations

| ID | Operation | Trigger | Target result | Requirement |
|---|---|---|---|---|
| OP-001 | Reset | Both reset inputs asserted | State reset; outputs low | REQ-RESET-001 |
| OP-002 | Program/enable | Unlocked APB writes | Load/control update in WDT domain; enable last | REQ-CSR-001, REQ-FUNC-001 |
| OP-003 | Read counter/status | APB read | Current count and CSR status returned after CDC wait | REQ-OBS-001 |
| OP-004 | First real timeout | Enabled count expires, no pending real timeout | Raw cause and pending state set; counter reloads | REQ-FUNC-003 |
| OP-005 | Service real timeout | W1C raw timeout cause | Raw and pending state clear; counter reloads | REQ-CSR-002 |
| OP-006 | Disable watchdog | `WDT_EN` clears | Counter reloads; pending clears; raw causes persist | REQ-FUNC-002 |
| OP-007 | Second timeout | Real timeout remains unserviced through next expiration | `RESEN` requests reset; count stops | REQ-FUNC-004 |
| OP-008 | Reset request | Second timeout with `RESEN=1` | `o_wdt_rst` high until `i_wdt_rst_n` is asserted | REQ-FUNC-005 |
| OP-009 | Interrupt injection | Injection field rises | Raw cause sets; counter and pending unchanged | REQ-IRQ-002 |
| OP-010 | APB error / locked configuration write | Bad address, or unlock low | PSLVERR; no state change | REQ-ERR-001 / REQ-CSR-001 |
| OP-011 | Reload | Write 1 to `wd_cnt_rld.reload`, locked or unlocked | Counter reloads from LOAD; raw cause, pending and LOAD unchanged | REQ-CSR-004 |


### 10.3 Confirmed waveform plan

The user confirmed WF-001 to WF-010 for v2.0 on 2026-11-14. Revision 2.1 redraws all of them from a cycle model of this specification and adds WF-011 and WF-012, because several v2.0 figures did not match the APB protocol or the registered outputs. The user confirmed WF-001 to WF-012 on 2026-12-25. After that, WF-007, WF-009 and WF-012 were redrawn and WF-013 was added for ASM-023 and ASM-024; these four wait for user review.

| Waveform ID | Function / operation | Scenario | Figure / source |
|---|---|---|---|
| WF-001 | OP-001 reset release and first transfer | Success | [SVG](figures/wf001_reset_cdc.svg), [JSON](figures/wf001_reset_cdc.json) |
| WF-002 | OP-003 APB read | Success with waits, WDT-domain capture | [SVG](figures/wf002_apb_read_wait.svg), [JSON](figures/wf002_apb_read_wait.json) |
| WF-003 | OP-002 APB write | Success with waits, one commit | [SVG](figures/wf003_apb_write_wait.svg), [JSON](figures/wf003_apb_write_wait.json) |
| WF-004 | OP-002 LOAD reload and timeout interval | Success | [SVG](figures/wf004_counter_readback.svg), [JSON](figures/wf004_counter_readback.json) |
| WF-005 | OP-004/OP-006 first timeout, late IRQ enable, disable | Raw cause kept | [SVG](figures/wf005_first_timeout_irq.svg), [JSON](figures/wf005_first_timeout_irq.json) |
| WF-006 | OP-005 service | Recovery | [SVG](figures/wf006_clear_interrupt.svg), [JSON](figures/wf006_clear_interrupt.json) |
| WF-007 | OP-007/OP-008 second timeout, `o_wdt_rst` held until reset | Reset request | [SVG](figures/wf007_second_timeout_reset.svg), [JSON](figures/wf007_second_timeout_reset.json) |
| WF-008 | REQ-FUNC-006 halt with LOAD write | Corner case | [SVG](figures/wf008_debug_halt.svg), [JSON](figures/wf008_debug_halt.json) |
| WF-009 | OP-010 locked configuration write, address errors, then an accepted write | Error | [SVG](figures/wf009_lock_and_errors.svg), [JSON](figures/wf009_lock_and_errors.json) |
| WF-010 | OP-009 injection and its W1C | No reload | [SVG](figures/wf010_irq_injection.svg), [JSON](figures/wf010_irq_injection.json) |
| WF-011 | REQ-CSR-003 service at the second expiration | Same-cycle corner case | [SVG](figures/wf011_w1c_second_expiry.svg), [JSON](figures/wf011_w1c_second_expiry.json) |
| WF-012 | REQ-FUNC-001 LOAD write with a pending timeout | Pending kept, later reset | [SVG](figures/wf012_load_pending.svg), [JSON](figures/wf012_load_pending.json) |
| WF-013 | OP-011 reload while locked | Lock blocks LOAD, not the reload | [SVG](figures/wf013_locked_reload.svg), [JSON](figures/wf013_locked_reload.json) |

![W1C in the same cycle as the second expiration](figures/wf011_w1c_second_expiry.svg)

*Figure 10-1. WF-011: a service in the expiration cycle prevents the reset and keeps the cause.*

![LOAD write with a pending timeout](figures/wf012_load_pending.svg)

*Figure 10-2. WF-012: a LOAD write does not acknowledge the first timeout, so the next expiration requests a reset.*

![Reload while locked](figures/wf013_locked_reload.svg)

*Figure 10-3. WF-013: while locked, a write to `wd_cnt_ld` is rejected, but a reload through `wd_cnt_rld` is accepted.*

### 10.4 Latency summary

| Event | Observable result | Latency |
|---|---|---|
| APB SETUP phase ends | Register commit | 2 to 3 WDT periods (3.3 ns to 5.0 ns) |
| `wd_cnt_ld` commit | Counter shows the new LOAD value | 1 WDT period after LOAD updates |
| `wd_cnt_rld` commit | Counter shows LOAD | 1 WDT period after the commit |
| Counter is 0 | Raw cause and status set | 1 WDT period |
| Status changes | `o_wdt_int` changes | 1 WDT period |
| Second expiration | `o_wdt_rst` rises | 1 WDT period |
| `i_wdt_rst_n` asserted | `o_wdt_rst` falls | Asynchronous |
| Injection field rises | Raw cause set | 1 WDT period |

## 11. Register and programming model

### 11.1 CSR workbook

| Item | Specification |
|---|---|
| Workbook | `WDT_CSR.xlsx` |
| JSON source | `WDT_CSR.json` |
| Sheet | `ASYNC_CSR` |
| Clock model | Asynchronous CSR: APB `i_wdt_pclk`; register/core `i_wdt_clk` |
| Profile | APB, 32-bit data, 16-bit local address, full-word writes |
| Workbook module | `m_vlsit_wdt_csr` (custom WDT naming rule) |
| CSR RTL generator | APB-CSR-Generator v3.7, commit a5ec92e (REF-008) |
| Register event sideband | 1; the workbook row was missing in v2.0 and is added in v2.1. Without it the generator omits `o_reg_wr_en` |
| `PARA_ASYNCHRONOUS` | 1 in the WDT wrapper; APB `i_wdt_pclk`, register/core `i_wdt_clk` |
| Register prefix | `wd` |
| IRQ register group | `wd_irq_en`, `wd_irq_raw`, `wd_irq_sts` (masked status), `wd_irq_inj`; matching `timeout` field at bit 0 |

The workbook and JSON define the **target** register model, not the existing CSR RTL. The conventional register suffix `_sts` names the masked status register. `wd_irq_raw.timeout` is `w1c`; the three corresponding fields use `rw`, `ro`, and `rw` access respectively. Software clears a real timeout cause by W1C, which also services the watchdog. The separate `WD_INT_CLR` register is removed from the target map.


### 11.2 Software sequences

The IP has no DMA. It supports six operating modes, each with its own sequence below. Configuration writes need `i_wdt_other_unlock` high for at least three APB cycles before the SETUP phase. A W1C of `wd_irq_raw` and a write to `wd_cnt_rld` do not need it. `wd_cnt_ctrl` holds three fields, so software writes the complete value: `(dbgen << 3) | (wdt_en << 2) | resen`.

#### 11.2.1 Common programming overview

```mermaid
flowchart TD
    S01["S01 [M] Release both resets"] --> S02["S02 [M] Make sure write unlock is high"]
    S02 --> S03["S03 [M] Write timeout interval"]
    S03 --> S04["S04 [M] Write RESEN, WDT_EN = 0"]
    S04 --> S05["S05 [O] Enable interrupt, when used"]
    S05 --> S06["S06 [M] Set WDT_EN = 1"]
    S06 --> S07{"S07 [M] Timeout cause set?"}
    S07 -- "No" --> S08["S08 [M] Reload before the interval ends"]
    S08 --> S07
    S07 -- "Yes" --> S09["S09 [O] Read diagnostics"]
    S09 --> S10["S10 [M] W1C the raw cause to service"]
    S10 --> S07
    S07 -- "Not serviced in time, RESEN = 1" --> S11["S11 [M] SoC captures o_wdt_rst and resets the WDT"]
    S11 --> S01
```

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| S01 | Release both resets | M | SoC reset | N/A: reset pins | Release each reset synchronously to its clock after both clocks are stable. |
| S02 | Make sure write unlock is high | M | `i_wdt_other_unlock` = 1 | N/A: SYSREG field of the integrating block | Allows configuration writes. The field is 1 after reset; write 1 only if software locked the WDT before. |
| S03 | Write timeout interval | M | APB write | `wd_cnt_ld.load` = L | Interval is (L + 1) / 600 MHz. |
| S04 | Write RESEN | M | APB write | `wd_cnt_ctrl.resen`, `wd_cnt_ctrl.wdt_en` = 0 | Sets the reset behavior before counting starts. |
| S05 | Enable interrupt | O | APB write | `wd_irq_en.timeout` = 1 | Used by the interrupt modes; skip it for polling. |
| S06 | Start the watchdog | M | APB write | `wd_cnt_ctrl.wdt_en` = 1, other fields as in S04 | A full interval starts. |
| S07 | Check the timeout cause | M | `o_wdt_int` or APB read | `wd_irq_raw.timeout` | 1 means that the first interval was missed. |
| S08 | Reload | M | APB write | `wd_cnt_rld.reload` = 1 | Restarts the interval, also while locked. It does not acknowledge a cause that is already set. |
| S09 | Read diagnostics | O | APB read | `wd_cnt_val.cnt_val`, `wd_irq_sts.timeout` | Shows the time that is left before the reset. |
| S10 | Service the timeout | M | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Clears the cause and the pending state and reloads the counter. |
| S11 | System reset | M | `o_wdt_rst` | N/A: hardware action | The SoC stores the request and asserts both WDT resets. |

#### 11.2.2 Initialization

**Scope and prerequisites:** Brings the WDT from reset to counting, for every mode. Both clocks run and both resets are released.

**Limitations:** Do not write `resen` while the watchdog counts.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| I01 | Check the version | O | APB read | `wd_version.major` = 0x1 | Confirms the register model. |
| I02 | Make sure write unlock is high | M | `i_wdt_other_unlock` = 1 | N/A: SYSREG field of the integrating block | The field is 1 after reset. If software locked the WDT, write 1 and wait three APB cycles before the first write. |
| I03 | Write the interval | M | APB write | `wd_cnt_ld.load` = L | Use 0x23C345FF for 1 s. |
| I04 | Write the reset policy | M | APB write | `wd_cnt_ctrl.resen`; `wdt_en` = 0, `dbgen` = 0 | Keeps the watchdog stopped. A write to this register replaces all fields. |
| I05 | Clear an old cause | M | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Removes a cause kept from an earlier disable. |
| I06 | Set the interrupt enable | M | APB write | `wd_irq_en.timeout` = 0 or 1 | Selects polling or interrupt. |
| I07 | Read back | O | APB read | `wd_cnt_ld.load`, `wd_cnt_ctrl`, `wd_dbg_stat.locked` | A locked configuration write returns PSLVERR, so the read is only an extra check. |
| I08 | Start | M | APB write | `wd_cnt_ctrl.wdt_en` = 1, other fields unchanged | The first interval starts. |
| I09 | Lower write unlock | O | `i_wdt_other_unlock` = 0 | N/A: SYSREG field of the integrating block | Protects the setup; without this step the WDT stays unlocked. Reload (`wd_cnt_rld`) and service (W1C) still work while locked, so the lock can stay on during operation. |

#### 11.2.3 Interrupt service

**Scope and prerequisites:** Handles `o_wdt_int` after the first timeout. `wd_irq_en.timeout` = 1.

**Limitations:** With `resen` = 1, step V04 must commit before the counter reaches 0 again.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| V01 | Enter the handler | M | `o_wdt_int` = 1 | N/A: interrupt pin | Level interrupt; it stays high until V04. |
| V02 | Confirm the cause | M | APB read | `wd_irq_sts.timeout` = 1; `wd_dbg_stat.timeout_pending` | Leave the handler if the status is 0. Pending 1 means a real timeout; pending 0 means an injected cause, or a real one kept after a disable. |
| V03 | Read the time left | O | APB read | `wd_cnt_val.cnt_val` | Decide whether a recovery can finish. |
| V04 | Service | M | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Clears the cause and reloads the counter. |
| V05 | Confirm | M | APB read | `wd_irq_raw.timeout` = 0 | Still 1 means that a new timeout occurred in the same cycle. Repeat V04. |
| V06 | Skip the service | O | N/A: no access | N/A: no register access | If the system cannot recover, do nothing; the next expiration requests a reset. |

#### 11.2.4 Direct Memory Access

Not applicable. The IP is a register-controlled timer and has no memory interface, DMA request or data buffer.

#### 11.2.5 Mode 1: interrupt, then reset

**Scope and prerequisites:** The normal protection mode. Initialization with `resen` = 1 and `wd_irq_en.timeout` = 1.

**Limitations:** The time from hang to reset is up to two intervals.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| A01 | Reload in the service loop | M | APB write | `wd_cnt_rld.reload` = 1 | Repeat before each interval ends. |
| A02 | Handle a first timeout | O | `o_wdt_int` | Sequence 11.2.3 | Only when an interval was missed. |
| A03 | Reset after a second timeout | O | `o_wdt_rst` | N/A: hardware action | Only when A02 did not finish in time. |

#### 11.2.6 Mode 2: polling with reset

**Scope and prerequisites:** For software without a watchdog handler. Initialization with `resen` = 1 and `wd_irq_en.timeout` = 0.

**Limitations:** A missed interval is visible only by reading the raw cause. If software only reloads and never clears the cause, the next missed interval causes a reset (Figure 10-2).

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| B01 | Reload | M | APB write | `wd_cnt_rld.reload` = 1 | Once per loop. |
| B02 | Read the cause | M | APB read | `wd_irq_raw.timeout` | Once per loop. |
| B03 | Service a missed interval | O | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Only when B02 returned 1. |

#### 11.2.7 Mode 3: interrupt only

**Scope and prerequisites:** For periodic supervision without a system reset. Initialization with `resen` = 0 and `wd_irq_en.timeout` = 1.

**Limitations:** A hung processor is not recovered. More than one missed interval sets the cause only once.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| C01 | Wait for a timeout | M | `o_wdt_int` | N/A: interrupt pin | The counter reloads by itself at each expiration. |
| C02 | Service | M | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Clears the cause; the counter reloads at this moment. |

#### 11.2.8 Mode 4: debug halt

**Scope and prerequisites:** Stops the watchdog during software debug. The watchdog is counting.

**Limitations:** D01 and D04 need the configuration unlocked. `dbgen` halts in every processor state; there is no debug input. Clear it before release.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| D01 | Halt | M | APB write | `wd_cnt_ctrl.dbgen` = 1, other fields unchanged | The counter holds its value. |
| D02 | Confirm | O | APB read | `wd_dbg_stat.dbg_stat` = 1 | Reads back the control bit. |
| D03 | Give a full interval | O | APB write | `wd_cnt_rld.reload` = 1 | Reloads the held counter. |
| D04 | Resume | M | APB write | `wd_cnt_ctrl.dbgen` = 0, other fields unchanged | Counting continues from the held value. |

#### 11.2.9 Mode 5: interrupt self-test

**Scope and prerequisites:** Tests the interrupt path without a real timeout. `wd_irq_raw.timeout` = 0 and `wd_irq_inj.timeout` = 0.

**Limitations:** E01, E02 and E05 need the configuration unlocked. Injection cannot test the reset path. Do not start it with a real timeout pending, because E04 would then also service that timeout.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| E01 | Enable the interrupt | M | APB write | `wd_irq_en.timeout` = 1 | Opens the mask. |
| E02 | Inject | M | APB write | `wd_irq_inj.timeout` = 1 | The rising edge sets the raw cause. |
| E03 | Check | M | `o_wdt_int`, APB read | `wd_irq_sts.timeout` = 1 | Confirms the interrupt path. |
| E04 | Clear | M | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Clears the cause without a counter reload. |
| E05 | Rearm | M | APB write | `wd_irq_inj.timeout` = 0 | Needed before the next injection. |

#### 11.2.10 Mode 6: stop and reconfigure

**Scope and prerequisites:** Stops the watchdog or changes its setup. No reset has been requested.

**Limitations:** The configuration must be unlocked (S02). The system has no watchdog protection between F01 and F05.

| No. | Step | Option (M/O) | Interface | CSR | Description |
|---|---|---|---|---|---|
| F01 | Stop | M | APB write | `wd_cnt_ctrl.wdt_en` = 0, other fields unchanged | Clears the pending state; the raw cause stays. |
| F02 | Clear the cause | O | APB write | `wd_irq_raw.timeout` = 1 (W1C) | Only when the raw cause is set. |
| F03 | Write the new interval | O | APB write | `wd_cnt_ld.load` = L | The stopped counter follows LOAD. |
| F04 | Write the new reset policy | O | APB write | `wd_cnt_ctrl.resen`; `wdt_en` = 0 | Safe while stopped. |
| F05 | Start again | O | APB write | `wd_cnt_ctrl.wdt_en` = 1, other fields unchanged | A full interval starts. |

### 11.3 CSR connection to the design

| CSR port | Connection | Purpose |
|---|---|---|
| `o_wd_cnt_ld_load` | Core load value | LOAD |
| `o_wd_cnt_ctrl_wdt_en` | Core enable | Counting and timeout |
| `o_wd_cnt_ctrl_resen` | Core reset enable | Second-timeout reset |
| `o_wd_cnt_ctrl_dbgen` | Core halt; `i_wd_dbg_stat_dbg_stat` | Halt and its readback |
| `o_wd_cnt_rld_reload` | Not used | The reload uses the write event, see the event decode below |
| `o_wd_irq_en_timeout` | Masked status function; core | Interrupt mask |
| `o_wd_irq_inj_timeout` | Core injection-edge function | Rising edge sets the cause |
| `o_wd_irq_raw_timeout` | Masked status function; core | Raw cause |
| `i_hw_we_wd_irq_raw_timeout` | Core `o_raw_set` | One-cycle hardware set; wins over W1C |
| `i_hw_wdata_wd_irq_raw_timeout` | Constant 1 | Value of the hardware set |
| `i_wd_cnt_val_cnt_val` | Core count | Live counter |
| `i_wd_irq_sts_timeout` | `o_wd_irq_raw_timeout & o_wd_irq_en_timeout` | Masked status |
| `i_wd_dbg_stat_timeout_pending` | Core `o_pending` | Pending state |
| `i_wd_dbg_stat_locked` | Inverted unlock of the WDT-domain synchronizer | Lock status |
| `i_wd_version_major`, `i_wd_version_minor` | `16'h0001`, `16'h0000` | Fixed version |
| `o_reg_wr_en` | Register event decode in the top | One-cycle commit pulse of an accepted write |
| `o_reg_wr_addr`, `o_reg_rd_en`, `o_reg_rd_addr` | Not used | See the event decode below |
| `i_apb_pprot` | `{1'b0, w_apb_reject, 1'b0}` | Address error or locked configuration write to PSLVERR |
| `i_apb_pstrb`, `i_protect_en`, `i_slverr_en` | `4'b1111`, 1, 1 | Fixed |

**Address error.** The generated CSR answers OKAY for an aligned address without a register. The local check feeds the reject signal on PPROT bit 1, and with `i_protect_en=1` the CSR rejects the access in the SETUP phase with PSLVERR. Version 2.0 tied `i_protect_en` to 0, which disabled this path.

**Write lock.** The generated CSR has no lock input and must not be edited by hand. The top creates `w_apb_reject` = address error OR (PWRITE AND NOT synchronized unlock AND NOT service address) and uses the same PPROT path. The service addresses are `wd_irq_raw` (0x1014) and `wd_cnt_rld` (0x1024), so W1C and reload always pass (ASM-024). The CSR evaluates it only in the SETUP phase, so a later unlock change does not affect the running transfer. A rejected write never reaches the WDT domain and creates no write event (ASM-016). Version 2.0 ignored a locked write without an error; software written for that behavior must now handle PSLVERR.

**Register event decode.** `w_raw_w1c` is high in the commit cycle when `o_reg_wr_en` is 1, PADDR is the address of `wd_irq_raw` and PWDATA bit 0 is 1. The sideband has no data output, so the decode uses the APB inputs, which the requester holds stable until PREADY (CDC-003). `w_ld_strobe` is a register that is high one period after a commit to `wd_cnt_ld`, when LOAD already holds the new value, or after a commit to `wd_cnt_rld` with PWDATA bit 0 at 1. A `wd_cnt_ld` write with an unchanged value also reloads.

**Status bits.** `wd_dbg_stat.locked` comes from a second synchronizer, because the CSR captures read data in the WDT domain. It can differ from the value used by the write check for a few cycles after the pin changes. The synchronizer resets to 0, so `locked` reads 1 for up to two WDT periods after reset; an APB read cannot finish in that time.

### 11.4 APB access behavior of the CSR

| Case | Behavior |
|---|---|
| Normal read or write | Completes after the WDT-domain operation; 10 to 11 wait cycles at 600/600 MHz |
| Read data | Captured in the WDT domain, then in the APB domain with the acknowledge (REQ-CDC-002) |
| Partial write | Not possible; all strobes are tied high |
| Misaligned address | PSLVERR, no wait cycle, no change |
| Aligned address outside the register map | PSLVERR through the local address check, no wait cycle, no change |
| Configuration write while locked | PSLVERR, no wait cycle, no change |
| Write to `wd_irq_raw` or `wd_cnt_rld` while locked | Normal write |
| Read while locked | Normal read |
| Reserved fields | Read as 0; writes ignored |
| Write to a read-only field | Ignored without error |
| PSLVERR between transfers | Holds its last value; valid only with PSEL, PENABLE and PREADY high |
| Reset | Clears the state of each clock domain asynchronously |

## 12. Error handling and recovery

| Error ID | Condition | Target response | Recovery |
|---|---|---|---|
| ERR-001 | Misaligned PADDR | PSLVERR | Correct address |
| ERR-002 | Address not in the target local map | PSLVERR | Use local address; SoC supplies base |
| ERR-003 | Configuration write with unlock low in the SETUP phase | PSLVERR; no update | Raise unlock, wait three APB cycles and write again |
| ERR-004 | WDT clock stops | Counter and timeout stop; an APB access waits without limit | No internal detection. The clock monitor in another IP raises an interrupt, then requests a system reset if the clock does not recover (REQ-CLK-001) |
| ERR-005 | One reset asserted during pending handshake | Recovery not guaranteed | External control coordinates resets |
| ERR-006 | SoC does not assert `i_wdt_rst_n` after a request | `o_wdt_rst` stays high; the WDT stays stopped | Only a WDT reset clears it |

There is no RESDIV range error in the target. REF-001 §3.4 defines APB error completion. Partial writes are unavailable because PSTRB is tied high.


## 13. Performance, power, and area

| Metric ID | Metric | Target / result | Conditions | Method | Hard / goal |
|---|---|---|---|---|---|
| PPA-001 | Target frequency | CLK-APB 600 MHz; CLK-WDT 600 MHz | Corner, voltage and library release TBD | STA | Hard |
| PPA-001a | Maximum logic depth | CLK-APB 12 levels; CLK-WDT 12 levels | Gate levels of the mapped netlist, register to register or port | Longest path after synthesis | Hard |
| PPA-002 | Area | Not measured; about 212 flip-flops estimated | Count from sections 11 and 14 | Synthesis report | Estimate |
| PPA-003 | Power | Not measured | Activity and corners absent | Power analysis | TBD |
| PERF-001 | APB access | 10 to 11 wait cycles; 12 to 13 cycles or about 20 ns to 22 ns per transfer | 600/600 MHz, no late synchronizer resolution | Cycle model; confirm by simulation | Estimate |
| PERF-002 | Longest timeout | 7.158 s | L = 0xFFFFFFFF | Arithmetic | Fixed |

**Depth limit.** The period is 1.667 ns. With an assumed register overhead of 0.25 ns, 12 levels leave

$$
\frac{1.667-0.25}{12}=0.118\ \text{ns per level, including wiring}
$$

The overhead is the illustrative value of the specification template, not library data. The user chose 12 levels as a careful limit; confirm it with the real SC7P5T/CSC20L timing data (ASM-019).

**Critical paths, estimated before synthesis.**

| Path | Domain | Estimated levels | Decision |
|---|---|---:|---|
| Counter → zero detect → expiration → reset request → counter hold and select | WDT | 12 | At the limit. The zero detect may use a flag registered with the counter; this changes no visible latency |
| Counter → decrement → counter select | WDT | 8 to 9 | Within the limit |
| Write commit → raw W1C → service → reset request → counter select | WDT | 10 | Within the limit only if the address compare uses the stable APB address (section 11.3) |
| Counter → expiration → raw cause set | WDT | 11 | Within the limit |
| PADDR → range check, in parallel with the service-address decode → reject merge → PSLVERR and PREADY registers | APB | 10 | Within the limit; the external input delay must share the same period |

No path is pipelined and no path is multicycle. Any change of a latency in section 10.4 is a specification change. No simulation, synthesis, timing or power result is claimed.

## 14. RTL implementation contract

### 14.1 Naming and source preservation

WDT_RTL_Naming_Rule.md v1.1 is the naming authority. RTL edits are outside the scope of this specification update.

### 14.2 Module hierarchy

The hierarchy of the supplied RTL is preserved, except that `m_vlsit_wdt_rst_pulse` is merged into `m_vlsit_wdt_int_rst` (user decision, 2026-12-25, ASM-029). The IP has 9 modules plus the synchronizer model that the CSR generator delivers. Five modules have a module specification with a block diagram; the number M05 is not used.

| Module | Parent / instance | Responsibility | Clock/reset domains | Source | Module specification |
|---|---|---|---|---|---|
| m_vlsit_wdt_wrap | IP top | Port naming and fixed configuration | APB, WDT | top | N/A: described by this file |
| m_vlsit_wdt_top | wrap / u_vlsit_wdt_top | Integration, configuration lock and error merge, register event decode, masked status, lock status | APB, WDT | structural | [M01](modules/M01_m_vlsit_wdt_top.md) |
| m_vlsit_wdt_apb_err | top / u_vlsit_wdt_apb_err | Alignment and address-range check | APB (combinational) | new | [M02](modules/M02_m_vlsit_wdt_apb_err.md) |
| m_vlsit_wdt_csr | top / u_vlsit_wdt_csr | APB registers and request/acknowledge CDC | APB, WDT | generated | N/A: [WDT_CSR.xlsx](WDT_CSR.xlsx) |
| m_vlsit_wdt_core | top / u_vlsit_wdt_core | Connects the counter and the timeout module | WDT | structural | [M06](modules/M06_m_vlsit_wdt_core.md) |
| m_vlsit_wdt_counter | core / u_vlsit_wdt_counter | 32-bit down-counter | WDT | new | [M03](modules/M03_m_vlsit_wdt_counter.md) |
| m_vlsit_wdt_int_rst | core / u_vlsit_wdt_int_rst | Expiration, pending state, interrupt and held reset request | WDT | new | [M04](modules/M04_m_vlsit_wdt_int_rst.md) |
| m_vlsit_lib_sync_rising_edge_async_reset_n | top / u_vlsit_lib_sync_unlock (APB), u_vlsit_lib_sync_unlock_wdt (WDT) | Two-stage synchronizers for unlock | Per instance | reused | N/A: library cell wrapper, `rtl/` source |
| m_vlsit_lib_dff_rising_edge_async_reset_n | two instances per synchronizer | Behavioral or signoff flip-flop | Per instance | reused | N/A: library cell wrapper, `rtl/` source |

The generated CSR instantiates four `m_csr_sync` synchronizers from the generator. For signoff they must map to the same qualified flip-flop as the library synchronizer (DEP-003).

### 14.3 Synthesis assumptions

| Item | Value / source |
|---|---|
| Top / file list | `m_vlsit_wdt_wrap`; `rtl/filelist.f` |
| Signoff flip-flop | Macro `VLSIT_SIGNOFF` selects SC7P5T_DFFRQX4_CSC20L |
| Library, corners, SDC, scan data | Not supplied |
| Memory | None |

### 14.4 RTL changes required for the target

| Area | Supplied RTL | Required change |
|---|---|---|
| Read-data CDC defect | In `m_vlsit_wdt_csr.sv`, `reg_prdata` is clocked by the APB clock but enabled by `apb_read_en` from the WDT domain without a synchronizer. The enable can be missed or metastable, and `wd_cnt_val` can be sampled while it changes | Regenerate the CSR with REF-008, which captures the data in the WDT domain first (REQ-CDC-002) |
| CSR block | Generated code edited by hand to add `i_unlock`, `o_ld_write` and `o_int_clr` | Regenerate from the workbook with the event sideband on; move lock and event decode into the top |
| Control fields | `cnt_en`, `inten`, `resdiv` | `wdt_en`, `wd_irq_en.timeout`; no pulse-width field |
| IRQ registers | `wd_int_raw_stat`, `wd_int_mask_stat`, `wd_int_clr` | Enable, raw W1C, status and injection registers |
| Timeout state | One flag for raw cause and escalation; a LOAD write clears it | Separate pending state; a LOAD write keeps it; disable clears pending and keeps raw |
| Same-cycle service | `wd_int_clr` in the expiration cycle clears the timeout | Record the expiration as a new first timeout (REQ-CSR-003) |
| Reset output | Pulse of a power of two from `resdiv` | Level held until `i_wdt_rst_n` is asserted; the length counter is removed |
| Hierarchy | `m_vlsit_wdt_rst_pulse` generates the pulse | Module removed; `m_vlsit_wdt_int_rst` drives `o_wdt_rst` from its stop flag |
| Address check | Range up to 0x101C, `resdiv` check, protect enable 1 | Range up to 0x1024, no `resdiv` check, protect enable stays 1 |
| Write lock | Unlock synchronizer in the CSR, WDT domain; a locked write is ignored without error | Unlock synchronizer in the top, APB domain; a locked configuration write returns PSLVERR; W1C and reload always pass |
| Reload | Only through a LOAD write | Additional `wd_cnt_rld` register |
| Debug status | DBGEN readback only | Additional `timeout_pending` and `locked` bits |

These are requirements for a later RTL phase. This specification update changes no file in `rtl/`.

## 15. Verification specification

Waveforms in Section 10.3 come from a specification model, not from RTL simulation. This update does not add or run a testbench. The following target tests should be implemented after RTL is updated.

| Test ID | Requirements | Scenario | Expected result | Type | Config |
|---|---|---|---|---|---|
| TEST-001 | REQ-RESET-001 | Assert both resets, stabilize clocks, release | Reset state; no false timeout | Directed/RDC | CFG-WDT-TGT-2P1 |
| TEST-002 | REQ-IF-001, REQ-CDC-001 | APB read at asynchronous phases | Waits; PRDATA stable at PREADY | APB checker | CFG-WDT-TGT-2P1 |
| TEST-003 | REQ-IF-001, REQ-CSR-001, REQ-CDC-001 | Unlocked APB write | One state update; completion after ack | Directed | CFG-WDT-TGT-2P1 |
| TEST-004 | REQ-FUNC-001/002 | Load 2; enable then disable/re-enable | Interval is L + 1 periods; disable reloads and clears pending but preserves raw | Directed | CFG-WDT-TGT-2P1 |
| TEST-005 | REQ-FUNC-003, REQ-IRQ-001, REQ-OBS-001 | Real first timeout with IRQ_EN 0 then 1 | Raw sets in both cases; status only when enabled; `o_wdt_int` one period later | Directed | CFG-WDT-TGT-2P1 |
| TEST-006 | REQ-FUNC-004/005 | Unserviced second timeout; then clear WDT_EN and RESEN, write every register, and assert `i_wdt_rst_n` after different delays | `o_wdt_rst` rises one period after the request, stays high through all writes and falls when `i_wdt_rst_n` is asserted | Directed/assertion | CFG-WDT-TGT-2P1 |
| TEST-007 | REQ-CSR-002 | W1C real raw timeout | Raw and pending clear and counter reloads | Directed | CFG-WDT-TGT-2P1 |
| TEST-008 | REQ-FUNC-006 | Toggle DBGEN during count; write LOAD and service while halted | Count holds, reloads on the write, then resumes | Directed | CFG-WDT-TGT-2P1 |
| TEST-009 | REQ-ERR-001, REQ-IF-002 | Bad address and misalignment, locked and unlocked | Invalid addresses return PSLVERR without a state change | Directed/APB | CFG-WDT-TGT-2P1 |
| TEST-010 | REQ-CSR-001 | Write every register while locked; change unlock during the ACCESS phase | Configuration writes return PSLVERR without a state change; `wd_irq_raw` and `wd_cnt_rld` writes are accepted; the SETUP-phase value decides | Directed/formal | CFG-WDT-TGT-2P1 |
| TEST-011 | REQ-CDC-001, REQ-RESET-001 | Reset one domain mid-request | Characterize failure; no recovery guarantee | Integration negative | CFG-WDT-TGT-2P1 |
| TEST-012 | REQ-IRQ-001 | Read/write the IRQ enable/raw/status/injection group | Matching field positions; status equals raw AND enable | CSR/assertion | CFG-WDT-TGT-2P1 |
| TEST-013 | REQ-IRQ-002 | Injection rising edge with WDT enabled and disabled | Raw/status/IRQ respond to enable; count and pending unchanged | Directed/assertion | CFG-WDT-TGT-2P1 |
| TEST-014 | REQ-CSR-002 | W1C injection-only raw cause | Raw clears; counter and pending unchanged | Directed | CFG-WDT-TGT-2P1 |
| TEST-015 | REQ-CSR-002 | Hardware event coincident with W1C | New hardware event wins and remains pending | Directed/assertion | CFG-WDT-TGT-2P1 |
| TEST-016 | REQ-CDC-002, REQ-OBS-001 | Read `wd_cnt_val` while counting, over many clock phases and ratios | Every value equals a counter value that existed during the access | Random/CDC | CFG-WDT-TGT-2P1 |
| TEST-017 | REQ-CSR-003 | W1C commit one cycle before, in and one cycle after the second expiration | Service; no reset with a new first timeout; reset already requested | Directed/formal | CFG-WDT-TGT-2P1 |
| TEST-018 | REQ-FUNC-001 | LOAD write with a pending timeout, and in the cycle where the counter is 0 | Pending kept and next expiration resets; no expiration in the reload cycle | Directed/formal | CFG-WDT-TGT-2P1 |
| TEST-019 | REQ-RESET-002, REQ-FUNC-004, REQ-FUNC-005 | Connect a 26 MHz reset-controller model with random phase and random reaction time that captures `o_wdt_rst` and resets both domains | Every request causes exactly one reset; the WDT returns to its reset state and can be enabled again | Integration | CFG-WDT-TGT-2P1 |
| TEST-020 | REQ-CSR-004 | Write 1 and 0 to `wd_cnt_rld` while locked and unlocked, counting, halted, with a pending timeout, and in the cycle where the counter is 0 | Write of 1 reloads like a LOAD write and keeps LOAD, raw and pending; write of 0 does nothing; reads return 0 | Directed/formal | CFG-WDT-TGT-2P1 |
| TEST-021 | REQ-OBS-002 | Read `wd_dbg_stat` after a real timeout, an injected cause, a disable with raw set, and unlock changes | `timeout_pending` equals the pending state; `locked` follows the inverted pin after synchronization | Directed/CDC | CFG-WDT-TGT-2P1 |
| TEST-022 | REQ-CLK-001 | Stop `i_wdt_clk` with the clock monitor of the SoC connected, with and without an APB access in progress | The monitor raises an interrupt. If the clock returns within the time limit, no reset occurs; if not, the system is reset, also with the processor blocked on the APB | Integration | CFG-WDT-TGT-2P1 |

Prove INV-001 to INV-006 of section 5.4 by formal properties. Coverage should include both enables independently, reset request with early and late WDT reset, injected and real causes, W1C/service, RESEN, DBGEN, lock, APB errors/waits, and clock phase. CDC/RDC analysis is required for signoff.


## 16. DFT and testability

| Topic | Status | Notes |
|---|---|---|
| Scan eligibility | TBD | Signoff DFF named; scan support not supplied |
| Test clocks/reset | Integration review | Separate clocks; async active-low resets |
| Test mode | TBD | No test-mode port |
| MBIST/LBIST | Not applicable | No memory macro |
| Clock-gating test enable | Not applicable | No gate instantiated |
| ATPG constraints | TBD | Requires library and DFT flow |

## 17. Physical design and timing integration

The SoC owns clock definitions and board or bus delays. This revision defines the constraint contract; no SDC file is delivered yet.

### 17.1 Clocks

| Clock ID | Source object | Period | Uncertainty / latency | Relationship |
|---|---|---|---|---|
| CLK-APB | `i_wdt_pclk` | 1.667 ns | TBD, SoC | Asynchronous to CLK-WDT |
| CLK-WDT | `i_wdt_clk` | 1.667 ns | TBD, SoC | Asynchronous to CLK-APB |

### 17.2 Exceptions

| Exception ID | Type | From → to | Value | Rationale |
|---|---|---|---|---|
| EXC-001 | Max delay, datapath only | Request and acknowledge registers → first synchronizer stage | 1 destination period (1.667 ns) | Single-bit synchronized crossings CDC-001, CDC-002 |
| EXC-002 | Max delay, datapath only | Address, write data and byte-mask registers; PADDR and PWDATA bit 0 → WDT-domain registers | 1 WDT period (1.667 ns) | Bundled data CDC-003; stable at least one full WDT period before use |
| EXC-003 | Max delay, datapath only | WDT-domain read-data register → APB read-data register | 1 APB period (1.667 ns) | Bundled data CDC-004 |
| EXC-004 | False path | `i_wdt_other_unlock` → first stage of both unlock synchronizers | Not applicable | Asynchronous level input CDC-005, CDC-006 |

Do not use a blanket false path or an asynchronous clock group between the domains without checking tool precedence, because it can hide EXC-001 to EXC-003. Interface input and output delays are TBD and belong to the SoC. `o_wdt_int` and `o_wdt_rst` are registered in the WDT domain and are asynchronous to any other SoC clock; the receiver synchronizes or captures them.

## 18. Security, safety, and reliability

| Topic | Status | Note |
|---|---|---|
| Security boundary | Limited | PPROT absent; external unlock is the only gate, for configuration writes |
| Access control | Integration required | The SYSREG of the integrating block drives unlock. The default is unlocked, so there is no write protection until software locks the WDT. While unlocked, one write can disable the watchdog; there is no key sequence. W1C and reload are always accepted, so faulty software that keeps writing these two addresses can prevent the reset |
| Secure clearing | Not applicable | No secret state |
| Information leakage | Limited | Counter/status readable by software |
| ECC/parity | Not applicable | None in supplied RTL |
| Safety goal | TBD | No integrity target supplied |
| Diagnostics/fail-safe | Limited | First timeout visible; second requests reset. A stopped `i_wdt_clk` is detected by another IP (REQ-CLK-001); reset failures are undetected |

## 19. Requirement-to-verification traceability

| Requirement | RTL location | Test | Verification | Config |
|---|---|---|---|---|
| REQ-FUNC-001 | m_vlsit_wdt_counter, m_vlsit_wdt_top | TEST-004, TEST-018 | Simulation/code review | CFG-WDT-TGT-2P1 |
| REQ-FUNC-002 | WDT control/counter | TEST-004 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-FUNC-003 | Timeout/event logic | TEST-005, TEST-013 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-FUNC-004 | m_vlsit_wdt_int_rst | TEST-006, TEST-019 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-FUNC-005 | m_vlsit_wdt_int_rst | TEST-006, TEST-019 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-FUNC-006 | WDT counter/core | TEST-008 | Simulation/inspection | CFG-WDT-TGT-2P1 |
| REQ-IRQ-001 | CSR IRQ registers and top-level IRQ | TEST-005, TEST-012 | CSR/assertion | CFG-WDT-TGT-2P1 |
| REQ-IRQ-002 | Injection edge/event logic | TEST-013 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-CSR-001 | m_vlsit_wdt_top reject merge | TEST-003, TEST-010 | Simulation | CFG-WDT-TGT-2P1 |
| REQ-CSR-003 | m_vlsit_wdt_int_rst | TEST-017 | Simulation/formal | CFG-WDT-TGT-2P1 |
| REQ-CDC-002 | m_vlsit_wdt_csr | TEST-016 | CDC/simulation | CFG-WDT-TGT-2P1 |
| REQ-RESET-002 | SoC reset controller | TEST-019 | Integration | CFG-WDT-TGT-2P1 |
| REQ-CLK-001 | Clock monitor in another IP | TEST-022 | Integration | CFG-WDT-TGT-2P1 |
| REQ-CSR-004 | m_vlsit_wdt_top event decode, m_vlsit_wdt_counter | TEST-010, TEST-020 | Simulation/formal | CFG-WDT-TGT-2P1 |
| REQ-OBS-002 | m_vlsit_wdt_int_rst, m_vlsit_wdt_top | TEST-021 | Simulation/CDC | CFG-WDT-TGT-2P1 |
| REQ-PPA-001 | All modules | Synthesis and STA reports | Timing analysis | CFG-WDT-TGT-2P1 |
| REQ-CSR-002 | Raw IRQ clear/service logic | TEST-007, TEST-014/015 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-IF-001 | APB wrapper/CSR | TEST-002/003 | APB checker | CFG-WDT-TGT-2P1 |
| REQ-IF-002 | APB decoder/CSR | TEST-009 | Integration/APB | CFG-WDT-TGT-2P1 |
| REQ-CDC-001 | CSR/synchronizer | TEST-002/003/011 | CDC/async simulation | CFG-WDT-TGT-2P1 |
| REQ-RESET-001 | SoC reset controller | TEST-001/011 | RDC/integration | CFG-WDT-TGT-2P1 |
| REQ-ERR-001 | APB error/decode logic | TEST-009 | Directed APB simulation | CFG-WDT-TGT-2P1 |
| REQ-OBS-001 | Counter/IRQ CSR/output | TEST-005/012 | Simulation/assertion | CFG-WDT-TGT-2P1 |
| REQ-RULE-001 | All names/diagrams | Review | Manual rule check | All |


## 20. Assumptions, dependencies, and decisions

| ID | Type | Assumption / dependency / decision | Impact | Status |
|---|---|---|---|---|
| ASM-001 | Assumption | Product and application are not named; examples use a CMS32F030x-class controller | Values of section 1.4 | Open: name the product |
| ASM-002 | Decision | This HDS defines target behavior; supplied RTL is the as-built baseline | RTL changes in section 14.4 | Approved in v2.0 |
| ASM-003 | Decision | External logic asserts both resets together and releases each synchronously | No stale handshake state | User, 2026-11-14 |
| ASM-004 | Decision | Version at 0x0000; WDT registers from 0x1004; contiguous IRQ group | Map in `WDT_CSR.xlsx` | User, 2026-11-14 |
| ASM-005 | Decision | W1C on the raw cause replaces `WD_INT_CLR` | Service also reloads | User, 2026-11-14 |
| ASM-006 | Decision | `WDT_EN` and `IRQ_EN` are independent; DBGEN halts without a debug input | The WDT may count with the interrupt masked | User, 2026-11-14 |
| ASM-007 | Decision | The reset controller runs at 26 MHz | It samples `o_wdt_rst` asynchronously; the held level (ASM-023) removes the former minimum pulse width | User, 2026-12-25 |
| ASM-008 | Decision | Injection sets the raw cause only | Separate pending state | User, 2026-11-14 |
| ASM-010 | Decision | Both clocks are 600 MHz, asynchronous, from independent sources | Request/acknowledge CDC is kept; 10 to 11 wait cycles | User, 2026-12-25 |
| ASM-011 | Dependency | Signoff flip-flop mapping and scan depend on the project library | The behavioral branch proves neither mapping nor scan | Deferred to the synthesis phase (user, 2026-12-25); close before signoff |
| ASM-012 | Decision | `WDT_EN` keeps bit 2 of `wd_cnt_ctrl` | Matches the workbook; the `pulse_m1` part is replaced by ASM-025 | User, 2026-12-25 |
| ASM-013 | Decision | A `wd_cnt_ld` write reloads the counter but keeps the raw cause and the pending state | A later missed interval resets without a new interrupt edge | User, 2026-12-25 |
| ASM-014 | Decision | The longest interval of 7.158 s at 600 MHz is enough; there is no prescaler | A longer interval needs a slower clock, a prescaler or a wider counter | User, 2026-12-25 |
| ASM-015 | Decision | `o_wdt_rst` makes the SoC reset both WDT domains | Leaves the stopped state; the SoC must store the request (section 7.3) | User, 2026-12-25 |
| ASM-016 | Decision | A configuration write while locked returns PSLVERR (scope set by ASM-024); it changes the v2.0 behavior, which ignored the write. The top merges the lock into the address-error path in the APB domain | Software sees a rejected write; the generated CSR stays unmodified; the unlock synchronizer moves to the APB domain | User, 2026-12-25 |
| ASM-022 | Decision | `i_wdt_other_unlock` should be connected to the SYSREG of the block that integrates the WDT; the default value is 1 (unlocked) | Software can program the WDT after reset; there is no configuration protection until software writes 0 to the SYSREG field. The field name and address belong to the integrating block | User, 2026-12-25 |
| ASM-017 | Decision | A LOAD write reloads while halted; with `RESEN=0` the watchdog keeps counting after the second expiration | Same as the supplied RTL | User, 2026-12-25 |
| ASM-021 | Decision | A LOAD reload suppresses an expiration in the same cycle | Same as the supplied RTL; a reload in the last cycle still counts as in time | User, 2026-12-25 |
| ASM-018 | Decision | `o_wdt_int` is registered, one period after the status | No glitch on the interrupt; v2.0 described it both ways | User, 2026-12-25 |
| ASM-019 | Assumption | Register overhead of 0.25 ns in the depth calculation | The 12-level limit is the user's choice; the overhead is not library data | Kept as an assumption until the synthesis phase (user, 2026-12-25); close before signoff |
| ASM-020 | Superseded | Former reset value 0x45 of `pulse_m1` | Not needed with a held request; the former requirement on a minimum pulse width is withdrawn. `wd_cnt_ctrl` resets to 0x00000001 | Replaced by ASM-023 and ASM-025, 2026-12-25 |
| DEC-001 | Decision | Module prefix `m_vlsit_` in all specification files | Matches `rtl/` | User, 2026-12-25 |
| DEC-002 | Decision | A service in the expiration cycle prevents the reset and records a new first timeout | REQ-CSR-003 | User, 2026-12-25 |
| DEC-003 | Decision | At most 12 logic levels in both domains | PPA-001a | User, 2026-12-25 |
| ASM-023 | Decision | `o_wdt_rst` stays 1 until `i_wdt_rst_n` is asserted | The reset controller cannot miss a request; there is no exact pulse width any more | User, 2026-12-25 |
| ASM-024 | Decision | The lock covers the configuration only; W1C and reload are always accepted | The lock can stay on during operation; the reject logic decodes the two service addresses | User, 2026-12-25 |
| ASM-025 | Decision | `pulse_m1` is removed; `wd_cnt_ctrl` bits [31:4] are reserved | Follows from ASM-023: the field would have no effect | User, 2026-12-25 |
| ASM-026 | Decision | The reload that works while locked is a new register, `wd_cnt_rld` at 0x1024, write 1 to bit 0 | A locked write to `wd_cnt_ld` would change the interval, so it cannot be used | User, 2026-12-25 |
| ASM-027 | Decision | `wd_dbg_stat` gets two read-only bits: `timeout_pending` [1] and `locked` [2] | Software can tell real from injected causes and see the lock; needs a second unlock synchronizer | User, 2026-12-25; names and positions chosen here |
| ASM-028 | Decision | The SoC monitors `i_wdt_clk`; the monitor belongs to another IP. It raises an interrupt first and requests a system reset if the clock does not recover in time | No clock-failure logic in the WDT; the monitor needs an independent clock for its time limit | User, 2026-12-25. Open: name of the IP and the time limit |
| ASM-029 | Decision | `m_vlsit_wdt_rst_pulse` is merged into `m_vlsit_wdt_int_rst` | `o_wdt_rst` equals the stop flag of that module; one module and one flip-flop less | User, 2026-12-25 |
| DEP-001 | Dependency | The APB requester keeps address, control and write data stable during waits | CDC-003 and the event decode depend on it | SoC |
| DEP-002 | Dependency | Both clocks run during an access | A stopped WDT clock holds PREADY low; the clock monitor of the SoC covers this case (REQ-CLK-001) | SoC |
| DEP-003 | Dependency | `m_csr_sync` maps to a qualified synchronizer flip-flop | Metastability at 600 MHz; two stages need an MTBF check | Deferred to the synthesis phase (user, 2026-12-25); close before signoff |

Points to confirm before approval: the name and time limit of the clock monitor (ASM-028), and the waveforms WF-007, WF-009, WF-012 and WF-013. ASM-001 (product name) stays open by user choice, 2026-12-25; it affects only the examples in section 1.4. Deferred to the synthesis phase and required before signoff: PVT corner and library data for PPA-001/PPA-001a (ASM-019), signoff flip-flop mapping and scan (ASM-011) and the synchronizer MTBF check (DEP-003). Open for later phases: scan support, safety integrity target, I/O delay budgets and clock uncertainty.

## 21. Glossary

| Term | Meaning |
|---|---|
| APB | AMBA Advanced Peripheral Bus |
| CDC | Clock-domain crossing |
| DBGEN | Software-controlled halt control |
| IRQ_EN | Interrupt output enable; does not gate WDT counting |
| IRQ_RAW | Sticky unmasked interrupt cause |
| IRQ_STS | Raw cause AND interrupt enable |
| IRQ_INJ | Software injection field; rising edge sets raw cause only |
| WDT_EN | Watchdog engine enable |
| WDT | Watchdog timer |
| WD_CNT_LD | Counter reload value |
| `wd_cnt_rld` | Reload register; write 1 to restart the interval, also while locked |
| `timeout_pending` | Internal state: a real timeout has not been serviced; separate from the raw cause |
| Commit | WDT clock edge at which an accepted write updates a register |
| Expiration | Counter is 0 while the watchdog is counting (section 3) |
| Service | W1C of the raw cause while a real timeout is pending |
| CNT_EN | Legacy as-built counter-enable field, replaced by WDT_EN in target |
| INTEN | Legacy as-built IRQ-enable field, replaced by IRQ_EN register in target |
| RESDIV | Legacy as-built log2 pulse width field, removed in the target |
| WD_INT_CLR | Legacy as-built write action, removed in target |


## 22. References used to shape this template

The section structure follows the VLSIT ASIC IP Microarchitecture Specification template.

1. Arm, AMBA APB Protocol Specification IHI 0024 Issue D; APB4 is Issue C feature set. See REF-001.
2. FPT Telecom, supplied confidential WDT HDS v1.2; used only for comparison with RTL.
3. CMS32F030x User Manual V1.53 §3.2. Chinese vendor source reviewed for a concrete 40 kHz, 32-bit WDT comparator. Confidence is high for that device only. See REF-006.
4. OpenTitan AON Timer Technical Specification 2.1.0 and programmer guide. Comparison includes 32-bit WDOG, bark/bite thresholds, write lock and firmware sequence; clocks/register architecture differ. Confidence is high for documented OpenTitan behavior. See REF-007.
