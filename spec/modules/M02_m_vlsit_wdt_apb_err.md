---
module: "m_vlsit_wdt_apb_err"
top_specification: "../VLSIT_WDT_HDS.md"
revision: "0.1"
---

# M02. m_vlsit_wdt_apb_err module specification

This file narrows the [TOP specification](../VLSIT_WDT_HDS.md) to one module and describes the target, not the supplied RTL. Status: approved with HDS v2.1, 2026-12-27.

## 1. Overview

| Item | Value |
|---|---|
| Module | `m_vlsit_wdt_apb_err` |
| Parent and instance names | `m_vlsit_wdt_top` / `u_vlsit_wdt_apb_err` |
| Purpose | Finds APB addresses that are misaligned or outside the register map |
| TOP requirements implemented | REQ-ERR-001, REQ-IF-002 |
| Clock and reset domains | CLK-APB signals; combinational, no clock or reset port |

## 2. Features

| Feature ID | Feature | Applicability | Requirement |
|---|---|---|---|
| MF-01 | Alignment check | Always | REQ-ERR-001 |
| MF-02 | Register-map check | Always | REQ-ERR-001 |

## 3. Functions

| Function ID | Function | Trigger | Observable result | Latency (cycles) | Requirement |
|---|---|---|---|---|---|
| MFN-01 | Alignment check | PADDR bits [1:0] are not 0 | `o_err` = 1 | 0 | REQ-ERR-001 |
| MFN-02 | Map check | Address is not 0x0000 and not in 0x1004 to 0x1028 | `o_err` = 1 | 0 | REQ-ERR-001 |

## 4. Architecture

### 4.1 Function blocks and child instances

| Block | Type | Function | State elements | Inputs (from) | Outputs (to) |
|---|---|---|---|---|---|
| Alignment check | function | OR of `i_paddr[1:0]` | None | `i_paddr` | Error merge |
| Map range check | function | Compares with 0x0000 and the range 0x1004 to 0x1028 | None | `i_paddr` | Error merge |
| Error merge | function | OR of both checks | None | Both checks | `o_err` |

### 4.2 Block diagram

![Block diagram of m_vlsit_wdt_apb_err](../figures/m02_apb_err_diagram.svg)

*Figure M02-1. Function blocks of the address check. Editable source: [m02_apb_err_diagram.drawio](../figures/m02_apb_err_diagram.drawio), [data](../figures/m02_apb_err_diagram_spec.json).*

## 5. Interface

### 5.1 Port table

| Port | Direction | Width | Signal type | Clock domain | Reset value | Function | Connected to |
|---|---|---|---|---|---|---|---|
| `i_paddr` | input | 16 | data | APB | N/A | Local byte address | parent |
| `o_err` | output | 1 | level | APB | N/A | Address error | Reject merge of the parent |

### 5.2 Interface groups and protocol

| Group | Ports | Protocol | Defined in |
|---|---|---|---|
| Address check | `i_paddr`, `o_err` | Combinational; the CSR uses the result in the SETUP phase only | TOP 11.3 |

## 6. Parameters

None. The map limits are constants from the CSR workbook. The supplied parameters `PARA_APB_DATA_WIDTH` and `PARA_RESDIV_MAX` are removed with the `resdiv` check.

## 7. FSMs

None: combinational module.

## 8. Waveforms

| WF ID | Function | Scenario | Figure |
|---|---|---|---|
| MWF-01 | MFN-01, MFN-02 | Address errors | [wf009_lock_and_errors](../figures/wf009_lock_and_errors.svg) |
| MWF-02 | MFN-01, MFN-02 | Valid address, no error | [wf002_apb_read_wait](../figures/wf002_apb_read_wait.svg) |

## 9. Registers used

None. The module uses the address map of the workbook, not a register field.

## 10. PPA

| Clock domain | Target frequency | Depth target | Deepest path of this module (estimate before synthesis) | Decision |
|---|---|---|---|---|
| CLK-APB | 600 MHz | 12 levels | `i_paddr` → range compare → `o_err`: 6 levels | Within target; the parent and the CSR add about 4 levels |

Area estimate: no flip-flop; fewer than 50 gates.

## 11. Reset, errors and corner cases

- `o_err` may change at any time between transfers; it has a meaning only in the SETUP phase.
- 0x0002 is misaligned, 0x1000 is unmapped, 0x1028 (`wd_rst_req`) is the last valid address and 0x102C is unmapped.
- The check does not depend on the direction or on the write data.

## 12. Verification notes

| Item | Method | Check |
|---|---|---|
| MFN-01, MFN-02 | Formal | `o_err` equals the map definition for all 65,536 addresses |
| Map limits | Review | Limits match the first and last offset of the workbook |

## 13. Open items

None.
