# RPU: A Relational Processing Unit, Designed, Verified and Measured in Simulation

## Abstract

Many computational workloads, including knowledge graphs, scene graphs, multi-agent systems, and network analysis, rely on operations over binary relations.

A binary relation over \(N\) elements can be represented as an \(N \times N\) Boolean matrix, where each element indicates whether two entities are related.

The **Relational Processing Unit (RPU)** is an experimental processor architecture designed around binary relations as its native computational data type.

This research presents the development of a parametric multi-core RPU architecture, extending an initial 3×3 relational processing prototype into a scalable RTL design supporting seven relational operation families, scoreboard-based dependency management, banked memory, parity-based error detection, and cycle-level performance monitoring.

The architecture was evaluated through independent software-hardware co-simulation, randomized regression, directed mathematical tests, fault injection, and cycle-exact performance measurements.

The results demonstrate successful functional verification across 63 randomized configurations and approximately 16,700 executed jobs. Performance evaluation reveals that memory banking improves throughput, while in-order dispatch becomes the primary scaling bottleneck.

No CPU speed-up is claimed. The research focuses on architectural feasibility, functional correctness, measured performance characteristics, and future hardware development.

## 1. Introduction

Binary relations are fundamental structures in mathematics, computer science, and computational reasoning.

They appear in:

- Knowledge representation and knowledge graphs.
- Scene graphs and object relationships.
- Multi-agent systems.
- Network analysis.
- Dependency analysis.
- Relational reasoning systems.

A binary relation \(R\) over a set of \(N\) elements can be represented using a Boolean matrix:

\[
R[i][j] =
\begin{cases}
1 & \text{if element } i \text{ is related to } j\\
0 & \text{otherwise}
\end{cases}
\]

Conventional processors execute operations on these structures using scalar or SIMD instructions.

However, repeated relational computations raise an architectural question:

**Can a processor be designed with binary relations as its native computational operands rather than treating them as ordinary software-managed data structures?**

The Relational Processing Unit investigates this possibility through a dedicated hardware architecture.

The objective is to explore a relation-oriented processing model, evaluate its functional correctness, and understand its performance limitations.

The contribution is architectural and experimental rather than a new mathematical formulation of relational algebra.

## 2. Architectural Evolution

The project originated as a 3×3 relational processing prototype implemented in Logisim, supporting six relational property checks.

The initial design was subsequently expanded into a parametric multi-core RTL architecture.

The expanded architecture introduces:

- Multiple processing cores.
- Parametric Boolean relation matrices.
- Seven relational operation families.
- Command queue management.
- Scoreboard-based dependency tracking.
- Banked relation memory.
- Memory arbitration.
- Parity-based error detection.
- Performance monitoring.

The architecture was evaluated at matrix dimensions of 4×4, 8×8, and 16×16.

## 3. RPU Architecture

### 3.1 Architectural Specifications

| Parameter | Implemented Configuration |
|---|---|
| Native data type | Binary relation |
| Matrix representation | N×N Boolean matrix |
| Evaluated dimensions | N = 4, 8, 16 |
| Processing cores | 1 to 8 |
| Memory banks | 1 to 4 |
| Command queue | 16 entries |
| Dispatch mechanism | In-order |
| Dependency management | RAW, WAW, WAR scoreboard |
| Memory arbitration | Rotating-priority |
| Error detection | Per-word parity |
| Host interface | Host memory access port |
| Monitoring | Cycle, job, stall, grant and error counters |

### 3.2 Relational Operation Families

The architecture supports seven operation families.

**1. PROPS: Relational Properties**

Evaluates six relational property flags.

**2. COMPOSE: Relational Composition**

Performs Boolean relational composition.

**3. CONVERSE: Relational Converse**

Computes the converse of a relation.

**4. UNION: Relational Union**

Combines two relations using Boolean OR.

**5. INTER: Relational Intersection**

Combines two relations using Boolean AND.

**6. COMPL: Relational Complement**

Computes the Boolean complement of a relation.

**7. CLOSURE: Transitive Closure**

Computes transitive closure using the Warshall algorithm, processing one pivot per cycle.

### 3.3 Control and Scheduling

The control architecture uses a 16-entry command FIFO and an in-order dispatcher.

A scoreboard tracks three classes of dependencies:

- Read After Write (RAW).
- Write After Write (WAW).
- Write After Read (WAR).

This mechanism prevents conflicting operations from executing without the required dependency conditions being satisfied.

### 3.4 Memory Subsystem

The memory architecture uses banked relation memory with rotating-priority arbitration.

Each stored word includes a parity bit for error detection.

A host access interface provides memory loading and retrieval, while monitoring counters record memory stalls, arbitration grants, and detected errors.

## 4. Verification Methodology

Functional correctness was evaluated through co-simulation against an independent Python mathematical reference model.

The reference model implements relational operations from their mathematical definitions rather than directly reproducing the hardware implementation.

A different formulation of transitivity was used in the reference model to reduce the possibility of identical implementation errors in both systems.

### 4.1 Randomized Regression

| Verification Metric | Result |
|---|---:|
| Configurations tested | 63 |
| Configurations passed | 63 |
| Matrix dimensions | 4, 8, 16 |
| Core configurations | 1 to 8 |
| Memory banks | 1 to 4 |
| Dependency levels | 3 |
| Total executed jobs | Approximately 16,700 |

Every output word was compared against the independent reference model.

**Result: 63 out of 63 configurations passed.**

### 4.2 Directed Mathematical Testing

Five hand-labelled relation types were used to evaluate expected mathematical behaviour:

- Identity relation.
- Strict order relation.
- Equivalence relation.
- Three-element cycle.
- Empty relation.

**Result: 12 out of 12 directed tests passed.**

### 4.3 Fault Injection

A stored bit was deliberately corrupted to evaluate parity-based error detection.

The parity mechanism detected all 16 jobs that read the corrupted data.

A negative control also established that the verification methodology could identify deliberately corrupted results.

These tests provide evidence of functional correctness under the evaluated configurations, not a formal proof of correctness for every possible input.

## 5. Performance Evaluation

Performance measurements were obtained through cycle-exact RTL simulation.

They represent simulated hardware cycles, not measurements from a fabricated chip or FPGA.

### 5.1 Single-Operation Latency

| Operation | N=8 | N=16 |
|---|---:|---:|
| PROPS | 7 cycles | 7 cycles |
| CONVERSE | 7 cycles | 7 cycles |
| COMPL | 7 cycles | 7 cycles |
| COMPOSE | 9 cycles | 9 cycles |
| UNION | 9 cycles | 9 cycles |
| INTER | 9 cycles | 9 cycles |
| CLOSURE | 14 cycles | 22 cycles |

The results indicate that the evaluated operation latencies are not uniformly dependent on matrix dimension. Transitive closure exhibits a higher latency as the matrix dimension increases.

### 5.2 Multi-Core Throughput

The following benchmark evaluates 400 jobs using N=8 relations.

Throughput is expressed in cycles per completed job. Lower values indicate better throughput.

| Processing Cores | 1 Bank | 2 Banks | 4 Banks |
|---:|---:|---:|---:|
| 1 | 6.82 | 6.82 | 6.82 |
| 2 | 3.61 | 3.57 | 3.56 |
| 4 | 2.74 | 2.38 | 2.30 |
| 8 | 2.69 | 2.17 | 2.02 |

### 5.3 Performance Analysis

**Memory banking**

With four processing cores, memory-stall cycles decreased from 776 with one memory bank to 87 with four memory banks.

This indicates that memory contention significantly affects multi-core performance.

**Multi-core scaling**

The eight-core, four-bank configuration achieved approximately 3.4× throughput relative to the single-core configuration.

This is substantially below the theoretical 8× scaling target.

**Dispatch bottleneck**

The dominant bottleneck was in-order dispatch.

The queue head waited on dependency hazards for approximately 35–50% of cycles.

This suggests that the scheduling mechanism, rather than the processing cores alone, limits further throughput improvements.

Windowed out-of-order dispatch and register renaming are potential architectural improvements.

## 6. Hardware Synthesis Observations

Yosys was used to perform generic synthesis sanity checks.

The following results were obtained:

| Matrix Dimension | Generic Logic Cells |
|---|---:|
| N=4 | 757 |
| N=8 | 3,659 |

Doubling the matrix dimension resulted in approximately 4.8× the generic cell count.

This is consistent with the cubic complexity associated with the implemented composition array.

These figures represent generic synthesis cell counts. They should not be interpreted as physical silicon area, FPGA LUT utilization, or a complete hardware resource estimate.

Full N=16 core synthesis and full-chip synthesis were not completed.

## 7. Comparison Against a Conventional CPU Baseline

A single-threaded scalar C implementation compiled with GCC `-O2` was evaluated against the same job files.

Instead of presenting an unsupported speed-up claim, the comparison uses an estimated break-even RPU clock frequency.

| Matrix Dimension | Estimated Break-even Clock |
|---|---:|
| N=4 | Approximately 124 MHz |
| N=8 | Approximately 42 MHz |
| N=16 | Approximately 13 MHz |

These frequencies represent estimated thresholds required for the RPU to match the measured C baseline.

They are not verified operating frequencies.

The comparison has several limitations:

- The baseline is single-threaded.
- The workload is synthetic.
- Host-transfer overhead is excluded.
- FPGA timing closure has not been completed.
- Optimized multi-threaded CPU and GPU baselines have not been evaluated.

Consequently, the results establish a comparison framework rather than demonstrating a performance advantage over conventional processors.

## 8. Motherboard Architecture Model

The project also includes a logical motherboard model intended to represent the connectivity and supporting infrastructure around the RPU.

The model contains:

| Element | Count |
|---|---:|
| Components | 51 |
| Buses | 38 |
| Power rails | 11 |

Additional design elements include a Bill of Materials, PCB stack-up specification, and rule-lite design checks.

The motherboard remains a bus-level logical model.

It is not a completed physical PCB design. Pin-level netlists, Gerber files, signal-integrity analysis, power-integrity analysis, and thermal simulations have not been completed.

## 9. Research Limitations

The current research has several important limitations.

1. Full-design timing, area, and power measurements are unavailable.
2. Full N=16 core and chip synthesis were not completed.
3. The evaluated workloads are synthetic.
4. Relation dimensions are limited to N≤16.
5. Large-scale processing requires tiling and a fully implemented DRAM subsystem.
6. FPGA timing closure has not been performed.
7. CPU comparisons are limited to a single-threaded scalar baseline.
8. No real-world knowledge-graph or scene-graph workload evaluation has been completed.
9. A systematic prior-art survey remains necessary.

The architecture implements established relational algebra. Its contribution lies in the proposed hardware organization, functional verification, and experimental performance analysis.

## 10. Future Research Directions

Several development directions emerge from the experimental findings.

### 10.1 Improved Scheduling

The in-order dispatcher is the most significant identified bottleneck.

Future work should investigate:

- Windowed out-of-order dispatch.
- Register renaming.
- Improved dependency resolution.
- More efficient multi-core scheduling.

### 10.2 FPGA Implementation

An FPGA implementation is required to establish:

- Achievable operating frequency.
- Actual hardware resource utilization.
- Timing constraints.
- Power consumption.
- Physical memory performance.

### 10.3 Larger Relational Workloads

The current architecture supports relatively small relation matrices.

Future work should investigate tiled relational processing, larger memory systems, and DRAM integration.

### 10.4 Real-World Evaluation

The architecture should be evaluated against representative workloads from:

- Knowledge-graph processing.
- Scene-graph computation.
- Network analysis.
- Multi-agent relational reasoning.

Comparisons against optimized CPU and GPU implementations are also necessary.

## 11. Conclusion

The Relational Processing Unit demonstrates an experimentally evaluated multi-core hardware architecture that treats binary relations as native computational operands.

The design extends an initial 3×3 prototype into a parametric RTL architecture supporting seven relational operation families, dependency-aware dispatch, banked memory, parity-based error detection, and performance monitoring.

Functional verification achieved 63/63 successful randomized configurations, 12/12 directed tests, and successful detection of injected parity errors.

Performance measurements identified memory banking as an effective method of reducing memory stalls, while in-order dispatch emerged as the primary multi-core scaling bottleneck.

The tested eight-core, four-bank configuration achieved approximately 2.02 cycles per job for N=8 relations.

However, these results are limited to RTL simulation. Physical hardware performance, FPGA timing, area, and power remain unverified.

The RPU therefore represents an ongoing hardware architecture research project rather than a demonstrated replacement for conventional CPUs or GPUs.

Its next major milestone is FPGA implementation and evaluation against real relational workloads.
