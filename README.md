# UART-IP-Core
Verilog-based UART Transmitter and Receiver IP Core designed and verified using Xilinx Vivado 2016.2

# UART IP Core – Verilog Implementation

## 1. Project Overview

This project implements a Universal Asynchronous Receiver Transmitter (UART) IP Core using Verilog HDL.

The design includes independent UART Transmitter and Receiver modules, a baud rate generator, and a top-level integration module.

The project was developed and verified using **Xilinx Vivado 2016.2**, used verilog for the source code and testbench code.

## 2. Target Device and Tools

| Parameter | Details |
|---|---|
| FPGA Family | Artix-7 |
| Target Part | `xc7a35tcpg236-1` |
| HDL | Verilog |
| Design Tool | Xilinx Vivado 2016.2 |
| Simulation | Vivado XSim |
| Clock Frequency | 100 MHz |
| Baud Rate | 9600 bps |
| Data Width | 8 bits |

## 3. Architecture

The UART IP Core consists of the following modules:

- **Baud Generator:** Generates the baud tick for UART transmission.
- **UART Transmitter:** Converts parallel data into serial data.
- **UART Receiver:** Converts incoming serial data into parallel data.
- **UART Top Module:** Integrates the transmitter, receiver, and baud generator.

## 4. UART Frame Format

The design uses an 8-bit UART frame with:

- 1 Start Bit
- 8 Data Bits (LSB first)
- 1 Stop Bit
- No parity bit

## 5. Verification

The following simulations were completed successfully:

- Baud generator timing verification.
- UART transmitter standalone verification.
- UART receiver standalone verification.
- UART TX-to-RX loopback verification.

**Loopback Test Result:**

| Parameter | Result |
|---|---|
| Transmitted Data | `8'hA5` |
| Received Data | `8'hA5` |
| Verification | PASS |

Console output:

```text
UART LOOPBACK TEST PASSED
TX DATA = a5
RX DATA = a5
```

## 6. FPGA Resource Utilization

| Resource | Used |
|---|---:|
| Slice LUTs | 106 |
| Slice Registers | 106 |
| Slices | 54 |
| Bonded IOB | 25 |
| BUFGCTRL | 1 |
| BRAM | 0 |
| DSP | 0 |

## 7. Timing Analysis

A 100 MHz clock constraint was added using an XDC file.

```tcl
create_clock -name sys_clk -period 10.000 [get_ports clk]
```

Timing analysis was performed using Vivado's implemented-design reports.

*Final timing results should be added after confirming the updated Timing Summary.*

## 8. Project Files

| File | Description |
|---|---|
| `baud_generator.v` | Baud tick generation |
| `uart_tx.v` | UART transmitter |
| `uart_rx.v` | UART receiver |
| `uart_top.v` | Top-level integration |
| `tb_uart_top.v` | Loopback testbench |
| `uart_constraints.xdc` | Clock constraint |

## 9. Current Project Status

- [x] Baud generator verification
- [x] UART TX verification
- [x] UART RX verification
- [x] UART loopback verification
- [x] RTL synthesis
- [x] FPGA implementation
- [x] Resource utilization analysis
- [x] Clock constraint preparation
- [ ] Final timing verification
- [ ] IP packaging

## 10. Future Improvements

- Configurable baud rate.
- Configurable data width.
- Parity generation and checking.
- FIFO-based buffering.
- AXI4-Lite interface integration.

## Author

**Karthik Ummadi**

M.Tech – VLSI System Design

Project: UART IP Core using Verilog HDL
