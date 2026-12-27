<p align="center"><img src="logo.svg" alt="PIcsC — Bukhari Lab" width="640"></p>
<h2 align="center">Partitioning-Induced Covariate Shift Correction</h2>
<p align="center"><strong>Behraj Khan · Behroz Mirza · Syed Ahmad Chan Bukhari · Tahir Qasim Syed</strong></p>
<p align="center"><a href="https://arxiv.org/abs/2607.25441"><img src="https://img.shields.io/badge/arXiv-2607.25441-B31B1B?style=for-the-badge" alt="Paper"></a> <a href="https://arxiv.org/pdf/2607.25441"><img src="https://img.shields.io/badge/Read-PDF-6D67BE?style=for-the-badge" alt="PDF"></a> <a href="https://bukharilab.org/"><img src="https://img.shields.io/badge/Bukhari_Lab-Website-C79A36?style=for-the-badge" alt="Lab"></a></p>

[![Hugging Face interactive project](https://img.shields.io/badge/Hugging_Face-Interactive_Project-FFCC4D?style=for-the-badge)](https://huggingface.co/spaces/BukhariLab/PIcsC)

## Why partitioning matters

Even when the underlying data population is stationary, splitting it into small training batches, cross-validation folds or decentralized clients can change effective input distributions. PIcsC uses Fisher-information-based regularization to detect and mitigate this mismatch during training, reducing partition-induced degradation without sharing raw data between clients.

### One principle, two settings

~~~mermaid
flowchart LR
 P[Data partitions] --> F[Partition-local Fisher information]
 R[Reference distribution] --> F
 F --> A{Setting}
 A --> B[Batch / fold: all-pairs penalty]
 A --> C[Client / node: conditional Fisher–KL trigger]
 B --> D[Regularized optimization]
 C --> D
 D --> E[Evaluate across partitions]
~~~

- **Centralized batches and cross-validation folds:** a Fisher-based all-pairs regularization penalty (Algorithm 1).
- **Distributed or federated learning:** a composite Fisher–KL detection signal activates adaptation when a calibrated threshold is exceeded (Algorithm 2).

The method uses partition-local gradient statistics, not raw records. This is compatible with distributed learning, but does not by itself establish a formal privacy guarantee.

## Study results at a glance

| Setting | Reported result in the public preprint |
|---|---|
| Evaluation scope | Over 40 datasets under natural and synthetic covariate shift |
| Fragmented batch training | More than 20% reduction in fragmentation-induced performance degradation |
| Fragmented folds | More than 25% reduction in fragmentation-induced performance degradation |
| Federated learning | 3–5 percentage point improvement over FedAvg, FedProx and SCAFFOLD on seven benchmarks |

All figures are as reported in the preprint, limited to its experimental configurations; they are not a guarantee under every distribution shift.

## Code and reproducibility

Current public repository files include [Cross_Validation_&_C3.ipynb](Cross_Validation_%26_C3.ipynb), a research notebook, and this project documentation. Inspect the notebook's imports, data access and execution requirements before running it. The paper outlines the full method and evaluation settings; the modular scripts and dependency files described in earlier documentation are not present in the current public tree. Additional release artifacts should be linked here when available. No model weights, full experiment outputs or dataset files are asserted to have been released.

To clone the currently available materials:

~~~bash
git clone https://github.com/bukharilab/PIcsC.git
cd PIcsC
~~~

## Citation

~~~bibtex
@misc{khan2026picsc,
  title = {PIcsC: Partitioning-Induced Covariate Shift Correction},
  author = {Khan, Behraj and Mirza, Behroz and Bukhari, Syed Ahmad Chan and Syed, Tahir Qasim},
  year = {2026},
  eprint = {2607.25441},
  archivePrefix = {arXiv},
  url = {https://arxiv.org/abs/2607.25441},
  doi = {10.48550/arXiv.2607.25441}
}
~~~

## Contact and release notes

Behraj Khan — behrajkhan@gmail.com · [Bukhari Lab](https://bukharilab.org/). The paper is a public preprint. No software license is currently specified in this repository; consult the maintainers before redistribution.
