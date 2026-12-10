---
title: 'Speculative Self-Distillation enables Efficient Knowledge Internalization'
authors:
  - key: shayantalaei
    equal: true
    affiliation: Stanford University
  - name: Agam Bhatia
    url: https://agammsbhatia.com/
    equal: true
    affiliation: Stanford University
  - name: Arshia Soltani Moakhar
    equal: true
    affiliation: Stanford University
  - name: Jonas Hübotter
    url: https://jonhue.github.io/
    affiliation: ETH Zürich
  - name: Amin Saberi
    url: https://web.stanford.edu/~saberi/
    advisor: true
    affiliation: Stanford University
  - key: azaliamirhoseini
    advisor: true
    affiliation: Stanford University
venue: neurips
year: 2026
date: 2026-11-09
has_pdf: false
doi: 10.48550/arXiv.2611.12016
bibtex_raw: |
  @misc{talaei2026speculativeselfdistillationenablesefficient,
        title={Speculative Self-Distillation enables Efficient Knowledge Internalization},
        author={Shayan Talaei and Agam Bhatia and Arshia Soltani Moakhar and Jonas Hübotter and Amin Saberi and Azalia Mirhoseini},
        year={2026},
        eprint={2611.12016},
        archivePrefix={arXiv},
        primaryClass={cs.LG},
        url={https://arxiv.org/abs/2611.12016},
  }
tags:
  - machine learning
  - natural language processing
  - generative ai
teaser: SSD lets the student write its own training rollouts and lets the teacher take over only at tokens where the document changes the prediction, nearly matching on-policy self-distillation with 38–69% fewer supervised tokens.
materials:
  - name: Paper
    url: https://arxiv.org/abs/2611.12016
    type: file-pdf
  - name: Website
    url: https://ssd-distill.github.io/
    type: link
  - name: Codebase
    url: https://github.com/ShayanTalaei/SpeculativeSelfDistillation
    type: code
---
Many real-world applications require language models to internalize knowledge that was absent from pretraining, to incorporate continually updated facts, or to learn new domain skills. Self-distillation has emerged as a natural approach for this task. A model conditioned on the source material acts as the teacher, and an unconditioned student is trained to reproduce the teacher's behavior closed-book. We propose Speculative Self-Distillation (SSD), an efficient per-token mixed-policy method for self-distillation. The student generates each rollout by default, while the teacher intervenes only at positions where its next-token distribution substantially diverges from the student's. Unlike off-policy distillation with teacher-generated prefixes, this design keeps training rollouts close to the student's test-time behavior, while avoiding the low-signal states that fully on-policy rollouts drift into. In effect, SSD lets the teacher steer the rollout exactly where the privileged context changes the prediction. On three closed-book QA benchmarks measuring fact recall, knowledge updates, and skill acquisition, SSD nearly matches on-policy distillation while using 38-69% fewer supervised tokens and consistently outperforms off-policy distillation on the held-out test set. On a forgetting stress test, SSD retains the most general capability while also achieving the best in-domain accuracy and using less supervision than the on-policy baseline. Overall, SSD establishes a new accuracy-efficiency-forgetting Pareto frontier for self-distillation.
