# BASYS-3 UART COMMUNICATION BRIDGE

![Verilog](https://img.shields.io/badge/Language-Verilog-blue?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-Basys_3_FPGA-black?style=for-the-badge)
![Toolchain](https://img.shields.io/badge/Toolchain-Xilinx_Vivado-orange?style=for-the-badge)

## OVERVIEW
A complete bidrectional UART (Universal Asynchronous Receiver-Transmitter) implementation written in Verilog for the Digilent Basys-3 FPGA. 

This project establishes a reliable 9600-baud serial link between a host PC and the FPGA. It processes incoming ASCII data to display on the board's 7-segment display and LEDs, and transmits hardware switch states back to the PC terminal.

## SYSTEM ARCHITECTURE
*(Upload a high-contrast dark-mode block diagram here showing the clk, TX, RX, and data paths)*

### Core Modules:
* **`baud_rate_generator.v`**: Derives the 9600 baud timing ticks from the Basys-3 100MHz system clock.
* **`reciever.v`**: Samples the `rx` line, detects start/stop bits, and packages serial data into 8-bit parallel bytes.
* **`transmitter.v`**: Converts 8-bit parallel data from the hardware switches into a formatted serial stream out through the `tx` line.
* **`top.v`**: Instantiates the UART core, manages edge-detection for the transmit button, and includes binary-to-BCD logic for multiplexing the 7-segment display.

## HARDWARE I/O MAPPING
| PC/External | Basys-3 Component | FPGA Pin | Purpose |
| :--- | :--- | :--- | :--- |
| PuTTY (PC) | USB-UART `rx` / `tx` | B18 / A18 | Serial data lines |
| User Input | Switches [7:0] | V17 - W13 | 8-bit data payload to transmit |
| User Input | Top Button (`btn`) | T18 | Triggers transmission (Pulse) |
| User Input | Center Button (`rst`) | U18 | System reset / initialize TX idle |
| Output | LEDs [7:0] | U16 - V14 | Binary visualization of received ASCII |
| Output | 7-Segment Display | W7 - W4 | Decimal visualization of received ASCII |

## HOW TO RUN
1. Clone the repository and open Xilinx Vivado.
2. Create a new RTL project selecting part `xc7a35tcpg236-1` (Basys-3).
3. Import the `.v` files from the `/src` directory as design sources.
4. Import the `.xdc` file from the `/constraints` directory.
5. Generate the bitstream and program the device.
6. Open PuTTY (or any serial terminal) on the host PC. Connect to the board's COM port at **9600 baud** (Ensure 'Local Echo' is configured as needed).
