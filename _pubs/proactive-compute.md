---
title: 'Scaling Proactive Compute: When Agents Anticipate the Task'
authors:
  - key: shayantalaei
    equal: true
    affiliation: Stanford University
  - name: Gino Chiaranaipanich
    url: https://www.ginojc.com/
    equal: true
    affiliation: Stanford University
  - name: Amirreza Zeinali
    url: https://amirzeinali.com/
    affiliation: Stanford University
  - name: Amir Youssefi
    url: https://www.linkedin.com/in/youssefi/
    affiliation: Meta
  - key: azaliamirhoseini
    advisor: true
    affiliation: Stanford University
  - name: Amin Saberi
    url: https://web.stanford.edu/~saberi/
    advisor: true
    affiliation: Stanford University
venue: preprint
year: 2026
date: 2026-11-30
has_pdf: false
doi: 10.48550/arXiv.2612.00191
bibtex_raw: |
  @misc{talaei2026scalingproactivecomputeagents,
        title={Scaling Proactive Compute: When Agents Anticipate the Task},
        author={Shayan Talaei and Gino Chiaranaipanich and Amirreza Zeinali and Amir Youssefi and Azalia Mirhoseini and Amin Saberi},
        year={2026},
        eprint={2612.00191},
        archivePrefix={arXiv},
        primaryClass={cs.AI},
        url={https://arxiv.org/abs/2612.00191},
  }
tags:
  - machine learning
  - natural language processing
  - generative ai
teaser: Agents can study their environment before a task arrives and keep thinking while tools run. We measure how this proactive compute scales across nine benchmarks.
materials:
  - name: Paper
    url: https://arxiv.org/abs/2612.00191
    type: file-pdf
  - name: Website
    url: https://proactive-compute.stanford.edu/
    type: link
  - name: Codebase
    url: https://github.com/ScalingIntelligence/proactive-compute
    type: code
---
Agents often have access to the context of their environment, like a code repository or a company's filesystem, even before the task arrives. Yet they spend much of their time waiting for the task to arrive and for each tool call to return. Agents can use this time to anticipate the task and prepare for it, spending what we call proactive compute. We scale proactive compute at the token level using budget forcing and measure how performance, computational cost, and test-time efficiency change with it, evaluating four model families over nine benchmarks spanning software engineering, legal work, algorithmic reasoning, and mathematics. Before the task arrives (offline case), a 128k-token study lets a solver at T=64 reach accuracy that otherwise takes a 15x larger test budget on SWE-QA-Pro and 7x on StudyBench. Proactive studying reduces the test-time work the solver needs: on SWE-QA-Pro, a 16k-token study more than halves test-time reasoning and cuts tool calls tenfold at matched performance. When the context outgrows one context window, as in Harvey LAB's 112M-token legal filesystem, we design structured and multi-agent studying methods whose test-time efficiency keeps improving as proactive compute grows. After the task arrives (online case), agents that keep working while their commands run reach the median human score 1.6-2.0x sooner on eight MLE-Bench tasks. Overall, these results establish proactive compute as another axis of scaling large language model performance, complementary to test-time compute.
