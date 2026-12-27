---
module: "m_vlsit_wdt_int_rst"
top_specification: "../VLSIT_WDT_HDS.md"
revision: "0.1"
---

# M04. m_vlsit_wdt_int_rst module specification

This file narrows the [TOP specification](../VLSIT_WDT_HDS.md) to one module and describes the target, not the supplied RTL. Status: approved with HDS v2.1, 2026-12-27.

## 1. Overview

| Item | Value |
|---|---|
| Module | `m_vlsit_wdt_int_rst` |
| Parent and instance names | `m_vlsit_wdt_core` / `u_vlsit_wdt_int_rst` |
| Purpose | Detects expirations, keeps the pending state and creates the interrupt, the raw-cause set and the reset request, which it holds until the WDT is reset or software clears it |
| TOP requirements implemented | REQ-FUNC-002, REQ-FUNC-003, REQ-FUNC-004, REQ-FUNC-005, REQ-FUNC-006, REQ-IRQ-001, REQ-IRQ-002, REQ-CSR-002, REQ-CSR-003, REQ-CSR-006, REQ-OBS-002 |
| Clock and reset domains | CLK-WDT with `i_rst_n_wdog` |

## 2. Features

| Feature ID | Feature | Applicability | Requirement |
|---|---|---|---|
| MF-01 | Two-stage timeout with a separate pending state | Always | REQ-FUNC-003, REQ-FUNC-004 |
| MF-02 | Service that wins over a reset in the same cycle | Always | REQ-CSR-003 |
| MF-03 | Injection that cannot cause a reset | Always | REQ-IRQ-002 |
| MF-04 | Registered interrupt output | Always | REQ-IRQ-001 |
| MF-05 | Pending state visible to software | Always | REQ-OBS-002 |
| MF-06 | Reset request held until `i_rst_n_wdog` is asserted or software clears it; no fixed width | Always | REQ-FUNC-005, REQ-CSR-006 |

## 3. Functions

| Function ID | Function | Trigger | Observable result | Latency (cycles) | Requirement |
|---|---|---|---|---|---|
| MFN-01 | First timeout | Expiration, not pending | `o_raw_set` pulse; pending = 1 | 0 for the pulse, 1 for the state | REQ-FUNC-003 |
| MFN-02 | Reset request | Expiration, pending, `i_resen` = 1, no service | `o_rst_set` pulse and `o_cnt_stop` = 1 in the same cycle; `o_wdogres` = 1 one cycle later. `o_cnt_stop` and `o_wdogres` stay 1 | 0 for `o_cnt_stop`, 1 for `o_wdogres` | REQ-FUNC-004, REQ-FUNC-005 |
| MFN-03 | Service | `i_raw_w1c` while pending and not stopped | `o_service` pulse; pending = 0 unless an expiration occurs | 0 for the pulse, 1 for the state | REQ-CSR-002, REQ-CSR-003 |
| MFN-04 | Disable | `i_wdt_en` = 0 | Pending = 0; raw cause untouched | 1 | REQ-FUNC-002 |
| MFN-05 | Injection | Rising edge of `i_irq_inj` | `o_raw_set` pulse only | 0 | REQ-IRQ-002 |
| MFN-06 | Interrupt | Raw AND enable | `o_int_wdog` | 1 | REQ-IRQ-001 |
| MFN-07 | Pending status | Pending state changes | `o_pending` = pending state | 0 | REQ-OBS-002 |
| MFN-08 | End of the request by reset | `i_rst_n_wdog` asserted | `o_wdogres` = 0 | Asynchronous | REQ-FUNC-005 |
| MFN-09 | Software clear of the request | `i_rst_w1c` while `o_wdogres` = 1 | `o_rst_clr` pulse; `o_wdogres` = 0, pending = 0 | 0 for the pulse, 1 for the state | REQ-CSR-006 |

## 4. Architecture

### 4.1 Function blocks and child instances

| Block | Type | Function | State elements | Inputs (from) | Outputs (to) |
|---|---|---|---|---|---|
| Expiration detect | function | Counter is 0, enabled, not halted, not stopped, no reload strobe | None | `i_cnt_val`, control, `i_ld_write` | Pending state, reset request, raw set merge |
| Service qualify | function | Raw W1C AND pending AND not stopped | None | `i_raw_w1c`, pending state | `o_service`, pending state, reset request |
| Pending state | function | Priority: request clear clears; hold while stopped; disabled clears; expiration sets; service clears; otherwise hold | `reg_timeout_pending` (1) | Expiration, service, reset request, `i_wdt_en` | Service qualify, reset request, `o_pending` |
| Reset request | function | Creates one request (`w_rst_set`) and holds it in `reg_rst`. `o_rst_clr` = `i_rst_w1c` AND `reg_rst` clears it. `o_wdogres` = `reg_rst`; `o_cnt_stop` = `w_rst_set` OR `reg_rst`; `o_rst_set` = `w_rst_set` | `reg_rst` (1) | Expiration, pending, service, `i_resen`, `i_rst_w1c` | `o_wdogres`, `o_cnt_stop`, `o_rst_set`, `o_rst_clr`, pending state, raw set merge |
| Injection edge | function | Detects the rising edge | `reg_inj_dly` (1) | `i_irq_inj` | Raw set merge |
| Raw set merge | function | Expiration without a reset request, OR injection edge | None | Expiration, reset request, injection edge | `o_raw_set` |
| Interrupt output | function | Registers raw AND enable | `reg_int` (1) | `i_irq_raw`, `i_irq_en` | `o_int_wdog` |

### 4.2 Block diagram

![Block diagram of m_vlsit_wdt_int_rst](../figures/m04_int_rst_diagram.svg)

*Figure M04-1. Function blocks of the timeout, interrupt and reset-request logic. Editable source: [m04_int_rst_diagram.drawio](../figures/m04_int_rst_diagram.drawio), [data](../figures/m04_int_rst_diagram_spec.json).*

## 5. Interface

### 5.1 Port table

| Port | Direction | Width | Signal type | Clock domain | Reset value | Function | Connected to |
|---|---|---|---|---|---|---|---|
| `i_clk_wdog` | input | 1 | clock | WDT | N/A | WDT clock | parent |
| `i_rst_n_wdog` | input | 1 | reset | WDT | 0 = reset | Active-low asynchronous reset | parent |
| `i_cnt_val` | input | 32 | data | WDT | 0xFFFFFFFF | Counter value | `u_vlsit_wdt_counter` |
| `i_ld_write` | input | 1 | pulse | WDT | 0 | Reload strobe from a `wd_cnt_ld` or `wd_cnt_rld` write | top event decode |
| `i_raw_w1c` | input | 1 | pulse | WDT | 0 | W1C commit to the raw register | top event decode |
| `i_rst_w1c` | input | 1 | pulse | WDT | 0 | W1C commit to `wd_rst_req` | top event decode |
| `i_halt` | input | 1 | level | WDT | 0 | DBGEN halt | CSR |
| `i_wdt_en` | input | 1 | level | WDT | 0 | Watchdog enable | CSR |
| `i_resen` | input | 1 | level | WDT | 1 | Reset enable | CSR |
| `i_irq_en` | input | 1 | level | WDT | 0 | Interrupt enable | CSR |
| `i_irq_raw` | input | 1 | level | WDT | 0 | Raw cause | CSR |
| `i_irq_inj` | input | 1 | level | WDT | 0 | Injection field | CSR |
| `o_raw_set` | output | 1 | pulse | WDT | 0 | Hardware set of the raw cause | CSR |
| `o_pending` | output | 1 | level | WDT | 0 | Pending state for `wd_dbg_stat.timeout_pending` | CSR |
| `o_service` | output | 1 | pulse | WDT | 0 | Qualified service | `u_vlsit_wdt_counter` |
| `o_cnt_stop` | output | 1 | level | WDT | 0 | Stop the counter: request now or earlier | `u_vlsit_wdt_counter` |
| `o_rst_set` | output | 1 | pulse | WDT | 0 | Hardware set of `wd_rst_req.req` | CSR |
| `o_rst_clr` | output | 1 | pulse | WDT | 0 | Clear of an active request; the counter reloads | `u_vlsit_wdt_counter` |
| `o_wdogres` | output | 1 | level | WDT | 0 | Reset request, high until `i_rst_n_wdog` is asserted or software clears it | parent |
| `o_int_wdog` | output | 1 | level | WDT | 0 | Interrupt | parent |

### 5.2 Interface groups and protocol

| Group | Ports | Protocol | Defined in |
|---|---|---|---|
| Counter | `i_cnt_val`, `o_service`, `o_cnt_stop`, `o_rst_clr` | Synchronous; the outputs act on the counter in the same cycle | TOP 10.1 |
| CSR | `i_irq_*`, `o_raw_set`, `i_raw_w1c`, `o_rst_set`, `i_rst_w1c` | One-cycle pulses; the CSR gives a hardware set priority over W1C | TOP 11.3 |
| Reset request | `o_wdogres` | Registered level to another clock domain; the receiver synchronizes and stores it | TOP 7.3 |

## 6. Parameters

| Parameter | Default | Legal values | Effect |
|---|---|---|---|
| `PARA_WD_DATA_WIDTH` | 32 | 32 | Counter width; other values are not qualified |

## 7. FSMs

No encoded FSM. Two flags hold the state; `mermaid` state diagram in TOP 10.1.

| Pending | Stopped | Meaning | Exits |
|---|---|---|---|
| 0 | 0 | No missed interval | Expiration → pending |
| 1 | 0 | First interval missed | Service or disable → not pending; expiration with `i_resen` = 1 and no service → stopped |
| 1 | 1 | Reset requested | `i_rst_n_wdog`, or `i_rst_w1c` → both flags 0 |

## 8. Waveforms

| WF ID | Function | Scenario | Figure |
|---|---|---|---|
| MWF-01 | MFN-01, MFN-04, MFN-06 | First timeout, disable, interrupt | [wf005_first_timeout_irq](../figures/wf005_first_timeout_irq.svg) |
| MWF-02 | MFN-02 | Second timeout | [wf007_second_timeout_reset](../figures/wf007_second_timeout_reset.svg) |
| MWF-03 | MFN-03 | Service | [wf006_clear_interrupt](../figures/wf006_clear_interrupt.svg) |
| MWF-04 | MFN-03 | Service in the expiration cycle | [wf011_w1c_second_expiry](../figures/wf011_w1c_second_expiry.svg) |
| MWF-05 | MFN-02 | LOAD write does not clear pending | [wf012_load_pending](../figures/wf012_load_pending.svg) |
| MWF-06 | MFN-05 | Injection | [wf010_irq_injection](../figures/wf010_irq_injection.svg) |
| MWF-07 | MFN-09 | Software clear of the request | [wf014_software_clear_request](../figures/wf014_software_clear_request.svg) |

## 9. Registers used

| Register.field | Access | Use in this module |
|---|---|---|
| `wd_irq_raw.timeout` | w1c | Set by `o_raw_set`; cleared by software |
| `wd_irq_en.timeout` | rw | Masks the interrupt |
| `wd_irq_inj.timeout` | rw | Rising edge sets the raw cause |
| `wd_dbg_stat.timeout_pending` | ro | Shows `o_pending` |
| `wd_rst_req.req` | w1c | Set by `o_rst_set`; a W1C arrives as `i_rst_w1c` |
| `wd_cnt_ctrl.wdt_en`, `wd_cnt_ctrl.dbgen`, `wd_cnt_ctrl.resen` | rw | Enable, halt, reset enable |

## 10. PPA

| Clock domain | Target frequency | Depth target | Deepest path of this module (estimate before synthesis) | Decision |
|---|---|---|---|---|
| CLK-WDT | 600 MHz | 12 levels | `i_cnt_val` → zero detect → expiration → reset request → `o_cnt_stop`: 9 levels, plus 3 in the counter | At the limit; see M03 |

Area estimate: 4 flip-flops and fewer than 100 gates.

## 11. Reset, errors and corner cases

- All flags reset to 0. Asserting `i_rst_n_wdog` ends the reset request at once; the SoC must store it first (TOP 7.3).
- Changes of `i_wdt_en` or `i_resen` do not end a request; they act after it ends. If the SoC never resets the WDT and software does not clear the request, `o_wdogres` stays high.
- `i_rst_w1c` without an active request has no effect. In the cycle that creates the request it is also ignored, so the set wins.
- The software clear does not change the raw cause. Software clears it separately.
- A service has no effect after a reset request; the raw cause can still be cleared, but the reset continues.
- With `i_resen` = 0 each further expiration keeps pending = 1 and reloads the counter.
- A raw cause that comes only from injection does not make a W1C a service.
- If injection and a real timeout both set the raw cause, one W1C clears both and is a service.
- `i_wdt_en`, `i_resen` and `i_halt` change at the commit edge, so a write that commits in the cycle of the second expiration does not stop the reset request (TOP 10.1).

## 12. Verification notes

| Item | Method | Check |
|---|---|---|
| MFN-01 to MFN-05 | Formal | INV-001 to INV-003; same-cycle table of TOP 10.1 |
| MFN-02, MFN-03 | Simulation | TEST-006, TEST-017, TEST-018 |
| MFN-06 | Formal | `o_int_wdog` equals the status of the previous cycle |
| MFN-07 | Simulation | TEST-021 |
| MFN-02, MFN-08, MFN-09 | Formal | INV-003, INV-004, INV-006 and INV-007; TEST-025 |

## 13. Open items

| ID | Item | Owner | Status |
|---|---|---|---|
| MOI-01 | A LOAD reload suppresses an expiration in the same cycle (TOP ASM-021) | User | Closed: confirmed by the user, 2026-12-25 |
