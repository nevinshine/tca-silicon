# TCA Silicon

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Target](https://img.shields.io/badge/Target-Ibex%20RISC--V-orange)](#)
[![Status](https://img.shields.io/badge/Status-Experimental-yellow)](#)

The **Trusted Computing Architecture (TCA) Silicon** repository documents and develops a hardware-security research architecture for the Sentinel Stack. TCA explores semantic policy enforcement at the processor architecture level through taint-aware execution mediation and architectural Information Flow Control (IFC).

The research investigates how software-defined security intent could be carried into processor execution and enforced at memory-operation boundaries, reducing reliance on operating-system privilege boundaries alone.

The current implementation is primarily a QEMU-based semantic simulation. Physical RTL enforcement, FPGA validation, and silicon-level guarantees remain future engineering objectives.

## Research Status

TCA Silicon is currently an experimental research and simulation prototype.

The project's validation documentation reports the following behaviours demonstrated within the customized QEMU simulation environment:

- Custom RISC-V exception semantics for TCA intent violations.
- Simulated architectural taint propagation.
- Custom trap routing to Machine Mode.
- Synchronous handling of simulated unauthorized memory operations.

These results concern the simulator's execution model. They do not establish equivalent guarantees in synthesized or physical hardware.

The project does **not** currently provide:

- A completed TCA-enabled RTL implementation.
- Synthesized hardware enforcement guarantees.
- Physical timing characterization.
- Side-channel resistance.
- Speculative execution protection.
- FPGA or ASIC validation.
- Formal verification of the architectural security invariants.

See [VALIDATION.md](VALIDATION.md), [LIMITATIONS.md](LIMITATIONS.md), and [ROADMAP.md](ROADMAP.md) for the detailed research status.

## Overview

Modern hardware architectures typically rely on MMU boundaries and privilege levels to isolate software components. However, these abstractions do not independently prevent every form of unauthorized information flow, particularly when an attacker gains control over privileged execution.

**TCA** investigates whether software security intent can be represented in architectural state and evaluated during monitored memory operations.

The proposed architecture introduces four principal mechanisms:

* **Compiler-Linked Intent Propagation:** The intended integration connects software intent instrumentation from the Telos language and Sentinel LLVM passes with the processor-side enforcement model. Compiler-to-hardware propagation remains an integration objective rather than a completed end-to-end implementation in this repository. An example compiler-side intent marker is `llvm.telos.intent.start`.

* **Taint-Aware Execution Mediation:** The simulated architecture maintains taint state associated with execution and evaluates monitored memory operations. Current QEMU validation uses a boolean taint flag per CPU execution context, rather than fine-grained per-register or per-cache-line tracking.

* **Architectural Information Flow Control:** The design defines source and sink regions and evaluates whether a monitored store operation is permitted under the configured intent state. Current intent resolution is simulated using a static bounds check; it does not implement complete cryptographic intent verification.

* **Custom Exception Semantics:** The simulation introduces `RISCV_EXCP_TCA_INTENT_VIOLATION` (`0x1b`) for unauthorized information-flow operations. The documented simulator behaviour aborts the affected transaction and routes execution to the Machine Mode trap handler.

These mechanisms describe the intended security architecture and the semantics explored through simulation. They should not be interpreted as already implemented physical processor guarantees.

## Architecture

The hardware research targets the [lowRISC Ibex](https://github.com/lowRISC/ibex) 32-bit RISC-V processor core.

The repository currently includes the Ibex source as a Git submodule, pinned to a specific upstream revision. The TCA-specific RTL modifications described in the architectural specification have not yet been completed in this repository.

### Core Components

- `rtl/ibex`: Git submodule containing the baseline lowRISC Ibex RTL implementation.
- `synth/synth.ys`: Initial Yosys synthesis script intended to support the TCA-enabled RTL integration. Its current source paths and references to TCA-specific RTL need to be reconciled with the repository layout before it can serve as a working synthesis flow.
- `sim/`: Reserved for simulation-related work.
- `tb/`: Reserved for RTL testbench development.
- `waveforms/`: Reserved for waveform and simulation artifacts.
- `docs/`: Additional architectural references, including CSR definitions and exception semantics.

### Architectural Model

The research architecture defines three principal custom CSRs:

| CSR | Address | Intended role |
|---|---:|---|
| `CSR_TCA_CFG` | `0x802` | Intent configuration |
| `CSR_TCA_ADDR0` | `0x803` | Taint source bounds |
| `CSR_TCA_ADDR1` | `0x804` | Taint sink bounds |

The simulated model uses these architectural definitions to represent intent configuration, sensitive memory regions, and restricted egress regions.

The proposed enforcement path is:

```text
Software Intent
      |
      v
Compiler Instrumentation
      |
      v
Architectural Intent State
      |
      v
Memory Operation
      |
      v
Taint and Sink Evaluation
      |
      v
Intent Authorization
      |
      +------ Authorized ------> Continue Execution
      |
      +------ Unauthorized ---> TCA Exception (0x1b)
                                      |
                                      v
                                Machine Mode
```

This is the intended architectural enforcement model. The current QEMU simulation implements a simplified version of its semantics and does not establish that the same path exists in physical RTL.

## Validation Stages

The project follows four sequential research and engineering phases.

| Phase | Objective | Current status |
|---|---|---|
| Phase 1 | QEMU semantic validation | Completed according to project validation records |
| Phase 2 | Verilator and RTL validation | Planned |
| Phase 3 | FPGA synthesis and validation | Planned |
| Phase 4 | Physical timing characterization | Planned |

### Phase 1: QEMU Semantic Validation

The initial research phase evaluates the architectural semantics in a customized QEMU RISC-V simulator.

The documented validation covers:

- Custom exception routing.
- Simulated taint-state propagation.
- Machine Mode trap handling.
- Deterministic exception behaviour for configured policy violations.

The simulator is maintained separately from this repository. The current repository does not include the QEMU fork or a self-contained reproduction of its validation results.

### Phase 2: RTL Validation

The next phase is intended to translate the simulated semantics into synthesizable RTL around the Ibex core.

Planned work includes:

- Implementing the TCA-specific CSR registers.
- Introducing taint-tracking state into the processor datapath.
- Integrating mediation logic into the load/store path.
- Developing Verilator-based testbenches.
- Checking exception assertion and transaction-abort behaviour at the RTL level.

### Phase 3: FPGA Synthesis

This phase aims to evaluate the TCA-enabled processor on an FPGA platform.

Planned work includes:

- Synthesizing the modified Ibex core.
- Measuring logic and resource overhead.
- Characterizing timing constraints.
- Testing architectural behaviour on physical FPGA hardware.

### Phase 4: Physical Timing and Advanced Research

The final research phase is intended to investigate physical implementation constraints and security properties not covered by the initial simulation.

Potential research areas include:

- Physical timing characterization.
- Speculative execution interactions.
- Transient information-flow leakage.
- Side-channel resilience.
- Eventual ASIC implementation research.

These are research objectives, not currently demonstrated capabilities.

## Getting Started

### Prerequisites

The following tools are relevant to the planned development and validation workflow:

- [Yosys](https://yosyshq.net/yosys/) — RTL synthesis.
- [Verilator](https://www.veripool.org/verilator/) — cycle-accurate RTL simulation.
- [RISC-V GNU Compiler Toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain) — RISC-V software and test-payload compilation.
- Git — repository and submodule management.

A working TCA RTL synthesis flow is not yet available. Installing these tools does not, by itself, make the current TCA hardware implementation synthesizable.

### Initialization

The repository uses a Git submodule for the baseline Ibex core. Clone recursively to initialize it:

```bash
git clone --recursive https://github.com/nevinshine/tca-silicon.git
cd tca-silicon
```

If the repository was cloned without the recursive flag, initialize the submodule manually:

```bash
git submodule update --init --recursive
```

Verify that the Ibex submodule is present:

```bash
git submodule status
```

### Synthesis

The repository currently contains an initial Yosys script at:

```text
synth/synth.ys
```

However, the script is not yet a verified TCA synthesis flow. Its current source references use an `ibex/rtl/` path, while the submodule is located at `rtl/ibex/`. It also references a TCA-specific decoder file that is not present in the pinned Ibex submodule.

Therefore, the following command is retained as the intended synthesis entry point, but it should not be expected to produce a working TCA-enabled core in the current repository state:

```bash
yosys -s synth/synth.ys
```

The synthesis script, custom RTL, and submodule integration must be brought into alignment before hardware synthesis can be treated as a validated workflow.

## Integration with Sentinel Stack

TCA Silicon is designed as the architectural enforcement component of the broader Sentinel Stack research direction.

The intended integration connects processor-level enforcement with software-side intent representation and instrumentation.

* **RISC-V QEMU Simulator:** The `riscv-tca-sim` QEMU fork is the external simulation environment referenced by the project validation documentation. It provides the environment for exploring TCA exception semantics and simulated architectural taint behaviour. It is not included as a submodule or implementation component in this repository.

* **Telos Compiler:** The `telos-lang` project is the intended source of software-level intent representation and compiler instrumentation.

* **SentinelPass:** The LLVM plugin is intended to support compiler-side instrumentation and propagation of security intent into the execution model.

The complete compiler-to-simulator-to-hardware integration remains a research objective. The current repository documents the architectural relationship rather than providing a fully integrated end-to-end implementation.

## Additional Documentation

The repository maintains separate documents for the security architecture and its validation boundaries:

| Document | Description |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architectural model, taint semantics, enforcement pipeline, and trust boundaries |
| [SECURITY_MODEL.md](SECURITY_MODEL.md) | Protected assets, adversary capabilities, and out-of-scope threats |
| [INVARIANTS.md](INVARIANTS.md) | Intended architectural security invariants |
| [VALIDATION.md](VALIDATION.md) | Validation evidence and implementation status |
| [LIMITATIONS.md](LIMITATIONS.md) | Known limitations and unproven security properties |
| [ROADMAP.md](ROADMAP.md) | Engineering phases and future milestones |
| [docs/csr_reference.md](docs/csr_reference.md) | TCA CSR definitions and intended semantics |
| [docs/exception_matrix.md](docs/exception_matrix.md) | Custom exception definitions and trap behaviour |

## License

This project is licensed under the Apache License, Version 2.0. See the [LICENSE](LICENSE) file for details.
