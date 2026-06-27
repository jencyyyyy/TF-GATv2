# TF-GATv2: Temporal-Feature Graph Attention Network v2 for Robust Cybersecurity Intrusion Detection

## Abstract

> We present **TF-GATv2**, a robust, graph-based network intrusion detection system (NIDS) designed to classify Normal, DoS, and DDoS network traffic in Internet of Things (IoT) and industrial control environments. Network intrusion detection typically relies on tabular classifiers that treat flows independently, ignoring the relational structure of communication exchanges. In contrast, TF-GATv2 constructs dynamic graphs where host IPs represent nodes and connection flows represent edges. By incorporating multi-scale temporal features, source dispersion entropy, and temporal edge formation, our framework models time-varying traffic characteristics. We propose a three-stage feature selection pipeline — Graph-Level Kruskal-Wallis H-Test with Benjamini-Hochberg FDR correction, class-conditional Mutual Information, and Boruta all-relevant selection — to extract the most discriminative features while maintaining low computational overhead. Furthermore, we address a critical data leakage bug present in standard temporal splitting when traffic classes occupy non-overlapping time ranges, and implement a leakage-free per-class stratified temporal node-splitting strategy. To ensure resilience in adversarial settings, we evaluate the system under feature-perturbation attacks using Projected Gradient Descent Adversarial Training. Post-hoc Explainable AI attributions via GNNExplainer and block bootstrap statistical significance tests validate both predictive accuracy and adversarial robustness.

<div align="center">
    <img src="Figure_1.png" alt="TF-GATv2 Architecture and Pipeline" width="70%">
</div>

> **TF-GATv2 System Pipeline**: (a) Preprocessing and class filtering of raw ToN_IoT network logs; (b) Enhanced node and edge feature engineering incorporating source dispersion entropy, rolling temporal statistics, and multi-scale window features; (c) Temporal graph construction with leakage-free per-class stratified splitting; (d) GNN training using GATv2 with dual-pool readouts alongside GCN, GraphSAGE, and TGN baselines; (e) Adversarial training, post-hoc GNNExplainer attributions, and block bootstrap significance auditing.

---

## Installation

Clone this repository and create the Python environment.

1. **Initialize the conda environment**:
   ```bash
   conda create -n tf-gatv2 python=3.10 -y
   conda activate tf-gatv2
   ```

2. **Install the required packages**:
   ```bash
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
   pip install torch-geometric
   pip install pandas numpy scikit-learn scipy matplotlib seaborn tqdm boruta gradio
   ```

   > [!NOTE]
   > Ensure your CUDA version matches the installed PyTorch and PyTorch Geometric binaries. For custom CUDA installations, refer to the official [PyTorch Geometric Installation Guide](https://pytorch-geometric.readthedocs.io/en/latest/install/installation.html). All experiments were run on Kaggle GPU instances.

---

## Datasets & Pretrained Models

The project uses the ToN_IoT dataset, engineered into graph representations across multiple pipeline stages. All dataset artifacts and model checkpoints are hosted on Kaggle.

| Dataset / Resource | Description | Kaggle Link |
| :--- | :--- | :--- |
| **Raw Cleaned Traffic** | 15-feature main full dataset | [jency-ton](https://www.kaggle.com/datasets/jencyz/jency-ton) |
| **Filtered Dataset** | No-duplicates DoS, DDoS, and Normal traffic | [no-dups-dos-ddos-normal](https://www.kaggle.com/datasets/jencyz/no-dups-dos-ddos-normal) |
| **Enhanced Tabular Data** | 1M entries with 78 engineered columns | [1m-enhanced-78-column-data](https://www.kaggle.com/datasets/jencyz/1m-enhanced-78-column-data) |
| **Nodes and Edges** | Raw extracted node and edge flow CSVs | [1m-nodes-edges](https://www.kaggle.com/datasets/jencyz/1m-nodes-edges) |
| **Encoded Graph Inputs** | RobustScaler-encoded node and edge features | [brand-new-encoding](https://www.kaggle.com/datasets/profulina/brand-new-encoding) |
| **Constructed PyG Graphs** | PyTorch Geometric graph partitions (`.pt`) | [last-timebased-pyg-graphs](https://www.kaggle.com/datasets/rjbala/last-timebased-pyg-graphs) |
| **Natural Distribution Data** | Empirical class-proportion sample for OOD evaluation | [natural-dist](https://www.kaggle.com/datasets/profulina/natural-dist) |
| **Encoded Natural Data** | Encoded natural distribution graphs | [normal-encoded](https://www.kaggle.com/datasets/profulina/normal-encoded) |
| **Trained Normal Checkpoint** | Pretrained standard GATv2 model weights | [gatv2-final-model](https://www.kaggle.com/datasets/rjbala/gatv2-final-model/versions/1) |
| **Trained Adversarial Checkpoint** | PGD-hardened GATv2 model weights | [updated-adversarial-model](https://www.kaggle.com/datasets/rjbala/updated-adversarial-model) |

To use these on Kaggle, add each dataset as an input to the relevant notebook via the dataset panel. Paths follow the convention `/kaggle/input/<dataset-slug>/<filename>`.

---

## Notebooks

| Notebook | Description |
| :--- | :--- |
| [`1-target-classes.ipynb`](1-target-classes.ipynb) | Loads raw ToN_IoT logs, filters to DoS/DDoS/Normal, and applies hybrid temporal sampling at a 35/35/30 ratio over 1M flows. |
| [`2-node-and-edge-features.ipynb`](2-node-and-edge-features.ipynb) | Engineers 63 node and edge features from 15 raw flow attributes, including entropy metrics, rolling statistics, and multi-scale temporal edge construction at 1s/10s/60s deltas. |
| [`3-encode-features.ipynb`](3-encode-features.ipynb) | Applies RobustScaler to continuous features and label-encodes categoricals; saves encoder objects for inference reuse. |
| [`4-pyg-model-adversarial-train-test.ipynb`](4-pyg-model-adversarial-train-test.ipynb) | Constructs PyG graphs over 60-second sliding windows with per-class temporal splits, and documents the fix for the non-overlapping timestamp leakage bug. |
| [`5-models-and-adv-train-code-and-explaninability.ipynb`](5-models-and-adv-train-code-and-explaninability.ipynb) | Runs three-stage feature selection (KW-BH, MI, Boruta), trains GATv2 with PGD adversarial hardening, and produces GNNExplainer attributions. |
| [`5-models-and-adv-train-code-and-explaninability-more-model.ipynb`](5-models-and-adv-train-code-and-explaninability-more-model.ipynb) | Trains and evaluates GCN, GraphSAGE, and TGN-Adapted baselines for comparative benchmarking against GATv2. |
| [`abl-b-update-5-models-and-adv-train-code-and-xai.ipynb`](abl-b-update-5-models-and-adv-train-code-and-xai.ipynb) | Ablation B: reruns training with corrected layer ordering and verifies B1 (source features zeroed), B2 (edge-free), and B3 (Focal vs. Cross-Entropy loss). |
| [`c-review-leakage-test.ipynb`](c-review-leakage-test.ipynb) | Independent leakage audit confirming per-class temporal ordering and that edge assignment by node membership produces well-formed splits for all three classes. |
| [`d-ablation-different-sample-2-node-and-edge-feat.ipynb`](d-ablation-different-sample-2-node-and-edge-feat.ipynb) | Out-of-distribution evaluation on natural class proportions (DDoS 72.5%, DoS 21.6%, Normal 5.9%) without model retraining. |
| [`f-result-test.ipynb`](f-result-test.ipynb) | Block bootstrap significance test reporting 95% CIs and paired t-tests on accuracy differences between standard and adversarially trained GATv2 across PGD epsilon values. |

---

## Acknowledgements

We thank the authors of the following open-source resources:

- **PyTorch Geometric**: [pyg-team/pytorch_geometric](https://github.com/pyg-team/pytorch_geometric)
- **BorutaPy**: [scikit-learn-contrib/boruta_py](https://github.com/scikit-learn-contrib/boruta_py)
- **GATv2 (Brody et al., ICLR 2022)**: [arXiv:2105.14491](https://arxiv.org/abs/2105.14491)
- **GNNExplainer (Ying et al., NeurIPS 2019)**: [arXiv:1903.03894](https://arxiv.org/abs/1903.03894)
- **ToN_IoT Dataset**: [UNSW Canberra Cyber](https://www.unsw.adfa.edu.au/unsw-canberra-cyber/cybersecurity/ADFA-NB15-Datasets/ton_iot.html)