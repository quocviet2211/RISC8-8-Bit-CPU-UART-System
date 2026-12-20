# RISC8 8-Bit CPU + UART System

This repository documents an 8-bit RISC8 processor connected to a UART transmitter and receiver. The project covers Verilog RTL design, functional simulation, synthesis, static timing analysis (STA), and physical design.

<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/1be4a820-ee4c-4db9-9421-cfab48b7c521" />

## 1. Project Overview

The system contains:
- 8-bit RISC8 CPU
- Program ROM and Data RAM
- UART transmitter (TX)
- UART receiver (RX)
- Memory-mapped address decoder and UART registers

The CPU executes instructions stored in Program ROM. It reads and writes data through the memory interface. UART registers are accessed using normal memory read and write operations.

## 2. Top-Level Architecture

```text
              +----------------+
              |   Program ROM  |
              +--------+-------+
                       |
                       v
              +----------------+
              |   RISC8 CPU    |
              +--------+-------+
                       |
                  Memory Bus
                       |
              +--------v-------+
              | Address Decode |
              |   + Read MUX   |
              +---+---------+--+
                  |         |
             +----v---+  +--v----------+
             | Data   |  | UART TX / RX|
             | RAM    |  |             |
             +--------+  +------+------+
                               |
                        Serial Interface
                               |
                         External Device
```

Main RTL blocks shown in the project:
- `risc8_uart_top.v` — top-level integration, address decoding, and read-data selection.
- `risc8_core.v` — RISC8 CPU core.
- `prog_rom.v` — program instruction memory.
- `data_ram.v` — data memory.
- `uart_tx.v` — UART transmitter.
- `uart_rx.v` — UART receiver.

Check the repository source tree for the exact filenames used in your implementation.

## 3. RISC8 CPU Core

The CPU includes:
- **Program Counter (PC):** holds the address of the next instruction.
- **Control / FSM:** decodes instructions and generates control signals.
- **Instruction Register:** stores the fetched instruction.
- **Register File:** stores general-purpose registers and supplies operands.
- **ALU:** performs arithmetic and logic operations on 8-bit operands.
- **Memory Interface:** generates address, read enable, write enable, and write data.

## 4. Memory Map

| Address | Register | Purpose |
|---|---|---|
| `0x00–0x0F` | Data RAM | Read and write data bytes |
| `0xF0` | `TXDATA` | Write a byte to start UART transmission |
| `0xF1` | `STATUS` | Read `tx_busy` and `rx_valid` status bits |
| `0xF2` | `RXDATA` | Read the received byte; clears `rx_valid` |

Memory sizes:
- Program ROM: **256 × 16-bit** instructions.
- Data RAM: **16 × 8-bit** data words.

## 5. UART Communication Protocol

The project uses **8N1 UART format**:
- 1 Start bit (logic 0)
- 8 Data bits
- No parity bit
- 1 Stop bit (logic 1)
- Data is transmitted **LSB first**
- The idle line is logic 1

The presentation specifies `CPB = 16` and a clock period of `5 ns`.

```text
Bit period = CPB × Clock period
           = 16 × 5 ns
           = 80 ns

Frame length = 1 Start + 8 Data + 1 Stop
             = 10 bits

Frame time = 10 × 80 ns
           = 800 ns
```

## 6. UART Transmitter (TX)

1. The CPU writes an 8-bit byte to `TXDATA` at address `0xF0`.
2. The top-level address decoder detects the write.
3. The transmitter loads the byte into its shift register.
4. The UART sends the Start bit, 8 data bits (LSB first), and Stop bit.
5. `tx_busy` stays high while transmission is active.
6. After the frame is sent, `tx_busy` returns low.

Important signals:
- `mem_wdata[7:0]` — byte supplied by the CPU.
- `sel_txdata` — indicates selection of the TXDATA register.
- `tx_busy` — indicates that the transmitter is active.
- `uart_tx` — serial output pin.

## 7. UART Receiver (RX)

1. The receiver monitors `uart_rx`.
2. A falling edge indicates the Start bit.
3. The receiver samples the serial data at the configured bit interval.
4. It collects 8 data bits, LSB first.
5. It checks the Stop bit.
6. The received byte is placed in `rx_byte` / RX buffer.
7. `rx_done` and `rx_valid` indicate that a byte has been received and is available.

Important signals:
- `uart_rx` — serial input pin.
- `rx_byte[7:0]` — received data byte.
- `rx_done` — receive-complete pulse.
- `rx_valid` — indicates that received data is available.

## 8. CPU–UART Integration

**Transmit path**

```text
CPU → TXDATA (0xF0) → UART TX → uart_tx pin
```

**Receive path**

```text
uart_rx pin → UART RX → RX buffer → RXDATA (0xF2) → CPU
```

**Status path**

```text
CPU reads STATUS (0xF1)
  - tx_busy: transmitter is active
  - rx_valid: received data is available
```

The CPU can poll `tx_busy` before sending another byte. When receive data is available, the CPU reads `RXDATA`. The RXDATA read clears the valid flag so the next byte can be accepted.

## 9. Simulation and Verification

The project presentation includes GTKWave evidence for:
- UART TX: `mem_wdata`, `sel_txdata`, `tx_busy`, and `uart_tx`.
- UART RX: `uart_rx`, `rx_byte`, `rx_done`, and `rx_valid`.
- RX examples shown in the waveform: `0x41` (ASCII `A`) and `0x7A` (ASCII `z`).

The TX waveform is used to inspect the Start bit, 8 data bits, and Stop bit. The RX waveform is used to confirm byte assembly and receive-valid behavior.

## 10. Synthesis and Equivalence Check

The synthesis flow uses Yosys:
1. Read and elaborate the Verilog RTL.
2. Check the design hierarchy.
3. Optimize the logic.
4. Map flip-flops and combinational logic to Sky130 standard cells.
5. Generate a technology-mapped gate-level netlist.

The project presentation reports the equivalence result: **“Circuits match uniquely.”**

## 11. Physical Design Flow

1. **Floorplanning** — define the core and die area.
2. **Placement** — assign standard cells to physical locations.
3. **Clock Tree Synthesis (CTS)** — distribute the clock.
4. **Routing** — connect cells using metal interconnects.
5. **Physical checks** — run DRC and LVS.
6. **Layout output** — generate the final GDSII database and inspect it in KLayout.

## 12. STA and Signoff Results

The following values are transcribed from the project's presentation signoff summary at the TT corner.

| Metric | Reported result | Status |
|---|---:|---|
| Setup WNS | `+0.852 ns` | PASS |
| Setup TNS | `0.000 ns` | PASS |
| Hold WNS | `+0.308 ns` | PASS |
| Hold TNS | `0.000 ns` | PASS |
| Clock skew | `0.032 ns` | PASS |
| Routing DRC errors | `0` | PASS |
| Magic DRC errors | `0` | PASS |
| KLayout DRC errors | `0` | PASS |
| LVS errors | `0` | PASS |
| Antenna violating nets | `0` | PASS |

Additional reported design metrics:

| Metric | Value |
|---|---:|
| Instances | 3,520 |
| Core area | 27,705.3 µm² |
| Utilization | 86.4% |
| Die box | 178.46 µm × 189.18 µm |

The presentation also notes an SS-corner setup WNS of `-2.758 ns` and hold WNS of `+0.345 ns` for information. The PASS summary above is specifically the reported TT-corner signoff summary; timing results depend on the process corner and constraints.

## 13. Tools and Technologies

- Verilog HDL — RTL design
- Yosys — synthesis and RTL schematic
- GTKWave — simulation waveform inspection
- SkyWater SKY130 — standard-cell technology
- Physical-design flow — floorplanning, placement, CTS, routing, and signoff
- KLayout — GDSII layout inspection
- STA — setup, hold, and clock-skew analysis

## 14. Project Result

The RISC8 CPU and UART system was presented as simulated, synthesized, and taken through physical-design signoff. The design demonstrates memory-mapped CPU-to-UART transmission, UART-to-CPU reception, RTL-to-netlist synthesis, timing analysis, and physical layout implementation.
