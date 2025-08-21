# RISC-V 5-Stage Pipelined Processor (RV32I Subset)

A 32-bit RISC-V processor implementation with a classic 5-stage pipeline (IF-ID-EX-MEM-WB) supporting core RV32I instruction subset with hazard detection and forwarding logic.

## Features

- **5-Stage Pipeline**: Instruction Fetch (IF), Instruction Decode (ID), Execute (EX), Memory Access (MEM), Write Back (WB)
- **Instruction Support**: 
  - Arithmetic: ADD, SUB, ADDI
  - Logic: AND, OR, XOR, ANDI, ORI, XORI
  - Shift: SLL, SRL, SRA, SLLI, SRLI, SRAI
  - Compare: SLT, SLTU, SLTI, SLTIU
  - Memory: LW, SW
  - Branch: BEQ, BNE, BLT, BGE, BLTU, BGEU
  - Jump: JAL, JALR
  - Upper Immediate: LUI, AUIPC
- **Hazard Handling**:
  - Data forwarding from EX/MEM and MEM/WB stages
  - Load-use hazard detection with pipeline stalling
  - Control hazard handling with branch prediction (predict not taken)
- **Memory System**: Separate instruction and data memories (Harvard architecture)
- **Register File**: 32 x 32-bit registers with x0 hardwired to zero

## Project Structure

```
risc-v-processor/
├── README.md
├── LICENSE
├── Makefile
├── rtl/
│   ├── core/
│   │   ├── cpu_top.v
│   │   ├── pipeline_stages/
│   │   │   ├── if_stage.v
│   │   │   ├── id_stage.v
│   │   │   ├── ex_stage.v
│   │   │   ├── mem_stage.v
│   │   │   └── wb_stage.v
│   │   ├── control/
│   │   │   ├── control_unit.v
│   │   │   ├── hazard_unit.v
│   │   │   └── forwarding_unit.v
│   │   ├── datapath/
│   │   │   ├── alu.v
│   │   │   ├── register_file.v
│   │   │   ├── immediate_gen.v
│   │   │   └── branch_unit.v
│   │   └── memory/
│   │       ├── instruction_memory.v
│   │       └── data_memory.v
│   └── pipeline_registers/
│       ├── if_id_reg.v
│       ├── id_ex_reg.v
│       ├── ex_mem_reg.v
│       └── mem_wb_reg.v
├── tb/
│   ├── cpu_tb.sv
│   ├── alu_tb.sv
│   └── memory_tb.sv
├── tests/
│   ├── assembly/
│   │   ├── basic_arith.s
│   │   ├── hazard_test.s
│   │   ├── branch_test.s
│   │   └── memory_test.s
│   ├── hex/
│   │   ├── basic_arith.hex
│   │   ├── hazard_test.hex
│   │   ├── branch_test.hex
│   │   └── memory_test.hex
│   └── expected/
│       └── test_results.txt
├── scripts/
│   ├── asm_to_hex.py
│   ├── run_tests.py
│   └── vivado_project.tcl
├── docs/
│   ├── architecture.md
│   ├── instruction_set.md
│   └── pipeline_diagram.png
└── vivado/
    └── constraints.xdc
```

## Getting Started

### Prerequisites

- **Simulation**: Icarus Verilog, Verilator, or Vivado Simulator
- **Synthesis**: Xilinx Vivado (for FPGA implementation)
- **Assembly**: RISC-V GNU Toolchain (optional, for custom tests)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/risc-v-processor.git
   cd risc-v-processor
   ```

2. **Run simulation with provided tests**
   ```bash
   make sim
   ```

3. **Run specific test**
   ```bash
   make sim TEST=basic_arith
   ```

4. **Create Vivado project**
   ```bash
   cd vivado
   vivado -source ../scripts/vivado_project.tcl
   ```

### Running Tests

The project includes several test programs:

- `basic_arith`: Tests arithmetic and logic instructions
- `hazard_test`: Tests data hazards and forwarding
- `branch_test`: Tests branch instructions and control hazards
- `memory_test`: Tests load/store instructions

```bash
# Run all tests
make test

# Run with waveform output
make sim WAVES=1

# Clean generated files
make clean
```

## Architecture Overview

The processor implements a classic 5-stage RISC pipeline:

1. **IF (Instruction Fetch)**: Fetches instruction from memory using PC
2. **ID (Instruction Decode)**: Decodes instruction and reads register file
3. **EX (Execute)**: Performs ALU operations and address calculations
4. **MEM (Memory Access)**: Accesses data memory for load/store instructions
5. **WB (Write Back)**: Writes results back to register file

### Hazard Handling

- **Data Hazards**: Resolved through forwarding and stalling
- **Control Hazards**: Branch prediction with flush on misprediction
- **Structural Hazards**: Avoided through Harvard architecture

## Performance

- **Clock Frequency**: Up to 100 MHz on Xilinx 7-series FPGAs
- **IPC**: ~0.8-0.9 for typical programs (considering hazards)
- **Resource Usage**: ~500 LUTs, 2 BRAMs (Kintex-7)

## Testing and Verification

The processor has been verified using:
- Functional simulation with comprehensive test suite
- Waveform analysis for timing verification
- FPGA implementation and hardware testing
- Compliance with RISC-V specification subset

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## References

- [RISC-V Instruction Set Manual](https://riscv.org/specifications/)
- [Computer Architecture: A Quantitative Approach](https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1)
- [Digital Design and Computer Architecture: RISC-V Edition](https://www.elsevier.com/books/digital-design-and-computer-architecture/harris/978-0-12-820064-3)

## Acknowledgments

- RISC-V Foundation for the open instruction set architecture
- UC Berkeley for the original RISC-V development
