# 4-to-1 Multiplexer using Verilog HDL

## 📖 Overview

This project implements a **4-to-1 Multiplexer** using **Verilog HDL**. The design selects one of four input signals based on a 2-bit select line and forwards the selected input to the output. The functionality is verified using a dedicated Verilog testbench and simulation waveform.

---

## ✨ Features

- Verilog HDL implementation
- Synthesizable RTL design
- Case statement based implementation
- Dedicated Verilog testbench
- Functional verification through simulation
- Clean and modular coding style

---

## 📂 Project Structure

```
05_4x1_Multiplexer_Verilog

├── multiplexer.v
├── multiplexer_tb.v
├── multiplexer_waveform.png
└── README.md
```

---

## ⚙️ Inputs and Outputs

### Inputs

| Signal | Width | Description |
|--------|------|-------------|
| sel | 2 bits | Select lines |
| i0 | 1 bit | Input 0 |
| i1 | 1 bit | Input 1 |
| i2 | 1 bit | Input 2 |
| i3 | 1 bit | Input 3 |

### Output

| Signal | Width | Description |
|--------|------|-------------|
| out | 1 bit | Selected output |

---

## 📊 Functional Description

The 4-to-1 Multiplexer selects one of four input signals (`i0`, `i1`, `i2`, or `i3`) depending on the value of the 2-bit select signal (`sel`). Only the selected input is propagated to the output while the remaining inputs are ignored.

### Truth Table

| Select (sel) | Output |
|--------------|--------|
| 00 | i0 |
| 01 | i1 |
| 10 | i2 |
| 11 | i3 |

---

## 🧪 Simulation

The design was verified using a Verilog testbench by applying all possible select line combinations while keeping the input signals fixed. The simulation waveform confirms that the output correctly follows the selected input.

Simulation waveform:

**multiplexer_waveform.png**

---

## 🛠️ Tools Used

- Verilog HDL
- Xilinx Vivado Simulator

---

## 📚 Concepts Used

- RTL Design
- Combinational Logic
- Multiplexer
- Case Statement
- Testbench Development

---

## 🚀 Future Improvements

- Parameterize the number of inputs
- Add enable signal
- Design an N-to-1 generic multiplexer

---

## 👩‍💻 Author

Khushi Garg
