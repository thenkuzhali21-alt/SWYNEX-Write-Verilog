# SWYNEX-Write-Verilog
# VLSI Internship – Task 2: Write Verilog

## Project Overview
This task focuses on implementing a digital controller logic specification using Verilog HDL as part of the VLSI Design Internship.

## Objective
To translate the logic specification developed in Task 1 into a synthesizable Verilog module and verify its functionality through simulation.

## Logic Expression

`output_y = (~reset) & enable & input_a & input_b`

The output becomes HIGH only when reset is LOW and all other inputs are HIGH.

## Implementation
- Developed a synthesizable combinational logic module using Verilog HDL.
- Created a testbench to apply input combinations.
- Simulated the design and observed the output using waveform analysis.
- Verified normal, missing-input and constraint-violation cases.

## Input Signals
- `reset`
- `enable`
- `input_a`
- `input_b`

## Project Files
- `logic_specification.v` – Verilog design source.
- `logic_specification_tb.v` – Simulation testbench.
- `practice-data.csv` – Original supplied practice dataset.
- `data-dictionary.csv` – Input field descriptions.
- `validation-template.csv` – Supplied validation template.
- `validation_results.csv` – Expected and observed validation results.
- `evidence/` – Simulation screenshots and validation evidence.

## Tools Used
- Verilog HDL
- EDA Playground
- Icarus Verilog Simulator
- EPWave
- GitHub

## Learning Outcomes
Gained practical understanding of Verilog implementation, combinational logic design, testbench development, simulation and functional verification.

## Assumptions and Limitations
- The design uses active-HIGH reset.
- The circuit is combinational and does not require a clock.
- Input validation for missing and invalid values is performed at the testbench level.
- This is a simulated learning project using synthetic practice data.
