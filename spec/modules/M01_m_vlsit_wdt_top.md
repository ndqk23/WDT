---
module: "m_vlsit_wdt_top"
top_specification: "../VLSIT_WDT_HDS.md"
revision: "0.1"
---

# M01. m_vlsit_wdt_top module specification

This file narrows the [TOP specification](../VLSIT_WDT_HDS.md) to one module and describes the target, not the supplied RTL. Status: draft for user review.

## 1. Overview

| Item | Value |
|---|---|
| Module | `m_vlsit_wdt_top` |
| Parent and instance names | `m_vlsit_wdt_wrap` / `u_vlsit_wdt_top` |
| Purpose | Connects the address check, the generated CSR and the watchdog core; holds the logic that the CSR generator cannot provide |
| TOP requirements implemented | REQ-CSR-001, REQ-ERR-001, REQ-IRQ-001, REQ-IF-001, REQ-FUNC-001, REQ-CSR-002 |
| Clock and reset domains | CLK-APB with `i_rst_n_apb`; CLK-WDT with `i_rst_n_wdog` |

## 2. Features

| Feature ID | Feature | Applicability | Requirement |
|---|---|---|---|
| MF-01 | Write lock in the APB domain | Always | REQ-CSR-001 |
| MF-02 | Address errors reported through PSLVERR | Always | REQ-ERR-001 |
| MF-03 | LOAD reload strobe and raw W1C strobe | Always | REQ-FUNC-001, REQ-CSR-002 |
| MF-04 | Masked interrupt status | Always | REQ-IRQ-001 |

## 3. Functions

| Function ID | Function | Trigger | Observable result | Latency (cycles) | Requirement |
|---|---|---|---|---|---|
| MFN-01 | Reject | SETUP phase of a write with synchronized unlock low, or of an access with an address error | `w_apb_reject` = 1; PSLVERR, no update, no wait cycle | 0 | REQ-CSR-001, REQ-ERR-001 |
| MFN-02 | LOAD strobe | Commit to `wd_cnt_ld` | `w_ld_strobe` high for one cycle | 1 after the commit | REQ-FUNC-001 |
| MFN-03 | Raw W1C strobe | Commit to `wd_irq_raw` with PWDATA bit 0 = 1 | `w_raw_w1c` high in the commit cycle | 0 | REQ-CSR-002 |
| MFN-04 | Masked status | Raw cause or enable changes | `wd_irq_sts.timeout` = raw AND enable | 0 | REQ-IRQ-001 |

## 4. Architecture

### 4.1 Function blocks and child instances

| Block | Type | Function | State elements | Inputs (from) | Outputs (to) |
|---|---|---|---|---|---|
| Reject merge | function | `w_apb_reject` = address error OR (PWRITE AND NOT synchronized unlock) | None | APB, `u_vlsit_wdt_apb_err`, `u_vlsit_lib_sync_unlock` | `u_vlsit_wdt_csr` PPROT bit 1 |
| Register event decode | function | Detects commits to `wd_cnt_ld` and `wd_irq_raw`. Uses PADDR and PWDATA bit 0, held stable by the requester, qualified by `o_reg_wr_en` | `reg_ld_strobe` (1) | `u_vlsit_wdt_csr`, APB | `u_vlsit_wdt_core` |
| Masked status | function | Raw AND enable | None | `u_vlsit_wdt_csr` | `u_vlsit_wdt_csr` |
| u_vlsit_wdt_apb_err | instance (`m_vlsit_wdt_apb_err`) | Address check | See M02 | APB | Reject merge |
| u_vlsit_lib_sync_unlock | instance (`m_vlsit_lib_sync_rising_edge_async_reset_n`) | Synchronizes unlock to CLK-APB | 2 flip-flops | `i_unlock` | Reject merge |
| u_vlsit_wdt_csr | instance (`m_vlsit_wdt_csr`) | Registers and CDC | See the CSR workbook | APB, core | APB, core |
| u_vlsit_wdt_core | instance (`m_vlsit_wdt_core`) | Watchdog function | See M06 | CSR, event decode | CSR, parent |

### 4.2 Block diagram

![Block diagram of m_vlsit_wdt_top](../figures/wdt_top_function_diagram.svg)

*Figure M01-1. Function blocks and instances of the top. Editable source: [wdt_top_function_diagram.drawio](../figures/wdt_top_function_diagram.drawio), [data](../figures/wdt_top_function_diagram_spec.json).*

## 5. Interface

### 5.1 Port table

| Port | Direction | Width | Signal type | Clock domain | Reset value | Function | Connected to |
|---|---|---|---|---|---|---|---|
| `i_clk_apb` | input | 1 | clock | APB | N/A | APB clock | parent |
| `i_rst_n_apb` | input | 1 | reset | APB | 0 = reset | Active-low asynchronous reset | parent |
| `i_clk_wdog` | input | 1 | clock | WDT | N/A | WDT clock | parent |
| `i_rst_n_wdog` | input | 1 | reset | WDT | 0 = reset | Active-low asynchronous reset | parent |
| `i_psel` | input | 1 | level | APB | 0 | APB select | CSR |
| `i_penable` | input | 1 | level | APB | 0 | APB access phase | CSR |
| `i_paddr` | input | 16 | data | APB | N/A | Local byte address | CSR, address check, event decode |
| `i_pwrite` | input | 1 | level | APB | N/A | Direction | CSR, reject merge |
| `i_pwdata` | input | 32 | data | APB | N/A | Write data | CSR, event decode |
| `o_prdata` | output | 32 | data | APB | 0 | Read data | parent |
| `o_pready` | output | 1 | level | APB | 0 | Completion | parent |
| `o_pslverr` | output | 1 | level | APB | 0 | Error | parent |
| `i_unlock` | input | 1 | level | Asynchronous | 1 (unlocked), from the SYSREG reset value | Write unlock: 1 = unlocked, 0 = locked. Driven through the wrapper pin `i_wdt_other_unlock` by the SYSREG of the integrating block (TOP 6.2) | synchronizer |
| `o_int_wdog` | output | 1 | level | WDT | 0 | Interrupt | parent |
| `o_wdogres` | output | 1 | pulse | WDT | 0 | Reset request pulse | parent |

### 5.2 Interface groups and protocol

| Group | Ports | Protocol | Defined in |
|---|---|---|---|
| APB | `i_psel` to `o_pslverr` | AMBA APB4 completer; waits until the WDT domain has finished | TOP 6.3, 11.4 |
| Unlock | `i_unlock` | Asynchronous level; the value in the SETUP phase decides | TOP 11.3 |
| Watchdog outputs | `o_int_wdog`, `o_wdogres` | Registered level and pulse, no handshake | TOP 6.2 |

## 6. Parameters

None. The widths are fixed: 32-bit counter, 8-bit pulse field, 16-bit address.

## 7. FSMs

None: the request state of the APB access is in the generated CSR.

## 8. Waveforms

| WF ID | Function | Scenario | Figure |
|---|---|---|---|
| MWF-01 | MFN-02 | LOAD write, success | [wf003_apb_write_wait](../figures/wf003_apb_write_wait.svg) |
| MWF-02 | MFN-02 | LOAD strobe and reload | [wf004_counter_readback](../figures/wf004_counter_readback.svg) |
| MWF-03 | APB | Read, success | [wf002_apb_read_wait](../figures/wf002_apb_read_wait.svg) |
| MWF-04 | MFN-01 | Locked write and address errors | [wf009_lock_and_errors](../figures/wf009_lock_and_errors.svg) |
| MWF-05 | MFN-03 | Raw W1C strobe | [wf006_clear_interrupt](../figures/wf006_clear_interrupt.svg) |
| MWF-06 | MFN-04 | Late interrupt enable | [wf005_first_timeout_irq](../figures/wf005_first_timeout_irq.svg) |

## 9. Registers used

| Register.field | Access | Use in this module |
|---|---|---|
| `wd_cnt_ld.load` | rw | A commit creates the LOAD strobe |
| `wd_irq_raw.timeout` | w1c | A W1C commit creates the raw W1C strobe; input of the status |
| `wd_irq_en.timeout` | rw | Mask of the status |
| `wd_irq_sts.timeout` | ro | Driven by this module |
| `wd_version.major`, `wd_version.minor` | ro | Constants 1 and 0 |
| `wd_dbg_stat.dbg_stat` | ro | Connected to `wd_cnt_ctrl.dbgen` |

## 10. PPA

| Clock domain | Target frequency | Depth target | Deepest path of this module (estimate before synthesis) | Decision |
|---|---|---|---|---|
| CLK-APB | 600 MHz | 12 levels | PADDR → address check → reject merge → PSLVERR register in the CSR: 10 levels | Within target; shares the period with the input delay |
| CLK-WDT | 600 MHz | 12 levels | Write commit → raw W1C → core → counter select: 10 levels | Within target if PADDR and PWDATA are constrained as bundled data (EXC-002) |

Area estimate: 3 flip-flops outside the child instances (2 synchronizer, 1 strobe) and fewer than 100 gates.

## 11. Reset, errors and corner cases

- Unlock changes during the ACCESS phase have no effect on the running transfer.
- A locked write and an address error give the same response; software cannot tell them apart from PSLVERR alone.
- Reads work while locked.
- A write of 0 to `wd_irq_raw` creates no strobe.
- A LOAD write with an unchanged value creates a strobe.
- `i_protect_en` and `i_slverr_en` are tied to 1. If `i_protect_en` is 0, unmapped addresses give no error.

## 12. Verification notes

| Item | Method | Check |
|---|---|---|
| MFN-01 | Simulation, formal | Every locked write gives PSLVERR and changes no register; TEST-010 |
| MFN-02, MFN-03 | Formal | One strobe per commit; none for locked or rejected writes |
| PADDR, PWDATA at the event decode | CDC | Stable from SETUP to PREADY |

## 13. Open items

None.
