---
module: "m_vlsit_wdt_rst_pulse"
top_specification: "../VLSIT_WDT_HDS.md"
revision: "0.1"
---

# M05. m_vlsit_wdt_rst_pulse module specification

This file narrows the [TOP specification](../VLSIT_WDT_HDS.md) to one module and describes the target, not the supplied RTL. Status: draft for user review.

## 1. Overview

| Item | Value |
|---|---|
| Module | `m_vlsit_wdt_rst_pulse` |
| Parent and instance names | `m_vlsit_wdt_core` / `u_vlsit_wdt_rst_pulse` |
| Purpose | Turns a one-cycle request into a reset pulse of an exact number of WDT periods |
| TOP requirements implemented | REQ-FUNC-005; supports REQ-RESET-003 |
| Clock and reset domains | CLK-WDT with `i_rst_n_wdog` |

## 2. Features

| Feature ID | Feature | Applicability | Requirement |
|---|---|---|---|
| MF-01 | Exact width of 1 to 256 periods | Always | REQ-FUNC-005 |
| MF-02 | Width captured at the request | Always | REQ-FUNC-005 |

## 3. Functions

| Function ID | Function | Trigger | Observable result | Latency (cycles) | Requirement |
|---|---|---|---|---|---|
| MFN-01 | Pulse start | `i_rst_set` = 1 | `o_wdogres` = 1; width captured | 1 | REQ-FUNC-005 |
| MFN-02 | Pulse end | Remaining count is 0 | `o_wdogres` = 0 after `i_pulse_m1` + 1 periods | 1 | REQ-FUNC-005 |

## 4. Architecture

### 4.1 Function blocks and child instances

| Block | Type | Function | State elements | Inputs (from) | Outputs (to) |
|---|---|---|---|---|---|
| Pulse length counter | function | Loads `i_pulse_m1` at the request and counts down while the pulse is active | `reg_len_cnt` (8) | `i_rst_set`, `i_pulse_m1`, pulse output register | Pulse output register |
| Pulse output register | function | Set by the request; cleared when the remaining count is 0 | `reg_rst` (1) | `i_rst_set`, pulse length counter | `o_wdogres`, pulse length counter |

### 4.2 Block diagram

![Block diagram of m_vlsit_wdt_rst_pulse](../figures/m05_rst_pulse_diagram.svg)

*Figure M05-1. Function blocks of the pulse generator. Editable source: [m05_rst_pulse_diagram.drawio](../figures/m05_rst_pulse_diagram.drawio), [data](../figures/m05_rst_pulse_diagram_spec.json).*

## 5. Interface

### 5.1 Port table

| Port | Direction | Width | Signal type | Clock domain | Reset value | Function | Connected to |
|---|---|---|---|---|---|---|---|
| `i_clk_wdog` | input | 1 | clock | WDT | N/A | WDT clock | parent |
| `i_rst_n_wdog` | input | 1 | reset | WDT | 0 = reset | Active-low asynchronous reset | parent |
| `i_rst_set` | input | 1 | pulse | WDT | 0 | Reset request | `u_vlsit_wdt_int_rst` |
| `i_pulse_m1` | input | 8 | data | WDT | 0x45 | Width minus one | CSR |
| `o_wdogres` | output | 1 | pulse | WDT | 0 | Active-high reset pulse | parent |

### 5.2 Interface groups and protocol

| Group | Ports | Protocol | Defined in |
|---|---|---|---|
| Request | `i_rst_set`, `i_pulse_m1` | One-cycle pulse; the width must be valid in the same cycle | TOP 10.4 |
| Reset output | `o_wdogres` | Registered pulse to another clock domain; the receiver captures and stores it | TOP 7.3 |

## 6. Parameters

None. The widths are fixed: 32-bit counter, 8-bit pulse field, 16-bit address.

## 7. FSMs

None: a one-bit active flag and a counter.

## 8. Waveforms

| WF ID | Function | Scenario | Figure |
|---|---|---|---|
| MWF-01 | MFN-01, MFN-02 | `pulse_m1` = 2, enable falls during the pulse | [wf007_second_timeout_reset](../figures/wf007_second_timeout_reset.svg) |
| MWF-02 | MFN-01, MFN-02 | `pulse_m1` = 1 | [wf012_load_pending](../figures/wf012_load_pending.svg) |

## 9. Registers used

| Register.field | Access | Use in this module |
|---|---|---|
| `wd_cnt_ctrl.pulse_m1` | rw | Width minus one; reset value 0x45, which is also the minimum for the 26 MHz reset controller |

## 10. PPA

| Clock domain | Target frequency | Depth target | Deepest path of this module (estimate before synthesis) | Decision |
|---|---|---|---|---|
| CLK-WDT | 600 MHz | 12 levels | `reg_len_cnt` → zero detect → `reg_rst`: 4 levels | Within target |

Area estimate: 9 flip-flops and fewer than 60 gates. No activity except during a pulse.

## 11. Reset, errors and corner cases

- Asserting `i_rst_n_wdog` ends the pulse at once. The SoC must store the request first (TOP 7.3).
- `i_pulse_m1` = 0 gives a pulse of one period; 255 gives 256 periods.
- Changes of `i_pulse_m1`, `wdt_en` or `resen` during the pulse have no effect.
- A second request cannot occur before a WDT reset (INV-003).

## 12. Verification notes

| Item | Method | Check |
|---|---|---|
| MFN-01, MFN-02 | Formal | Pulse length equals the captured value + 1 for all 256 values |
| Capture at 26 MHz | Integration simulation | TEST-019 with random phase |

## 13. Open items

None.
