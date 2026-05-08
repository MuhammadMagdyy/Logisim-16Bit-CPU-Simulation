# 16-Bit Computer Architecture Simulation

A complete simulation of a 16-bit computer system designed in **Logisim 2.7.1**. This project demonstrates the fundamental principles of computer organization, including instruction fetching, decoding, and execution through a custom-built CPU and ALU.

## 🚀 Architecture Overview
The system utilizes a 16-bit data path and is synchronized by a global clock. It features a modular design where each major component of the von Neumann architecture is represented.

### **1. System Interconnect & Main Board**
The main circuit integrates the registers, memory, and control logic onto a common bus.

![Main Architecture](log_img1.jpg)

* **Registers**: Includes the Accumulator (AC), Data Register (DR), Instruction Register (IR), and Address Register (AR).
* **Memory**: A RAM module capable of storing 16-bit instructions and data.
* **Program Counter (PC)**: Manages the sequence of execution.

### **2. Arithmetic Logic Unit (ALU)**
The ALU is the computational engine of the CPU. It processes 16-bit operands from the registers to perform arithmetic and logical operations.

![ALU Design](log_img2.jpg)

* **Arithmetic Logic**: High-speed addition and subtraction logic.
* **Logical Operations**: Bitwise AND, OR, XOR, and NOT operations.
* **Selection Logic**: A multiplexer-based selection system controlled by the instruction decoder.

### **3. Control Unit & Timing**
The control unit orchestrates the "Fetch-Decode-Execute" cycle. It uses a sequence of timing signals (T-states) to ensure data moves between registers at the correct moments.

![Control Unit](log_img3.jpg)

* **Hardwired Logic**: Uses combinatorial logic to translate opcodes into control signals.
* **Instruction Decoder**: Extracts the operation type from the Instruction Register (IR).

### **4. Detailed Sub-circuits**
The project includes specialized sub-circuits for complex bit-manipulation and status flags.

![Sub-circuits](log_img4.jpg)

---

## 🛠 Instruction Set Architecture (ISA)
This simulation supports various instructions, including:
* **Memory Reference**: LDA (Load to AC), STA (Store AC to Memory).
* **Register Reference**: CLA (Clear AC), CMA (Complement AC).
* **Arithmetic/Logic**: ADD, SUB, AND, OR.

## ⚙️ Requirements & Usage
1. Download **Logisim 2.7.1**.
2. Open `Milestone 2.circ`.
3. Enable the clock (**Ctrl+K**) or use the **Poke Tool** to manually step through instructions.
4. Monitor the registers to see data transformation in real-time.
