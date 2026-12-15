---
title: 'Revolta: A Multi-ISA Framework for Verifying Machine Learning Kernels'
authors:
  - key: francoiscosta
    equal: true
    affiliation: Stanford University
  - key: markchen
    equal: true
    affiliation: Stanford University
  - name: Merritt Vassallo
    url: https://www.linkedin.com/in/merrittvassallo/
    affiliation: Stanford University
  - name: Christos Kozyrakis
    url: http://csl.stanford.edu/~christos/
    affiliation: Stanford University
  - name: Thomas Bourgeat
    url: https://people.epfl.ch/thomas.bourgeat
    affiliation: EPFL
  - name: Alex Aiken
    url: http://theory.stanford.edu/~aiken/
    affiliation: Stanford University
  - name: Charly Castes
    url: https://charlycst.github.io/
    affiliation: EPFL
  - key: azaliamirhoseini
    affiliation: Stanford University
venue: preprint
year: 2026
date: 2026-12-09
has_pdf: false
doi: 10.48550/arXiv.2612.14258
bibtex_raw: |
  @misc{costa2026revoltamultiisaframeworkverifying,
        title={Revolta: A Multi-ISA Framework for Verifying Machine Learning Kernels},
        author={Francois Costa and Mark Chen and Merritt Vassallo and Christos Kozyrakis and Thomas Bourgeat and Alex Aiken and Charly Castes and Azalia Mirhoseini},
        year={2026},
        eprint={2612.14258},
        archivePrefix={arXiv},
        primaryClass={cs.PL},
        url={https://arxiv.org/abs/2612.14258},
  }
tags:
  - system
  - ml systems
  - machine learning
teaser: Revolta is an accelerator-agnostic kernel verification framework supporting NVIDIA PTX, AMD assembly, and AWS Trainium's NKI.ISA via a shared analysis representation with fast canonicalization and Lean backends.
materials:
  - name: Paper
    url: https://arxiv.org/abs/2612.14258
    type: file-pdf
---
AI agents have become very effective at generating and optimizing machine learning kernels, enabling the development of highly-specialized kernels at scale across a wide variety of accelerators. Automated kernel verification is the bottleneck of that process, both for quick validation within the agent loop and to enable the safe deployment of optimized kernels. Yet, existing verification tools provide limited support for asynchronous execution, target a single accelerator, and do not support common optimization patterns such as direct bit manipulations and mathematical approximations.

We present Revolta, an accelerator-agnostic kernel verification framework with support for features and optimizations found in production-grade kernels. With Revolta, accelerator-specific frontends emit a shared representation consisting of an event graph and typed expressions. We show how the event graph enables synchronization and race detection checks across accelerator families. For well-synchronized kernels, we recover high-level mathematical intent despite approximations and bit-level manipulation. A fast canonicalization backend checks exact equivalence, while Lean handles harder proofs and error bounds.

We implement support for NVIDIA PTX, AMD assembly, and AWS Trainium's NKI.ISA, and evaluate Revolta across 841 kernels. Revolta successfully verifies all 72 tested matrix multiplications with fused activations, as well as kernels with bit-level manipulations. We uncover bugs in 111 kernels, with 28 fixes accepted by maintainers so far, including in vLLM, CUTLASS, TensorRT-LLM, HipKittens, FlyDSL, AITER, and the NKI Library, spanning all three ISAs.
