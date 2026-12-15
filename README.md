<div align="center">
  <a href="https://github.com/Arkhiva-Labs"><img src="assets/arkhiva-labs.png" alt="Arkhiva Labs" width="68"></a>
  <h1>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo/architectonic-horizontal-on-dark.svg">
      <img src="assets/logo/architectonic-horizontal.svg" alt="Pratirupa" width="440">
    </picture>
  </h1>
  <p><strong>Exact Computational Representation of Information</strong></p>
  <p><em>Another form, the same information.</em></p>
  <p>A research project by <a href="https://github.com/Arkhiva-Labs">Arkhiva Labs</a></p>
  <p><a href="Paper/PRT-CN-001.pdf">Research Concept Note</a> · <a href="Paper/Pratirupa_PRT-BL-001.pdf">Experimental Baseline</a> · <a href="Paper/PRT-TR-001.pdf">Execution by Demand</a></p>
  <p><a href="Paper/PRT-PRG-001.pdf">Reconstruction Graph</a> · <a href="Paper/PRT-JARE-001.pdf">Adaptive Execution</a></p>
</div>

## Overview

Pratirupa investigates how information can be represented through mathematical, structural, and procedural descriptions from which the original data can be reconstructed exactly. Its initial research direction, **Storage by Reconstruction (SBR)**, studies whether exposing structure before encoding and selecting compact reconstruction procedures can improve the storage–computation trade-off of lossless archives.

The project is not a new general-purpose compressor, a claim that computation can replace arbitrary information, or a production-ready archival system. Compression is an experimentally measurable application of the broader question: **when is an alternative exact representation more useful than an explicit representation?**

## Fundamental idea

For a finite byte sequence `X` and a fixed decoder context `K`, the encoder $E_K$ produces a serialized archive `A`. The deterministic decoder $D_K$ must reconstruct the original bytes exactly.

$$D_K(A) = X, \qquad A = E_K(X).$$

The concept note denotes the logical representation by `R` and its serialized archive by $A = \mathrm{ser}_K(R)$. The logical representation may include reconstruction procedures, parameters, composition and positional information, and literal or residual data. Evaluation counts all serialized fields and tracks encoding time, retrieval time, peak memory, and the cost of preserving decoder dependencies.

For example, sixteen little-endian unsigned 32-bit integers in an affine sequence occupy 64 bytes as explicit data. The W16A pilot reconstructs an admissible sequence from a 16-bit parameter word and a one-byte mode tag. This works only for its restricted family; framing, decoder dependencies and fallback records still matter. Arbitrary inputs need not be compressible.

## Research problems

| ID | Problem | Research question |
| :-- | :-- | :-- |
| P1 | Representation discovery | How can a bounded search discover useful exact reconstruction procedures and their parameters? |
| P2 | Compositional and positional representation | How can local representations be combined, ordered and reused without ambiguous placement or excessive metadata? |
| P3 | Representational stability | How can exactness and deterministic reconstruction be preserved across dependencies, implementations and storage failures? |
| P4 | Computational retrieval | How can complete and selective retrieval be performed with predictable time, memory and dependency costs? |
| P5 | Representation limits | Under which workload, information-theoretic and economic conditions does an alternative representation actually help? |

## Experimental foundation

The initial baseline, [PRT-BL-001](Paper/Pratirupa_PRT-BL-001.pdf), records three restricted implementations. The values below are reported measurements, not predictions or claims about an entire corpus.

| Experiment | Input | Result | Interpretation |
| :-- | :-- | :-- | :-- |
| RRM1 (L3 + XZ) | One 421,751-byte pdfTeX PDF | 133,748 bytes. This is 68.29% smaller than the original, 62.97% smaller than XZ-9, and 62.87% smaller than Zstd-19, the smallest conventional archive tested | Median decode time was 55.74 ms for RRM1 and 6.85 ms for XZ-9 |
| W16A | 262,144-byte synthetic affine input | 12,332 bytes including framing before XZ, a 95.30% reduction | Zero matching blocks on the pseudorandom control and raw PDF. W16A expanded both inputs |
| BD16 | Same raw PDF | Best direct result was 417,639 bytes, a 0.975% reduction | The smallest BD16 + XZ archive was 361,420 bytes, 200 bytes larger than XZ-9 alone |

The metrics use input length $N$, archive size $S$, and decode time $T_d$.

- Size reduction is $100(1 - S/N)\%$ for $N > 0$.
- The compression ratio is $N/S$ for $S > 0$.
- Decode throughput is $N/T_d$ in bytes per unit time for $T_d > 0$.
- Size reduction relative to a comparison archive of size $S_0$ is $100(1 - S/S_0)\%$ for $S_0 > 0$.

The baseline verifies byte-for-byte reconstruction and exhaustively checks all 4,096 admissible fixed-length W16A tokens. The PDF result is limited to one document rich in Type 1 font data. The original PDF is private; the reported timings are from an in-memory single-machine experiment, not an end-to-end archive service. These limitations remain part of the evidence.

## Selective reconstruction and reuse

[PRT-TR-001](Paper/PRT-TR-001.pdf) studies how much work a reader can skip when a request needs only part of an object. Trials 01–09 covered geometric layouts, 130 asset payloads across eleven boards, and a separate collection of 2,848 texture entries. For textures, exact recovery covers RGBA samples, dimensions, paths and metadata. It does not imply byte-for-byte recovery of the original PNGs or mod archives.

For an upper-left 8 × 8 crop, 2,732 distinct bitmaps produced 2,425 distinct answers. An index of 1,308 bytes recorded the 307 redundant evaluations for that request. Moving the crop can invalidate a match.

With the same verified mapping and a 2% storage allowance, selecting records for decoding speed yielded a median of **82.35 ms** per corner pass. Selecting records to expose the most equalities took **130.42 ms**. These medians cover eleven rounds on the same collection. A simpler conversion had the lowest median for mixed regions. The value of recognizing a match depends on the work it saves.

## Research direction

0. Preserve the baseline, reproduce the available tests, and establish a public held-out corpus.
1. Specify a minimal typed representation format with literal fallback and verify byte-exact round trips and full cost accounting.
2. Compare bounded pattern discovery and selection against conventional codecs and domain-aware preprocessors. Report coverage and search cost.
3. Compare flat and hierarchical descriptions. Verify output positions, dependencies, and serialized overhead.
4. Measure exact range retrieval, dependency closure, peak memory, parallelism, and behavior under corruption.
5. Characterize failure cases, deployment costs, and reproducibility across environments.

A proposed method should be evaluated against the smallest relevant conventional baseline under comparable conditions. Decoder availability, shared state, metadata, residuals and reconstruction costs must be accounted for. The baseline and technical report document the experiments completed to date.

## Research records

| Identifier | Document | Purpose |
| :-- | :-- | :-- |
| PRT-CN-001 | [Pratirupa: Toward a Framework for Exact Computational Representation of Information](Paper/PRT-CN-001.pdf) | Research scope, proposed formalism, hypotheses, evaluation protocol and roadmap |
| PRT-BL-001 | [Storage by Reconstruction: An Experimental Baseline for Lossless Computational Archiving](Paper/Pratirupa_PRT-BL-001.pdf) | Implemented methods, measurements, controls and reproducibility record |
| PRT-TR-001 | [Storage by Reconstruction, Execution by Demand](Paper/PRT-TR-001.pdf) | Trials 01–09 on adaptive representation, query equivalence, and selective execution |

**Frozen research baseline.** On 15 December 2026, Arkhiva Labs marked the [published PRT-TR-001](https://github.com/Arkhiva-Labs/Pratirupa/blob/9bf041a3a9c254945caedb25e42b8944b9411e7e/Paper/PRT-TR-001.pdf) at commit [`9bf041a`](https://github.com/Arkhiva-Labs/Pratirupa/commit/9bf041a3a9c254945caedb25e42b8944b9411e7e) with the annotated tag `freeze/PRT-TR-001`. The freeze covers the report through Trial 09. The two specifications below can evolve independently.

## Technical specifications

Both documents are **Proposed Revision 1** (15 December 2026). Read PRG first for the data model and JARE next for the decisions a reader makes at runtime.

| Identifier | Specification | Scope |
| :-- | :-- | :-- |
| PRT-PRG-001 | [Pratirupa Reconstruction Graph](Paper/PRT-PRG-001.pdf) | Immutable versions, PRG1 snapshots, reconstruction recipes, optional PRX1 equivalence evidence, and validation |
| PRT-JARE-001 | [Joint Adaptive Representation and Execution](Paper/PRT-JARE-001.pdf) | Request contracts, plan selection, bounded equivalence checks, shared work, memory limits, cancellation, and recovery |

The two specifications use the same example. Two images agree across the top row but differ in a hidden color channel on the bottom row. PRG records exactly which row can be shared. JARE decides whether to reuse that answer or compute it directly.

The trials predate these formats. The 1,308-byte index measured in Trial 09 used an experimental encoding. JARE's deterministic examples use simulated costs. Production performance remains to be measured.

## Status

Pratirupa is at the experimental research stage. General representation synthesis, graph optimization, selective retrieval and long-term archival stability remain open problems. The PDF pilot offers limited evidence for structural exposure (H1). For parametric discovery (H2), W16A shows size savings on designed affine inputs using a fixed detector. Candidate search time and net benefit on held-out data remain unmeasured. PRT-TR-001 provides initial evidence for selective reconstruction (H3) on specific byte ranges and texture regions. General dependency bounds remain open. Stronger generalization claims require evaluation on a representative public held-out corpus. This repository publishes the research records and technical specifications. Companion packages, prototype code, private boards and original inputs remain outside this publication.

## Citation

Cite the research report for experimental results and the relevant specification revision for interface requirements.

```bibtex
@techreport{arkhiva2026pratirupa,
  author      = {{Arkhiva Labs}},
  title       = {Pratirupa: Toward a Framework for Exact Computational Representation of Information},
  institution = {Arkhiva Labs},
  number      = {PRT-CN-001},
  year        = {2026},
  month       = dec
}

@techreport{arkhiva2026storage,
  author      = {{Arkhiva Labs}},
  title       = {Storage by Reconstruction: An Experimental Baseline for Lossless Computational Archiving},
  institution = {Arkhiva Labs},
  number      = {PRT-BL-001},
  year        = {2026},
  month       = dec
}

@techreport{arkhiva2026demand,
  author      = {{Arkhiva Labs}},
  title       = {Storage by Reconstruction, Execution by Demand: An Empirical Investigation of Adaptive Information Representation, Computational Equivalence, and Demand-Driven Execution},
  institution = {Arkhiva Labs},
  number      = {PRT-TR-001},
  year        = {2026},
  month       = dec
}

@techreport{arkhiva2026prg,
  author      = {{Arkhiva Labs}},
  title       = {Pratirupa Reconstruction Graph: Versioned Content, Reconstruction Recipes, and Evidence for Exact Reuse},
  institution = {Arkhiva Labs},
  type        = {Technical specification, proposed revision 1},
  number      = {PRT-PRG-001},
  year        = {2026},
  month       = dec
}

@techreport{arkhiva2026jare,
  author      = {{Arkhiva Labs}},
  title       = {Joint Adaptive Representation and Execution: Demand Planning, Exact Reuse, and Resource-Bounded Execution},
  institution = {Arkhiva Labs},
  type        = {Technical specification, proposed revision 1},
  number      = {PRT-JARE-001},
  year        = {2026},
  month       = dec
}
```

Licensing and contribution terms are to be established by Arkhiva Labs before distribution of implementations; this README does not assign a license.

---

**[Arkhiva Labs](https://github.com/Arkhiva-Labs)** · Independent fundamental research
