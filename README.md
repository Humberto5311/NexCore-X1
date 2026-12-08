# NexCore X1™

Experimental 64-bit RISC-V CPU architecture featuring superscalar execution, RVV 512-bit vector acceleration, Harvard architecture, and high-performance multi-core design.

---

## 📊 Status

### ✅ Completed

- Architecture Specification
- White Paper REV 4.0
- ALU 64-bit v1
- Validation Testbench

### 🚧 In Progress

- Register File (32x64-bit)
- Program Counter
- Instruction Fetch
- RV64 Decoder

### 📅 Planned

- 13-Stage Pipeline
- Out-of-Order Scheduler
- RVV 512-bit Execution Unit
- FPGA Prototype

---

## 🏗️ Architecture

| Feature | Specification |
|----------|-------------|
| ISA | RISC-V RV64GC |
| Vector Extension | RVV 512-bit |
| Pipeline | 13 Stages |
| IPC | 4 |
| Architecture | Harvard 512-bit |
| SMT | Up to 4-Way |

---

## 🎯 Project Goal

Create an experimental high-performance RISC-V architecture focused on:

- Vector Computing
- High Throughput Execution
- Multi-Core Scalability
- Hardware-Software Co-Design
- Open Architecture Research

The long-term goal is to explore new approaches to performance, efficiency, and accessibility in modern processor design.

---

## 🛣️ Development Roadmap

### Phase 1 — Architecture & Validation ✅

- Microarchitecture Design
- Performance Modeling
- White Paper
- ALU Implementation
- Testbench Validation

### Phase 2 — RTL Development 🚧

- Register File
- Program Counter
- Fetch Unit
- Decoder
- Execute Unit
- Writeback

### Phase 3 — Core Bring-Up

- 13-Stage Pipeline
- Hazard Detection
- Register Renaming
- Out-of-Order Scheduling

### Phase 4 — Advanced Features

- RVV 512-bit Execution
- Branch Prediction
- Cache Hierarchy
- SMT Support

### Phase 5 — FPGA Prototype

- FPGA Synthesis
- Hardware Validation
- Performance Testing
- Linux Bring-Up (Research Target)

---

## 📂 Project Structure

```text
rtl/
 ├── nexcore_alu.v
 ├── nexcore_regfile.v
 ├── nexcore_pc.v
 └── nexcore_decoder.v

tb/
 ├── tb_nexcore_alu.v
 └── validation/

docs/
 ├── WhitePaper_REV4.pdf
 └── Architecture/

scripts/
 └── verification/
```

---

## ⚠️ Disclaimer

NexCore X1 is an experimental and educational processor architecture project.

Performance figures and benchmark estimates currently represent theoretical peak targets based on mathematical modeling and architecture research. Real-world results will be validated through RTL simulation, FPGA prototyping, and future hardware testing.

---

## 📜 License

This project is licensed under the **Mozilla Public License 2.0 (MPL-2.0)**.

See the `LICENSE` file for details.

---

**NexCore X1™**  
*Exploring the future of open high-performance RISC-V computing.*
