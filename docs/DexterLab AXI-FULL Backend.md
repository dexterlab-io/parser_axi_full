# DexterLab AXI-FULL Backend

(Version 1.3.0)

This document provides a high-level overview of the DexterLab AXI-FULL backend.

The AXI-FULL backend is responsible for translating protocol-independent DexterLab commands into AXI4-compliant bus transactions while preserving the command semantics defined by the DexterLab architecture.

It serves as the protocol execution layer of the AXI-FULL variant and provides support for:

- Single transfers
- Multi-beat bursts
- FIFO transactions
- WRAP transactions
- WSTRB propagation
- AWREGION propagation
- ARREGION propagation
- AXI response handling
- Deterministic command completion

This document focuses on backend responsibilities and behavior.

Detailed implementation information is provided in the architecture-specific documents referenced throughout this guide.

---

# 1. Architecture Context

The AXI-FULL backend operates within the standard DexterLab execution architecture:

```text
Parser / Master
        |
        v
     Arbiter
        |
        v
 AXI-FULL Backend
        |
        v
      AXI4 Bus
```

The backend is protocol-specific but command-independent.

Command semantics are defined by the DexterLab command architecture.

Protocol execution is implemented entirely inside the AXI-FULL backend.

---

# 2. Purpose

The AXI-FULL backend enables the DexterLab ecosystem to communicate with:

- AXI-based RAMs
- Memory controllers
- On-chip peripherals
- SoC subsystems
- Verification models
- Custom AXI slave devices

The backend converts protocol-independent commands into valid AXI4 transactions while maintaining deterministic execution behavior.

---

# 3. Backend Responsibilities

The AXI-FULL backend is responsible for:

```text
Command Execution

Address Generation

Burst Sequencing

AXI Protocol Handling

Response Generation

Error Reporting

Command Completion
```

The backend is not responsible for:

```text
Command Parsing

Command Validation

Ownership Management

Arbitration Decisions
```

These functions belong to the Parser and Arbiter layers.

---

# 4. Supported Features

## Basic Transfers

Supported operations:

```text
READ

WRITE

CHECK

WSTRB_WRITE
```

---

## Burst Operations

Supported operations:

```text
BURST_READ

BURST_WRITE

BURST_CHECK
```

---

## Wrap Operations

Supported operations:

```text
WRAP_READ

WRAP_WRITE

WRAP_CHECK
```

---

## FIFO Operations

Supported operations:

```text
FIFO_READ

FIFO_WRITE

FIFO_CHECK
```

---

## AXI Features

Supported AXI functionality:

```text
Multi-Beat Bursts

INCR Bursts

WRAP Bursts

Byte Enables (WSTRB)

AWREGION

ARREGION

Read Responses

Write Responses

Backpressure Handling

Protocol-Compliant Handshakes
```

---

# 5. Supported Burst Types

The backend implements the following burst modes.

---

## SINGLE

One address phase.

One data beat.

One completion response.

---

## INCR

Address increments every beat.

Example:

```text
Addr

Addr + Size

Addr + 2*Size
```

---

## FIFO

Address remains constant for all beats.

Example:

```text
Addr

Addr

Addr
```

---

## WRAP

Address wraps inside a defined address boundary according to AXI4 rules.

Wrap legality is validated by the command layer.

Wrap address generation is implemented by the backend.

---

# 6. Interfaces

The AXI-FULL backend communicates through the standard DexterLab interfaces.

---

## Command Interface

Commands are received through:

```text
t_cmd_out
```

Examples:

```text
Address

Length

Burst Type

Write Data

WSTRB

Protocol Attributes

Command ID

cmd_lock
```

---

## Response Control Interface

Response acceptance is controlled through:

```text
t_rsp_out
```

including:

```text
rsp_ready

rsp_err_ready
```

---

## Response Interface

Execution results are generated through:

```text
t_rsp_in
```

including:

```text
rsp_valid
rsp_data

rsp_last

rsp_err_valid

rsp_err_code

rsp_err_addr
rsp_err_beat

rsp_err_id

rsp_end_cmd
```

---

# 7. Command Execution Model

The AXI-FULL backend follows the standard DexterLab execution sequence.

```text
Command Reception
          |
          v
Execution Configuration
          |
          v
AXI Transaction Generation
          |
          v
Response Processing
          |
          v
Response Publication
          |
          v
Command Completion
```

Completion occurs through:

```text
rsp_end_cmd
```

---

# 8. AXI Channel Support

The backend implements all five AXI channels.

---

## Write Address Channel

```text
AWVALID
AWREADY

AWADDR
AWLEN

AWSIZE

AWREGION

AWBURST
```

---

## Write Data Channel

```text
WVALID

WREADY

WDATA
WSTRB

WLAST
```

---

## Write Response Channel

```text
BVALID

BREADY

BRESP
```

---

## Read Address Channel

```text
ARVALID
ARREADY

ARADDR

ARLEN

ARSIZE

ARREGION

ARBURST
```

---

## Read Data Channel

```text
RVALID

RREADY

RDATA

RRESP

RLAST
```

---

# 9. Response Model

The backend converts AXI responses into standardized DexterLab responses.

Supported AXI responses:

```text
OKAY

EXOKAY

SLVERR

DECERR
```

The Response Handler:

- Decodes AXI responses
- Generates DexterLab responses
- Reports errors
- Generates command completion

All responses are delivered through:

```text
t_rsp_in
```

---

# 10. Error Handling

The backend supports deterministic error reporting.

Error sources include:

```text
Alignment Violations

Boundary Violations

Burst Violations

Timeout Conditions

Protocol Violations

AXI Slave Errors
```

Error information is reported through:

```text
rsp_err_valid

rsp_err_code

rsp_err_addr

rsp_err_beat

rsp_err_id
```

Detailed definitions are documented in:

```text
DexterLab AXI-FULL Error Model.md
```

---

# 11. Locked Command Support

The command interface supports:

```text
cmd_lock
```

used for protected command sequences.

Important:

```text
cmd_lock does not modify AXI protocol behavior.
```

Ownership management is performed by the Arbiter.

The backend remains ownership-agnostic and executes transactions normally.

---

# 12. Simulation Support

Two simulation environments are provided.

---

## GHDL

Provides:

```text
Fast Simulation

Makefile Automation

Waveform Generation

Regression Testing
```

Documentation:

```text
sim_ghdl.md
```

---

## Vivado / XSIM

Provides:

```text
Protocol-Level Debugging

Waveform Inspection

Interactive GUI Analysis

AXI Channel Verification
```

Documentation:

```text
sim_vivado.md
```

---

# 13. Integration Overview

The backend integrates into:

```text
RAM Systems

Peripherals

Verification Environments

AXI Interconnects

SoC Architectures
```

Integration requirements include:

- Consistent clock domain
- Proper reset handling
- AXI-compliant slaves
- Correct burst support
- Optional REGION support when used by the target system

Detailed integration guidelines are documented in:

```text
DexterLab AXI-FULL Integration Guide.md
```

---

# 14. Related Documentation

This document is part of the AXI-FULL backend documentation suite.

Technical references:

```text
DexterLab AXI-FULL Architecture.md

DexterLab AXI-FULL Architecture Diagrams.md

DexterLab AXI-FULL Command Mapping.md

DexterLab AXI-FULL Timing Specification.md

DexterLab AXI-FULL Error Model.md

DexterLab AXI-FULL Integration Guide.md
```

Core DexterLab references:

```text
Architecture Overview

Command Interface

Command Flow

Arbiter Specification

Design Principles

Verification Methodology
```

---

# 15. Summary

The AXI-FULL backend provides the AXI4 protocol execution layer of the DexterLab ecosystem.

It supports:

```text
Single Transfers

INCR Bursts

FIFO Transactions

WRAP Transactions

WSTRB Propagation

AWREGION Propagation

ARREGION Propagation

AXI Response Handling

Error Reporting

Command Completion
```

through a deterministic, synchronous, and standards-compliant implementation.

The backend integrates seamlessly with the DexterLab command architecture and is suitable for simulation, verification, integration, future system expansion, and complete AXI4 protocol validation including REGION-aware systems.

---

# End of Document
