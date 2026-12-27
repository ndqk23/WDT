---
module: "m_vlsit_wdt_counter"
top_specification: "../VLSIT_WDT_HDS.md"
revision: "0.1"
---

# M03. m_vlsit_wdt_counter module specification

This file narrows the [TOP specification](../VLSIT_WDT_HDS.md) to one module and describes the target, not the supplied RTL. Status: approved with HDS v2.1, 2026-12-27.

## 1. Overview

| Item | Value |
|---|---|
| Module | `m_vlsit_wdt_counter` |
| Parent and instance names | `m_vlsit_wdt_core` / `u_vlsit_wdt_counter` |
| Purpose | Holds, reloads or decrements the 32-bit watchdog counter |
| TOP requirements implemented | REQ-FUNC-001, REQ-FUNC-002, REQ-FUNC-004, REQ-FUNC-006, REQ-CSR-002, REQ-CSR-004, REQ-CSR-006 |
| Clock and reset domains | CLK-WDT with `i_rst_n_wdog` |

## 2. Features

| Feature ID | Feature | Applicability | Requirement |
|---|---|---|---|
| MF-01 | 32-bit down-counter with automatic reload | Always | REQ-FUNC-001, REQ-FUNC-003 |
| MF-02 | Reload by LOAD write, `wd_cnt_rld` write or service | Always | REQ-FUNC-001, REQ-CSR-002, REQ-CSR-004 |
| MF-03 | Hold for halt and after a reset request | Always | REQ-FUNC-004, REQ-FUNC-006 |
| MF-04 | Reload when software clears a reset request | Always | REQ-CSR-006 |

## 3. Functions

| Function ID | Function | Trigger | Observable result | Latency (cycles) | Requirement |
|---|---|---|---|---|---|
| MFN-01 | Decrement | Enabled, no other condition | Counter − 1 | 1 | REQ-FUNC-001 |
| MFN-02 | Automatic reload | Counter is 0 while counting | Counter = LOAD | 1 | REQ-FUNC-003 |
| MFN-03 | Commanded reload | `i_ld_write` or `i_service` | Counter = LOAD, also while halted | 1 | REQ-FUNC-001, REQ-CSR-002 |
| MFN-04 | Disabled | `i_wdt_en` = 0 | Counter follows LOAD | 1 | REQ-FUNC-002 |
| MFN-05 | Hold | `i_cnt_stop` without `i_rst_clr`, or `i_halt` without a reload | Counter unchanged | 1 | REQ-FUNC-004, REQ-FUNC-006 |
| MFN-06 | Restart | `i_rst_clr` | Counter = LOAD, also while stopped | 1 | REQ-CSR-006 |

## 4. Architecture

### 4.1 Function blocks and child instances

| Block | Type | Function | State elements | Inputs (from) | Outputs (to) |
|---|---|---|---|---|---|
| Reload/hold priority | function | Selects hold, load or count in the order request clear, stop, disabled, reload strobe, service, halt, zero, decrement | None | Ports, zero detect | Counter register |
| Zero detect | function | High when the counter is 0 | None | Counter register | Reload/hold priority |
| Decrement | function | Counter − 1 | None | Counter register | Counter register |
| Counter register | function | Stores the count; reset to 0xFFFFFFFF | `reg_count` (32) | Priority, decrement, `i_load_val` | `o_cnt_val`, zero detect, decrement |

### 4.2 Block diagram

![Block diagram of m_vlsit_wdt_counter](../figures/m03_counter_diagram.svg)

*Figure M03-1. Function blocks of the counter. Editable source: [m03_counter_diagram.drawio](../figures/m03_counter_diagram.drawio), [data](../figures/m03_counter_diagram_spec.json).*

## 5. Interface

### 5.1 Port table

| Port | Direction | Width | Signal type | Clock domain | Reset value | Function | Connected to |
|---|---|---|---|---|---|---|---|
| `i_clk_wdog` | input | 1 | clock | WDT | N/A | WDT clock | parent |
| `i_rst_n_wdog` | input | 1 | reset | WDT | 0 = reset | Active-low asynchronous reset | parent |
| `i_wdt_en` | input | 1 | level | WDT | 0 | Watchdog enable | CSR |
| `i_ld_write` | input | 1 | pulse | WDT | 0 | Reload strobe from a `wd_cnt_ld` or `wd_cnt_rld` write | top event decode |
| `i_service` | input | 1 | pulse | WDT | 0 | Service of a pending timeout | `u_vlsit_wdt_int_rst` |
| `i_rst_clr` | input | 1 | pulse | WDT | 0 | Clear of an active reset request | `u_vlsit_wdt_int_rst` |
| `i_halt` | input | 1 | level | WDT | 0 | DBGEN halt | CSR |
| `i_cnt_stop` | input | 1 | level | WDT | 0 | Reset requested in this or an earlier cycle | `u_vlsit_wdt_int_rst` |
| `i_load_val` | input | 32 | data | WDT | 0xFFFFFFFF | LOAD value | CSR |
| `o_cnt_val` | output | 32 | data | WDT | 0xFFFFFFFF | Counter value | CSR, `u_vlsit_wdt_int_rst` |

### 5.2 Interface groups and protocol

| Group | Ports | Protocol | Defined in |
|---|---|---|---|
| Control | `i_wdt_en`, `i_halt`, `i_cnt_stop` | Synchronous levels | TOP 10.1 |
| Reload events | `i_ld_write`, `i_service`, `i_rst_clr` | One-cycle pulses; no back-pressure | TOP 11.3 |
| Count | `o_cnt_val` | Changes every cycle; readers in another domain need a capture register in CLK-WDT | TOP 7.2 |

## 6. Parameters

| Parameter | Default | Legal values | Effect |
|---|---|---|---|
| `PARA_WD_DATA_WIDTH` | 32 | 32 | Counter width; other values are not qualified |

## 7. FSMs

None: the next value depends only on the counter and the inputs; see the priority table in TOP 10.1.

## 8. Waveforms

| WF ID | Function | Scenario | Figure |
|---|---|---|---|
| MWF-01 | MFN-01, MFN-02, MFN-03 | LOAD write, count and automatic reload | [wf004_counter_readback](../figures/wf004_counter_readback.svg) |
| MWF-02 | MFN-03 | Service reload | [wf006_clear_interrupt](../figures/wf006_clear_interrupt.svg) |
| MWF-03 | MFN-04 | Disable | [wf005_first_timeout_irq](../figures/wf005_first_timeout_irq.svg) |
| MWF-04 | MFN-05 | Halt with LOAD write | [wf008_debug_halt](../figures/wf008_debug_halt.svg) |
| MWF-05 | MFN-05 | Stop after a reset request | [wf007_second_timeout_reset](../figures/wf007_second_timeout_reset.svg) |
| MWF-06 | MFN-06 | Restart after a software clear | [wf014_software_clear_request](../figures/wf014_software_clear_request.svg) |

## 9. Registers used

| Register.field | Access | Use in this module |
|---|---|---|
| `wd_cnt_ld.load` | rw | Reload value |
| `wd_cnt_rld.reload` | wo | A write of 1 reaches this module as `i_ld_write` |
| `wd_cnt_ctrl.wdt_en` | rw | Enable |
| `wd_cnt_ctrl.dbgen` | rw | Halt |
| `wd_cnt_val.cnt_val` | ro | Shows `o_cnt_val` |

## 10. PPA

| Clock domain | Target frequency | Depth target | Deepest path of this module (estimate before synthesis) | Decision |
|---|---|---|---|---|
| CLK-WDT | 600 MHz | 12 levels | Zero detect (4) → timeout module (5) → `i_cnt_stop` → select and fan-out buffers (3): 12 levels | At the limit. A zero flag stored together with the counter is allowed; it must equal "counter is 0" in every cycle |

Area estimate: 32 flip-flops and the 32-bit decrement and select logic; this module has the highest switching activity of the IP.

## 11. Reset, errors and corner cases

- Reset value is 0xFFFFFFFF, equal to the reset value of LOAD.
- LOAD = 0 keeps the counter at 0, so every enabled cycle is an expiration.
- `i_ld_write` and `i_service` in one cycle give one reload.
- After a reset request the value stays unchanged, also when `i_wdt_en` falls, until `i_rst_n_wdog` is asserted or `i_rst_clr` is high.

## 12. Verification notes

| Item | Method | Check |
|---|---|---|
| MFN-01 to MFN-06 | Formal | Next value follows the priority table for all input combinations |
| Interval | Simulation | LOAD + 1 periods for 0, 1, 2 and a large value; TEST-004 |
| Hold | Formal | INV-004 |

## 13. Open items

None.
