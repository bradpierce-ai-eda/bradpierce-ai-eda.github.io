# Automated Hardware Synthesis at Scale: A View From The Trenches

Simone Campanoni, Eric P. Astor, Johan Euphrosine, Ted Hong, Nelson Liang, Alex Light, Angelo Matni, Rich Mckeever, Erin Moore, Tipp Moseley, David Plass, Sean Purser-Haskell, Parthasarathy Ranganathan, Paul Rigge, Chris Songer, Shengbo Xu, Robert Hundt (Google)

*IEEE Micro*, accepted author's manuscript, 2026. DOI: [10.1109/MM.2026.3743049](https://doi.org/10.1109/MM.2026.3743049).

> **About this edition:** This is an unofficial Markdown transcription of the accepted author's manuscript, which was published under the [Creative Commons Attribution 4.0 International (CC BY 4.0) license](https://creativecommons.org/licenses/by/4.0/). [Original PDF](https://bradpierce.ai/xls.pdf) · [Attribution and publication details](https://bradpierce.ai/xls/) · [Markdown source](https://bradpierce.ai/xls.md) · [HTML edition](https://bradpierce.ai/xls.html).
>
> Text, headings, table, captions, figures, footnotes and references are retained; pagination, typographic layout and discretionary line breaks are changed for reflow, and source-code links, image descriptions and a text transcription of the code in Figure 2 are added. Figures are cropped from the original PDF. The template running headers, placeholder publication details and repeated footer notices are omitted here. The manuscript displays the template copyright notice © 2021 IEEE on its first page. The original PDF remains the authoritative copy.
>
> **Editorial code links** point to the public [XLS repository snapshot](https://github.com/google/xls/tree/f679a9867fb68c692555b70864d3a6cf9a3c789b) (commit `f679a9867fb68c692555b70864d3a6cf9a3c789b`, inspected December 15, 2026). They are independently added navigation aids, not links endorsed by the authors or evidence that this exact commit was used in their evaluation.

## Abstract

The rapid evolution of machine learning (ML) demands agile hardware accelerator development. Historically, producing these performance-critical chips required large engineering teams to manually write optimized SystemVerilog RTL—an expensive, slow, and non-portable process. This paper introduces XLS, an IR-centric compilation toolchain that successfully replaces this traditional workflow. Engineers implement designs in DSLX, a high-level functional language that wraps the XLS IR. Adopting XLS enables rapid micro-architectural iteration, allowing hardware development to match the velocity of evolving AI workloads while meeting rigorous performance-power-area targets.

With the advent of AI, cutting-edge products rely on rapidly evolving machine learning (ML) models. Hardware accelerators for ML training and inference must continuously adapt to keep pace. However, pushing manufacturing limits (in area, frequency, power, and thermal limits) currently requires workload-specific micro-architectures meticulously optimized in manual SystemVerilog RTL. This manual process is slow, non-portable, and prohibitively inflates design verification (DV) costs and timelines [11](#ref-11). Consequently, producing a next-generation chip costs tens of millions of dollars and takes over a year. This unsustainable overhead prevents companies from exploring the vast design space or supporting multiple critical chip variants (e.g., training, inference, mobile, server) without paying a severe performance "tax".

While the research community has proposed high-level hardware design languages to reduce design time, they often come at the prohibitive cost of significantly inflating the DV process [10](#ref-10). Furthermore, existing high-level frameworks [1](#ref-1) [3](#ref-3) [10](#ref-10) lack extensive compiler optimizations and automatic target-specific pipelining essential for scalable production.

To overcome these barriers, we designed and built DSLX (a functional, time-insensitive language) and XLS (an IR-centric compilation toolchain). Developed over seven years, this system enables compilers to automatically optimize, pipeline, and retarget a single hardware design to diverse operating points and derivative use cases, accelerating both design and verification at scale.

## Our Company Requirements

While SystemVerilog and VHDL remain the essential "assembly code" of physical design handoff, they are inadequate for the rapid architectural exploration required by modern ML and HPC accelerators. Domain-Specific Languages (DSLs) and High-Level Synthesis (HLS) can address this gap. Table 1 evaluates open-source, production-proven HLS frameworks against our strict requirements.

### Performance-Power-Area Parity is a Gateway for Adoption

High-level languages must achieve Performance-Power-Area (PPA) parity with hand-written RTL within standard development cycles, as even single-digit percentage variations can cause product failure.

### The Need for Domain-Specific Languages

Traditional C/C++ HLS is unsuitable due to a fundamental mismatch between sequential, program-counter-centric language models and massive hardware parallelism, resulting in sub-optimal latency, area, and compilation stability. DSLs offer a superior paradigm to achieve RTL-equivalent efficiency.

### The Need for an Optimization-Oriented Compiler

Meeting production-grade PPA requires a compiler capable of deep structural, semantic, and trade-off optimizations. Existing tools fall short: Chisel performs basic structural lowering (e.g., common-subexpression elimination) but leaves semantic optimization (e.g., BDD-based minimization) and latency-area trade-offs to downstream RTL synthesis. BlueSpec’s optimizations are strictly confined to its execution semantics.

### Automatically Adapting to Targets is Essential

Modern accelerators must target diverse operating points, frequencies, and process nodes (e.g., TSMC N3). Manually modifying RTL for each target is unsustainable. We require high-level abstractions that can automatically generate target-specific pipeline structures and execute technology-dependent optimizations—capabilities missing in current HLS compilers.

![Diagram of the XLS toolchain: DSLX, front-end, time insensitive IR, middle-end, back-end, SystemVerilog, plus testing, equivalence, fuzzing, simulation, visualization, and a C++ interface.](https://bradpierce.ai/xls/figures/figure-1.png)

*FIGURE 1. XLS: IR-centric design to go beyond code generation.*

### Speeding Up Design Must Not Make DV Worse

Higher design abstractions must not inflate Design Verification (DV) complexity. While software-style testing and fuzzing are standard, production flows also require hardware-oriented verification (e.g., reachability assertions), C/C++ reference model integration, and support for high-level Engineering Change Orders (ECOs) near tape-out to minimize physical design disruptions.

### Our Conclusion

Our needs demand a statically typed DSL that enables advanced optimizations, automates target-specific pipeline scheduling, and treats DV as a first-class citizen. While BlueSpec offers high abstraction and Chisel provides robust structural lowering, neither meets our comprehensive requirements (Table 1).

Combining them proved impractical, prompting us to build the DSLX language and XLS compiler framework from scratch. Developed over seven years, DSLX and XLS are fully open-source and have been proven in production for several years.

## XLS

XLS is a high-level synthesis (HLS) toolchain that produces synthesizable SystemVerilog from time-insensitive data-flow descriptions. Designed to match handwritten RTL performance, enable automatic adaptation, and lower design verification (DV) costs, XLS operates as an IR-centric compiler (Figure 1). This IR captures full hardware semantics without constraining the micro-architectural target.

The compilation pipeline consists of three main stages:

| System | Structural optimizations | Semantic optimizations | Tradeoff optimizations | Pipeline generation | Technology-dependent optimization | Software testing | Hardware testing | Fuzzing | C/C++ API | ECO |
|---|---|---|---|---|---|---|---|---|---|---|
| BlueSpec compiler | limited | X | X | X | X | V | X | X | X | X |
| Chisel compiler | V | X | X | limited | V | X | V | X | limited | X |
| XLS (this paper) | V | V | V | V | V | V | V | V | V | V |

*TABLE 1. Production-ready systems capable of generating SystemVerilog from domain-specific languages.*

**Editorial note:** The original grouped column headings (Optimizations, Adaptability, DV) are expanded here into plain-text headings. V and X reproduce the original marks.

- Front-ends: Translate source languages into the XLS IR.

- Middle-end: Optimizes the IR using a comprehensive suite (Table 1) guided by user-specified technology constraints (e.g., TSMC N3).

- Back-end: Generates highly optimized SystemVerilog from the final IR.

Beyond compilation, XLS includes a robust developer ecosystem featuring verification tools (fuzzers, simulators, and formal equivalence checkers), IR visualization utilities (for area and critical path analysis), parallel unit testing, and a C++ API for custom tooling integration.

> **Editorial code links:** [IR conversion](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/dslx/ir_convert/ir_converter.cc); [optimization pipeline](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/optimization_pass_pipeline.cc); [scheduling and code generation entry point](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/tools/codegen_main.cc#L97-L128); [IR visualizer JSON generation](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/visualization/ir_viz/ir_to_json.cc).

### Intermediate Representation (IR)

The XLS IR is a pure dataflow, time-insensitive representation specifying computation (what ) without micro-architectural details (how ), allowing the compiler to target diverse pipeline depths and clock frequencies. By employing a static single assignment (SSA) “sea of nodes” structure—free of the control flow constructs and phi nodes typical of LLVM—the IR greatly simplifies middle-end analysis, optimization, and code generation.

> **Editorial code links:** [IR nodes](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/ir/node.h); [IR types](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/ir/type.h); [operation definitions](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/ir/op.proto).

#### Types

The fundamental XLS IR type is a statically sized bit sequence of arbitrary width (e.g., `bits[147]`), allowing precise bit-width specification for maximal compiler optimization. The IR also supports statically sized, homogeneous arrays (minimum one element) and heterogeneous tuples (which can be empty); both permit arbitrary nesting of bits, arrays, and other tuples. Finally, the token type enforces strict execution ordering among side-effecting operations (e.g., I/O channels).

#### Functions

Functions are stateless, acyclic, non-recursive computational blocks (e.g., additions, multiplications) that map zero or more input parameters to a single output.

#### Processes

XLS IR supports communicating sequential processes (procs), which are stateful abstractions with recurrent state. At each activation, a proc reads and modifies its state, communicates with other procs via FIFO channels, and can invoke functions.

Procs in XLS IR act as elements in a Kahn Process Network [7](#ref-7) (KPNs)[^1]. A KPN is composed of independent computing units communicating via timing-insensitive mechanisms. To adhere to the KPN model, procs communicate via channels that support time-insensitive operations[^2]. An example of such an operation is read, which consumes the oldest value stored in a channel. Because procs are KPNs, XLS can lower each proc independently of the others[^3], allowing tailoring the micro-architecture to the specific requirements of a given proc.

A proc is defined by three functions, a state of arbitrary type, and a set of channels known at compile time. These functions define its configuration, the computation performed during the hardware initialization phase, and the computation performed at each activation of the proc.

> **Editorial code links:** [Proc representation](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/ir/proc.h); [channel representation](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/ir/channel.h).

#### Operations

All XLS IR instructions produce a new, unique value. The IR supports operations on integers (using two’s complement encoding, `IntOp`) and bit sequences (`BitsOp`). Operands are interpreted as integers or bits based on the operation type.

The IR supports arrays. Like scalars, arrays are immutable. They are instantiated by declaring elements explicitly (array), slicing an existing array (`array_slice`), or performing a functional update on a single element (`array_update`). Similarly, tuples are immutable aggregates created via tuple and accessed via a static index (`tuple_index`).

To select values from a set, the IR provides operations such as sel (selecting the n-th value), `priority_sel` (selecting based on the lowest set bit of a selector), and `one_hot_sel` (selecting the value that has its correspondent selector bit set). Function invocation is supported through direct calls (invoke ), mapping over array elements (map), and bounded loops (for). The map operation invokes a function on all elements of an array. The for operation invokes a function a fixed number of times, managing loop-carried dependencies where arguments evolve according to a stride.

State elements are accessed via `state_read` and predicated `state_write` operations. Communication is handled via atomic and predicated send/receive operations over typed channels, and they use tokens for partial ordering; receive produces a tuple containing the data and an output token.

The IR includes non-synthesizable operations for verification: assert for simulation checks, and cover to collect execution coverage metrics. Finally, gate masks values based on conditions to minimize switching activity for power optimization.

### Approaching Manually-Written SystemVerilog PPA

Achieving PPA parity with hand-written SystemVerilog is a prerequisite for adoption within our company. To this end, we prioritize three design goals.

First, the compilation toolchain must support the advanced optimization categories shown in Table 1. While these optimizations improve code in isolation— for instance, by eliminating redundancy—their primary value lies in context-aware specialization. The toolchain must be able to specialize a generic block for its specific instantiation within a larger design. For example, an ALU can be further optimized by leveraging context-specific constraints, such as limited operand value ranges or relaxed timing on non-critical paths.

Second, the compiler must avoid generating redundant hardware. This requires a programming language that exposes zero-cost abstractions, enabling the translation of high-level concepts into the target language (e.g., SystemVerilog) without introducing overhead. Furthermore, these abstractions must not hinder the compiler’s ability to apply advanced optimizations.

Third, lowering decisions must be guided by advanced analyses to minimize sub-optimal hardware generation. The following section details how XLS realizes these three goals.

#### Optimizations

We require a wide array of scalable optimizations that effectively improve input code. Below, we describe how the XLS design addresses these goals.

#### Ensuring optimization effectiveness

To maximize optimization effectiveness, we must reduce the complexity of code analysis by reducing the code aspects they need to understand to derive properties (e.g., mutual exclusivity between code regions). To this end, XLS employs a data-flow, latency-insensitive IR. This obviates the need for complex timing analyses [9](#ref-9), which often become overly conservative and computationally prohibitive.

Optimizations that are not universally profitable are best implemented with a specific structural approach. We decompose these optimizations to match the questions they need to answer. Specifically, an optimization in this class must determine whether it is safe to apply its transformation to a code region (applicability), whether its transformation will result in a net benefit (profitability), and how to execute the transformation itself (mechanics). We structure these optimizations into three components: the applicability guard (A), the profitability guard (P), and the transformation (T). We refer to this as the APT scheme. This separation of concerns simplifies maintenance by partitioning the different aspects of the optimization: the axioms are placed in the applicability guard (where conventional logic analyses like BDD reside), the heuristics are placed in the profitability guard (where code estimators are used and tuning occurs), and the algorithm that transforms the expected input pattern is placed in the transformation.

> **Editorial code links:** [Resource sharing: mutual-exclusion analysis](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/resource_sharing_pass.cc#L240-L305); [profitability guard](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/resource_sharing_pass.cc#L669-L725); [folding transformation](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/resource_sharing_pass.cc#L2963-L3087); [BDD analysis](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/bdd_query_engine.cc).

#### Fostering the proliferation of optimizations

We require a large number of optimizations to target many different aspects of the input code, and these optimizations must scale to large code regions. To meet these goals, XLS adopts a design similar to that of compilers like LLVM; this approach reduces the cost of adding new optimizations without compromising their execution performance.

To create an environment that fosters the development of new, high-performance optimizations, XLS decouples (i) optimizations from the code analyses that generate the necessary prerequisites, and (ii) the code analyses from the underlying implementation mechanisms that enable scaling to large code regions. Specifically, XLS leverages the observation that while different optimizations target different aspects of the input code, they often require similar underlying knowledge about that code. Therefore, providing common code analyses to generate this knowledge across various optimizations accelerates the development of new passes.

Furthermore, code analysis tends to be the most time-consuming component of optimization. Consequently, it is crucial to reuse the knowledge derived from these analyses across optimizations whenever possible. To this end, XLS automatically tracks the dependencies between code, the knowledge generated by analyses, and the changes performed by optimizations. This allows XLS to re-run analyses only when the generated knowledge has been invalidated by changes to the relevant code region.

> **Editorial code links:** [QueryEngine interface](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/query_engine.h); [lazy query engine and invalidation](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/lazy_query_engine.h); [invalidating DAG cache](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/lazy_dag_cache.h).

Finally, XLS wraps the implementation of common scaling techniques (e.g., lazy code evaluation, which analyzes only the subset of code necessary to satisfy an optimization request) into reusable engines. This reduces the engineering cost of implementing new code analyses, further encouraging the creation of new optimizations.

While this design philosophy has been successfully used in LLVM for two decades, XLS is the first open-sourced compiler to adopt it for hardware generation. Although it follows the same architectural principles, XLS provides different engines and analyses than LLVM due to the differing characteristics and priorities of the optimization tasks between the two compilers. For example, LLVM provides extensive support for understanding aliasing between memory pointers because memory accesses in its input code are untyped (or weakly typed in older LLVM versions). Such analysis is unnecessary in XLS because pointers do not exist in its IR. Instead, XLS includes extensive support for determining mutual exclusivity between code regions, as this is required to optimize the area of the generated hardware—a critical goal in this domain.

#### DSLX

DSLX is a Rust-inspired, functional DSL designed for hardware description and high-performance software execution. It is an immutable, expression-based language featuring arbitrary bitwidths, fixed-size objects, robust type inference, and a fully analyzable call graph. DSLX compiles to XLS IR using zero-cost abstractions, shifting optimizations entirely to the compiler middle-end. To maximize code analysis accuracy, the language is statically and strongly typed, and avoids dynamic polymorphism [13](#ref-13). Crucially, DSLX is latency-insensitive, letting developers specify functional intent without timing details, and natively supports unit testing and verification (Figure 2).

> **Editorial code links:** [DSLX parsing and typechecking](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/dslx/parse_and_typecheck.cc); [DSLX-to-IR converter](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/dslx/ir_convert/ir_converter.cc).

![Side-by-side example of a 42-bit ALU in DSLX and the corresponding unoptimized XLS IR.](https://bradpierce.ai/xls/figures/figure-2.png)

*FIGURE 2. An example of DSLX code and its translation to the XLS IR.*

**Editorial transcription of Figure 2** (illustrative code as printed in the manuscript).

DSLX:

```text
enum Opcode: u3 {
    ADD = 0,
    SUB = 1,
    NOP = 2,
}

fn my_add(lhs: u42, rhs: u42)->u42{lhs + rhs}
fn my_sub(lhs: u42, rhs: u42)->u42{lhs - rhs}

//This function implements a simple 42-bits ALU
fn my_ALU (i0: u42, i1: u42, op: Opcode)->u42 {
    let r = match op {
        Opcode::ADD => my_add(i0, i1),
        Opcode::SUB => my_sub(i0, i1),
        _ => u42:0,
    };
    r
}
```

Unoptimized XLS IR:

```text
fn my_add(lhs:bits[42],rhs:bits[42])->bits[42]{
    v0:bits[42] = add(lhs, rhs)
    ret v0
}
fn my_sub(lhs:bits[42],rhs:bits[42])->bits[42]{
    v0:bits[42] = sub(lhs, rhs)
    ret v0 }
fn my_ALU(i0:bits[42], i1:bits[42], op:bits[3])->bits[42]{
    l0:bits[3] = literal(0)
    l1:bits[3] = literal(1)
    v0:bits[1] = eq(l1, op)
    v1:bits[1] = eq(l0, op)
    v2:bits[2] = concat(v0, v1)
    v3:bits[42] = invoke(my_add, i0, i1)
    v4:bits[42] = invoke(my_sub, i0, i1)
    r:bits[42] = priority_sel(v2,cases=[v3,v4],default=l0)
    ret r
}
```


### Adapting the Hardware to Different Targets

A given hardware block often needs to be customized for different compilation targets (e.g., different clock periods, power envelopes). This occurs when a given module is replicated multiple times on a System on Chip (SoC) in different voltage domains, clock periods, or temperature/power constraints. It also occurs when a given hardware module is instantiated on different SoCs (e.g., in a server or phone). We need a single version of the module and automatic translations to adapt the design to different constraints and optimization opportunities. This capability allows us to significantly reduce hardware implementation costs and hardware time-to-market. To this end, XLS automatically adapts optimization decisions and the resulting micro-architecture to better tailor each hardware module instance to the specifics of its compilation target.

#### Adapting optimizations

Optimizations that are not universally profitable necessitate different decisions for different compilation targets. For example, resource sharing (e.g., of an adder) may degrade critical path latency on one target while remaining benign on another. To assess profitability in a given context, XLS provides target-specific estimators. Furthermore, optimizations involving PPA tradeoffs—such as increasing area to improve timing— amplify the need for accurate metric estimation. To support the need for making target-specific decisions, XLS includes predictive models for the key dimensions of area and latency. To ensure the accuracy required for valid tradeoff decisions, these models are characterized for specific compilation targets (e.g., technology node). XLS provides the ability to define analytical relationships (e.g., logarithmic area growth relative to bitwidth) and automatically calibrate the associated coefficients.

These target-specific models are generated offline and stored in an internal database. During compilation, optimizations request a model for a specific dimension (e.g., latency), and XLS returns the most specialized model available for the active target. This architecture decouples the optimization logic from target specifics, enabling target-agnostic implementation of target-aware decisions. Finally, given that these tradeoff optimizations are rarely universally profitable, they are implemented using the APT scheme.

> **Editorial code links:** [estimator modeling and fitting](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/estimators/estimator_model.py); [delay estimator](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/estimators/delay_model/delay_estimator.cc); [area estimator](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/estimators/area_model/area_estimator.cc).

#### Adapting the micro-architecture

Varying constraints often necessitate distinct pipelining strategies and, consequently, different register allocations. We address this by automating pipeline generation within the compiler. This requirement precludes the source code from imposing a fixed pipeline structure; therefore, both DSLX and the XLS IR are pure data-flow languages.

XLS performs target-specific pipelining in its back-end by mapping IR instructions to pipeline stages. Since the XLS IR within a proc is acyclic, the objective is to synthesize an optimal feed-forward pipeline that satisfies both semantic data dependencies and the user-specified timing constraints. Pipelining utilizes the same estimation infrastructure (e.g., delay models) as the IR optimizations, ensuring the result is tailored to the selected technology node. However, because estimations cannot fully predict decisions made at lower levels of the compilation toolchain, XLS optionally employs a feedback-directed optimization (FDO) [14](#ref-14). This approach mitigates discrepancies between estimated and actual latencies, ensuring the generated pipeline stages successfully close timing with lower timing slacks.

> **Editorial code links:** [feedback-directed delay refinement](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/fdo/iterative_sdc_scheduler.cc#L175-L268); [iterative SDC scheduling](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/fdo/iterative_sdc_scheduler.cc#L382-L465).

Pipeline scheduling optimizes for multiple competing objectives: latency (number of stages), frequency (maximum stage delay), and area (register count). This is achieved by formulating the scheduling problem as a variation of SDC-based modulo scheduling [15](#ref-15). XLS defines real-valued variables representing node schedules and lifetimes, subject to linear inequality constraints. These constraints are constructed such that minimizing the linear objective guarantees integer solutions. This formulation allows the problem to be solved via Linear Programming (polynomial time) rather than Integer Linear Programming (NP-complete). The implementation included in XLS [12](#ref-12) scales cubically in our experiments, which is sufficiently fast for our compiler to target the large hardware designs our company produces.

The XLS pipeliner is configurable regarding its optimization objective. It can minimize pipeline registers for a fixed clock period and depth, minimize the clock period for a fixed depth, or minimize the pipeline depth for a fixed clock period. Additionally, design space explorations can be easily done by invoking XLS with different compiler flags; this is done by some of the tools we built on top of XLS. Ultimately, we delegate the choice of optimization goal to the user, while XLS automates the solution.

> **Editorial code links:** [SDC scheduler](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/scheduling/sdc_scheduler.cc); [scheduling options](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/scheduling/scheduling_options.h).

### Containing Verification Complexity

DV dominates the cost of large-scale hardware production. Therefore, the adoption of high-level languages must not exacerbate verification costs to achieve design productivity. XLS mitigates this risk by coupling established verification techniques with novel methodologies (Figure 3).

![Diagram of XLS verification support connecting DSLX, unoptimized and optimized IR, Verilog, and netlist, with unit testing, property testing, IR-to-IR and IR-to-netlist equivalence checkers.](https://bradpierce.ai/xls/figures/figure-3.png)

*FIGURE 3. DV support in XLS.*

#### Verifying Optimized Hardware

Highly optimized hardware often necessitates complex data flow patterns, rendering direct verification difficult. To address this in industrial-scale designs, XLS employs a two-step methodology. First, the system verifies a simpler reference implementation of the hardware. Second, it proves the equivalence between the reference implementation and the optimized hardware.

This equivalence check follows a hybrid approach. Initially, static techniques such as SMT solvers are applied. If these fail to converge within a reasonable timeframe (as is common with large blocks), the system falls back to empirical testing. For this, XLS adapts the QuickCheck strategy from the Haskell ecosystem [4](#ref-4). However, due to the critical nature of hardware correctness, XLS extends QuickCheck for exhaustive testing of the input space for a single function. Static analyses (e.g., interval value analysis) are leveraged to prune the input set.

> **Editorial code links:** [IR equivalence prover](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/solvers/ir_equivalence.cc#L256-L417); [QuickCheck execution, including exhaustive mode](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/dslx/run_routines/run_routines.cc#L443-L513); [SMT property-proving entry point](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/dslx/prove_quickcheck_main.cc#L103-L111).

#### Testing Support with Coverage

Effective testing is paramount for mitigating design verification costs. Consistent with prior work [1](#ref-1), DSLX supports test specification. Distinctively to prior hardware construction languages and their tool-chains, XLS enables the generation of coverage analytics—encompassing both logic and value ranges—across varying levels of abstraction, spanning from the DSLX source to the generated SystemVerilog.

> **Editorial code links:** [IR node coverage collection](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/tools/node_coverage_utils.cc#L83-L163).

#### Reducing Verification Costs

The ability of XLS to specialize hardware for varying goals and targets offers a unique opportunity to reduce verification overhead. Specifically, it obviates the need to verify data flows for every instance independently. To this end, we first verify the generic design; subsequently, XLS guarantees semantic equivalence (i.e., preserving the input-output map) between the generic design and its specialized instances. To achieve this, XLS employs the hybrid verification approach described previously.

#### Verifying the Compilation Toolchain

Verifying the hardware design at a representation (e.g., XLS IR) is critical but insufficient; the compilation flow targeting the netlist must also be verified. Formally verifying a compiler as complex as XLS is currently intractable. Consequently, XLS relies on correctness by design, augmented by translation verification, continuous fuzzing and checking with SMT solvers [6](#ref-6).

To ensure the generated netlist preserves the semantics of the hardware specification, XLS verifies it against a “golden” reference model (a simpler, and therefore with worse PPA, implementation of the hardware often available as a netlist). Specifically, XLS utilizes SMT solvers [6](#ref-6) to prove semantic equivalence between the optimized netlist and this golden standard. This verification step, combined with the methods described previously, covers the toolchain from the unoptimized IR to the netlist. Due to their close semantic proximity, we did not prioritize (and we currently do not support) a formal verification of the translation from DSLX to unoptimized IR.

> **Editorial code links:** [Z3 IR-to-netlist LEC](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/solvers/z3_lec.cc); [IR fuzzing test library](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/fuzzer/ir_fuzzer/ir_fuzz_test_library.cc).

#### Support for Engineering Change Orders (ECO)

While mitigating hardware errata via RTL ECOs is costly, general-purpose ECO automation remains an open problem. XLS addresses this by exposing robust APIs for rapid development of bespoke, IR-level ECO tools. These APIs streamline programmatic IR modification, enabling engineers to surgically resolve logic errors while maximizing verification artifact reuse.

### A C++ Front-End to Support Legacy Code

For legacy C++ migration, the xlscc front-end translates a C/C++ subset—similar to Catapult [2](#ref-2)—into XLS IR. However, because DSLX empirically yields superior SystemVerilog quality, it remains the preferred choice when performance, area, and power (PPA) are critical.

> **Editorial code links:** [xlscc C/C++ translator](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/contrib/xlscc/translator.cc).

## Evaluation

To provide a high-performance infrastructure, XLS is implemented primarily in C++ as a standalone language and framework rather than an embedded DSL. This design choice avoids requiring multi-layer tooling expertise, significantly lowering long-term adoption and maintenance overhead.

Our evaluation details the methodology and addresses three key research questions:

RQ0 Can a time-insensitive, data-flow, and micro-architecture-agnostic programming language generate SystemVerilog that achieves performance comparable to hand-coded SystemVerilog?

RQ1 Is it feasible to automatically synthesize hardware with target-specific pipeline configurations that improve the current industry-standard approach to generate the performance-area pareto frontier?

RQ2 Can highly optimized SystemVerilog be generated from a time-insensitive programming language at speeds comparable to, or exceeding, those of SystemVerilog compilers?

### Experimental Settings

The XLS C++ codebase was compiled with LLVM 21.1.7. Synthesis estimates (area and critical path latency) were generated targeting TSMC N3 technology using Synopsys Design Compiler (DC) [5](#ref-5). Experiments ran on an AMD EPYC 7B13 CPU (256 GB DRAM) running customized Linux kernel 6.16.12 with TurboBoost and frequency scaling disabled. Reported results represent the median of samples within a 95% confidence interval.

### RQ0: Quality of Generated SystemVerilog

To assess XLS quality, we compare it against a production-grade manual baseline: the complete vectorized TPU ALU [8](#ref-8). Currently deployed in our liquid-cooled supercomputing infrastructure, this design features the highest combinatorial logic complexity on the chip.

First, we evaluate the minimum clock period at which XLS achieves timing closure. XLS achieves timing closure at the exact same frequency as the manual baseline—marking a key milestone unmatched by our prior high-level abstraction efforts. This performance parity stems directly from XLS’s advanced optimization suite. When semantic and trade-off optimizations are disabled—leaving only structural passes (Table 1) matching Chisel and Bluespec capabilities—parity is lost, resulting in a clock period 32% higher than target.

Finally, XLS-generated RTL consumes 19% more area than the manual baseline (Figure 4) because expert human designers employ more aggressive resource sharing. While our current resource-sharing heuristic is conservative, this pass is highly critical: disabling it (matching Chisel and Bluespec capabilities) causes the XLS area overhead to balloon to 40.5% above baseline.

*Answer: XLS achieves performance parity with manual SystemVerilog while substantially reducing the area gap.*

![Horizontal bar chart of synthesized area relative to manually written RTL for XLS, XLS without resource sharing, and XLS with only structural optimizations. The manuscript reports 119% and 140.5% for the first two configurations.](https://bradpierce.ai/xls/figures/figure-4.png)

*FIGURE 4. We reduced most of the area gap to handwritten SystemVerilog.*

### RQ1: Adaptable Hardware Synthesis

We evaluated XLS’s ability to generate diverse performance-area profiles from a single DSLX description-a crucial capability for adapting to varying clock periods and technology nodes. Figure 5 compares these results against the manual SystemVerilog baseline. While the synthesized designs span the target performance spectrum, they do not yet achieve optimal area scaling. This is not a pipelining failure, but rather a failure to match the area of the high-performance manual variant; resolving this requires improving the profitability guard of XLS’s resource sharing pass.

> **Editorial code links:** [area savings and overhead estimation](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/resource_sharing_pass.cc#L750-L910); [profitability selection and delay budgeting](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/resource_sharing_pass.cc#L2399-L2495); [resource sharing pass entry point](https://github.com/google/xls/blob/f679a9867fb68c692555b70864d3a6cf9a3c789b/xls/passes/resource_sharing_pass.cc#L3197-L3236).

To quantify this flexibility, we compared XLS’s performance-area coverage against standard SystemVerilog retiming applied to the frequency-parity XLS ALU design. Figure 5 demonstrates that retiming cannot match the XLS Pareto frontier. Retiming is fundamentally limited because it must conservatively reconstruct high-level dataflow from low-level RTL. This highlights the value of using a high-level language that avoids premature, hardcoded pipeline commitments.

*Answer: XLS yields a performance-area pareto frontier that is superior to retiming, the current industry standard.*

![Area versus clock period plot comparing XLS with retiming, both normalized to manual RTL. XLS shows lower area than retiming as the clock period is relaxed.](https://bradpierce.ai/xls/figures/figure-5.png)

*FIGURE 5. XLS generates meaningfully different pipelines compared to retiming, leading to a more meaningful performance-area tradeoff.*

### RQ2: Compilation time

While high-level abstraction increases compiler complexity, it must not introduce significant compilation overhead. We compared XLS compilation time against standard SystemVerilog synthesis (excluding the later-stage, expensive place-and-route phase).

The total XLS pipeline—translating DSLX, optimizing, pipelining, and generating SystemVerilog—is an order of magnitude (16×) faster than standard RTL synthesis. XLS spends 62% of its execution time on IR optimizations.

*Answer: XLS introduces marginal compilation overhead compared to standard hardware workflows.*

## Conclusion

Manual SystemVerilog RTL has long bottlenecked hardware accelerator development, preventing it from keeping pace with evolving ML workloads. This paper introduced XLS, a production-proven, IR-centric compilation framework that resolves the tension between performance and design agility, establishing a new paradigm for scalable, high-performance hardware design.

## Acknowledgments

We thank former Googlers Chris Leary and Mark Heffernan for their important direction-setting contributions from the very beginning of this project. We also thank Henner Zeller, Rob Springer, Vincent Mirian, Remy Goldsmith, Jacques Pienaar, and Derek Lockhart, as well as the many open-source contributors.

## References

<a id="ref-1"></a>

1\. J. Bachrach, H. Vo, B. Richards, Y. Lee, A. Waterman, R. Avižienis, J. Wawrzynek, and K. Asanović, “Chisel: constructing hardware in a scala embedded language,” in Proceedings of the 49th annual design automation conference, 2012, pp. 1216–1225.

<a id="ref-2"></a>

2\. T. Bollaert, “Catapult synthesis: a practical introduction to interactive c synthesis,” in High-Level Synthesis: From Algorithm to Digital Circuit. Springer, 2008, pp. 29–52.

<a id="ref-3"></a>

3\. T. Bourgeat, C. Pit-Claudel, A. Chlipala, and Arvind, “The essence of bluespec: a core language for rule-based hardware design,” in Proceedings of the 41st ACM SIGPLAN Conference on Programming Language Design and Implementation, ser. PLDI 2020. New York, NY, USA: Association for Computing Machinery, 2020, p. 243–257. [Online]. Available: <https://doi.org/10.1145/3385412.3385965>

<a id="ref-4"></a>

4\. K. Claessen and J. Hughes, “Quickcheck: a lightweight tool for random testing of haskell programs,” in Proceedings of the Fifth ACM SIGPLAN International Conference on Functional Programming, ser. ICFP ’00. New York, NY, USA: Association for Computing Machinery, 2000, p. 268–279. [Online]. Available: <https://doi.org/10.1145/351240.351266>

<a id="ref-5"></a>

5\. S. D. Compiler, “Synopsys design compiler,” Pages/default. aspx, 2016.

<a id="ref-6"></a>

6\. L. De Moura and N. Bjørner, “Z3: An efficient smt solver,” in International conference on Tools and Algorithms for the Construction and Analysis of Systems. Springer, 2008, pp. 337–340.

<a id="ref-7"></a>

7\. K. Gilles, “The semantics of a simple language for parallel programming,” Information processing, vol. 74, no. 471-475, pp. 15–28, 1974.

<a id="ref-8"></a>

8\. N. P. Jouppi, C. Young, N. Patil, D. Patterson, G. Agrawal, R. Bajwa, S. Bates, S. Bhatia, N. Boden, A. Borchers, R. Boyle, P.-l. Cantin, C. Chao, C. Clark, J. Coriell, M. Daley, M. Dau, J. Dean, B. Gelb, T. V. Ghaemmaghami, R. Gottipati, W. Gulland, R. Hagmann, C. R. Ho, D. Hogberg, J. Hu, R. Hundt, D. Hurt, J. Ibarz, A. Jaffey, A. Jaworski, A. Kaplan, H. Khaitan, D. Killebrew, A. Koch, N. Kumar, S. Lacy, J. Laudon, J. Law, D. Le, C. Leary, Z. Liu, K. Lucke, A. Lundin, G. MacKean, A. Maggiore, M. Mahony, K. Miller, R. Nagarajan, R. Narayanaswami, R. Ni, K. Nix, T. Norrie, M. Omernick, N. Penukonda, A. Phelps, J. Ross, M. Ross, A. Salek, E. Samadiani, C. Severn, G. Sizikov, M. Snelham, J. Souter, D. Steinberg, A. Swing, M. Tan, G. Thorson, B. Tian, H. Toma, E. Tuttle, V. Vasudevan, R. Walter, W. Wang, E. Wilcox, and D. H. Yoon, “In-datacenter performance analysis of a tensor processing unit,” SIGARCH Comput. Archit. News, vol. 45, no. 2, p. 1–12, Jun. 2017. [Online]. Available: <https://doi.org/10.1145/3140659.3080246>

<a id="ref-9"></a>

9\. V. Kahlon, S. Sankaranarayanan, and A. Gupta, “Semantic reduction of thread interleavings in concurrent programs,” in International Conference on Tools and Algorithms for the Construction and Analysis of Systems. Springer, 2009, pp. 124–138.

<a id="ref-10"></a>

10\. D. Lockhart. (2018) Experiences building edge tpu with chisel. [Online]. Available: <https://youtu.be/x85342Cny8c?si=ZY57PFa-CYQxcBju>

<a id="ref-11"></a>

11\. A. B. Mehta, “Asic/soc functional design verification,” A Comprehensive Guide To Technologies and Methodologies, 2018.

<a id="ref-12"></a>

12\. L. Perron and V. Furnon, “Or-tools,” Google. [Online]. Available: <https://developers.google.com/optimization/>

<a id="ref-13"></a>

13\. C. Ponder and B. Bush, “Polymorphism considered harmful,” SIGSOFT Softw. Eng. Notes, vol. 19, no. 2, p. 35–37, Apr. 1994. [Online]. Available: <https://doi.org/10.1145/181628.181635>

<a id="ref-14"></a>

14\. H. Ye, D. Z. Pan, C. Leary, D. Chen, and X. Xu, “Subgraph extraction-based feedback-guided iterative scheduling for hls,” in 2024 Design, Automation and Test in Europe Conference and Exhibition (DATE), 2024, pp. 1–6.

<a id="ref-15"></a>

15\. Z. Zhang and B. Liu, “Sdc-based modulo scheduling for pipeline synthesis,” in Proceedings of the International Conference on Computer-Aided Design, ser. ICCAD ’13. IEEE Press, 2013, p. 211–218.

[^1]: Latency-sensitive channel operations can be used in cases where KPN is too restrictive at the cost of more DV on lower-level representations

[^2]: Time-sensitive operations are optional and used only for PPA results.

[^3]: With the exception of lowering channels that requires the connected procs.

