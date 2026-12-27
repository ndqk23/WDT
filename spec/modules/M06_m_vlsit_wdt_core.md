---
module: "m_vlsit_wdt_core"
top_specification: "../VLSIT_WDT_HDS.md"
revision: "0.1"
---

# M06. m_vlsit_wdt_core module specification

This file narrows the [TOP specification](../VLSIT_WDT_HDS.md) to one module and describes the target, not the supplied RTL. Status: approved with HDS v2.1, 2026-12-27.

## 1. Overview

| Item | Value |
|---|---|
| Module | `m_vlsit_wdt_core` |
| Parent and instance names | `m_vlsit_wdt_top` / `u_vlsit_wdt_core` |
| Purpose | Structural module that connects the counter and the timeout logic |
| TOP requirements implemented | REQ-FUNC-001 to REQ-FUNC-006, REQ-IRQ-001, REQ-IRQ-002, REQ-CSR-002, REQ-CSR-003, REQ-CSR-004, REQ-CSR-006, REQ-OBS-002, through its children |
| Clock and reset domains | CLK-WDT with `i_rst_n_wdog` |

## 2. Features

| Feature ID | Feature | Applicability | Requirement |
|---|---|---|---|
| MF-01 | Complete watchdog function in one clock domain | Always | REQ-FUNC-001 to REQ-FUNC-006 |

## 3. Functions

| Function ID | Function | Trigger | Observable result | Latency (cycles) | Requirement |
|---|---|---|---|---|---|
| MFN-01 | Timeout chain | Counter reaches 0 | Raw set, interrupt or reset request | See M04 | REQ-FUNC-003, REQ-FUNC-004 |
| MFN-02 | Reload feedback | Service, reset request or clear of the request | Counter reloads or stops in the same cycle | 0 | REQ-CSR-002, REQ-CSR-006, REQ-FUNC-004 |

## 4. Architecture

### 4.1 Function blocks and child instances

| Block | Type | Function | State elements | Inputs (from) | Outputs (to) |
|---|---|---|---|---|---|
| u_vlsit_wdt_counter | instance (`m_vlsit_wdt_counter`) | 32-bit down-counter | See M03 | Ports, `u_vlsit_wdt_int_rst` | `u_vlsit_wdt_int_rst`, `o_cnt_val` |
| u_vlsit_wdt_int_rst | instance (`m_vlsit_wdt_int_rst`) | Timeout, interrupt, reset request | See M04 | Ports, `u_vlsit_wdt_counter` | `u_vlsit_wdt_counter`, ports |

### 4.2 Block diagram

![Block diagram of m_vlsit_wdt_core](../figures/wdt_core_diagram.svg)

*Figure M06-1. Child instances of the core. The core has no function block of its own. Editable source: [wdt_core_diagram.drawio](../figures/wdt_core_diagram.drawio), [data](../figures/wdt_core_diagram_spec.json).*

## 5. Interface

### 5.1 Port table

| Port | Direction | Width | Signal type | Clock domain | Reset value | Function | Connected to |
|---|---|---|---|---|---|---|---|
| `i_clk_wdog` | input | 1 | clock | WDT | N/A | WDT clock | parent |
| `i_rst_n_wdog` | input | 1 | reset | WDT | 0 = reset | Active-low asynchronous reset | parent |
| `i_ld_write` | input | 1 | pulse | WDT | 0 | Reload strobe from a `wd_cnt_ld` or `wd_cnt_rld` write | counter, timeout logic |
| `i_raw_w1c` | input | 1 | pulse | WDT | 0 | Raw W1C strobe | timeout logic |
| `i_rst_w1c` | input | 1 | pulse | WDT | 0 | Request W1C strobe | timeout logic |
| `i_halt` | input | 1 | level | WDT | 0 | DBGEN halt | counter, timeout logic |
| `i_wdt_en` | input | 1 | level | WDT | 0 | Watchdog enable | counter, timeout logic |
| `i_resen` | input | 1 | level | WDT | 1 | Reset enable | timeout logic |
| `i_irq_en` | input | 1 | level | WDT | 0 | Interrupt enable | timeout logic |
| `i_irq_raw` | input | 1 | level | WDT | 0 | Raw cause | timeout logic |
| `i_irq_inj` | input | 1 | level | WDT | 0 | Injection field | timeout logic |
| `i_load_val` | input | 32 | data | WDT | 0xFFFFFFFF | LOAD value | counter |
| `o_cnt_val` | output | 32 | data | WDT | 0xFFFFFFFF | Counter value | CSR |
| `o_raw_set` | output | 1 | pulse | WDT | 0 | Hardware set of the raw cause | CSR |
| `o_rst_set` | output | 1 | pulse | WDT | 0 | Hardware set of `wd_rst_req.req` | CSR |
| `o_pending` | output | 1 | level | WDT | 0 | Pending state | CSR |
| `o_int_wdog` | output | 1 | level | WDT | 0 | Interrupt | parent |
| `o_wdogres` | output | 1 | level | WDT | 0 | Reset request | parent |

### 5.2 Interface groups and protocol

| Group | Ports | Protocol | Defined in |
|---|---|---|---|
| CSR control | `i_wdt_en`, `i_halt`, `i_resen`, `i_irq_*`, `i_load_val` | Synchronous register outputs | TOP 11.3 |
| Write events | `i_ld_write`, `i_raw_w1c`, `i_rst_w1c` | One-cycle pulses | TOP 11.3 |
| Status and outputs | `o_cnt_val`, `o_raw_set`, `o_rst_set`, `o_pending`, `o_int_wdog`, `o_wdogres` | Synchronous to CLK-WDT | TOP 10.4 |

## 6. Parameters

| Parameter | Default | Legal values | Effect |
|---|---|---|---|
| `PARA_WD_DATA_WIDTH` | 32 | 32 | Counter width; other values are not qualified |

## 7. FSMs

None: structural module.

## 8. Waveforms

| WF ID | Function | Scenario | Figure |
|---|---|---|---|
| MWF-01 | MFN-01 | First timeout | [wf005_first_timeout_irq](../figures/wf005_first_timeout_irq.svg) |
| MWF-02 | MFN-01 | Second timeout and reset request | [wf007_second_timeout_reset](../figures/wf007_second_timeout_reset.svg) |
| MWF-03 | MFN-02 | Service | [wf006_clear_interrupt](../figures/wf006_clear_interrupt.svg) |
| MWF-04 | MFN-02 | Service in the expiration cycle | [wf011_w1c_second_expiry](../figures/wf011_w1c_second_expiry.svg) |
| MWF-05 | MFN-02 | Software clear of the request | [wf014_software_clear_request](../figures/wf014_software_clear_request.svg) |

## 9. Registers used

The core uses register outputs of the CSR only; the fields are listed in M03 and M04.

## 10. PPA

| Clock domain | Target frequency | Depth target | Deepest path of this module (estimate before synthesis) | Decision |
|---|---|---|---|---|
| CLK-WDT | 600 MHz | 12 levels | Counter → timeout logic → counter: 12 levels, crosses two child modules | At the limit; keep the core as one synthesis group so that the path can be optimized across the children |

Area estimate: 36 flip-flops in the two children.

## 11. Reset, errors and corner cases

- All children share one reset, so there is no reset order inside the core.
- The path from `o_cnt_val` through the timeout logic back to the counter is not a combinational loop, because the counter register breaks it.

## 12. Verification notes

| Item | Method | Check |
|---|---|---|
| Connections | Lint, review | No open or crossed port; named connections only |
| MFN-01, MFN-02 | Simulation | TEST-004 to TEST-008, TEST-013 to TEST-018 |

## 13. Open items

None.
