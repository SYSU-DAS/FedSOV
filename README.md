## FedSOV: A Secure Ownership Verification Scheme for Large-Scale Federated Learning System

> **Note**: The associated paper is currently under review. This repository presents the overall framework, embedding layer configurations, and environment specifications. The complete source code (hash watermark generation, federated training/embedding, and ownership verification scripts) will be released upon acceptance.

---

### Framework Overview

<p align="center">
  <img width="988" alt="An illustration of FedSOV" src="imgs/framework.png" />
</p>

FedSOV consists of three main stages:

1. **Hash Watermark Generation**: Each participating client $c_i \in \{c_1, \dots, c_K\}$ generates an asymmetric key pair $(sk_i, pk_i)$ under public system parameters $SP$ and retains $sk_i$ locally as its private ownership credential. The server sorts $\{pk_i\}_{i=1}^K$ in lexicographic order of their binary encoding, concatenates them into $pk_{con}$, and computes a fixed-length $n$-bit global hash watermark $\mathbf{h} = \mathrm{H}(pk_{con}) \in \{0, 1\}^n$ using SHAKE (SHA-3). This decouples the watermark length from the number of clients.
2. **Watermark Embedding**: During federated learning, all clients embed the shared global hash watermark $\mathbf{h}$ into designated normalization-layer scale parameters $\mathbf{W}_\gamma$ via a shared projection matrix $\mathbf{E}$, optimizing the main task loss jointly with a hinge-like watermark regularization term ($\alpha = 0.2, \mu = 0$ by default) over bipolar targets $t_i = 2h_i - 1 \in \{-1, +1\}$.
3. **Two-Step Ownership Verification**:
   - *Watermark Check*: Given a suspected model, the verifier extracts $\mathbf{h}' \in \{0, 1\}^n$ from $\mathbf{W}_t \mathbf{E}$ and checks whether $|\mathrm{H}(pk_{con}) \oplus \mathbf{h}'|_1 < n - n \cdot r(n)$ against the theoretical security boundary $r(n)$.
   - *Signature Verification*: Once the watermark check passes, the claimant proves ownership by producing an unforgeable Boneh–Boyen short signature on a fresh verifier challenge using its secret key $sk_i$, which is verified against $pk_i \in pk_{con}$.

---

### Repository Contents

```text
FedSOV/
├── configs/
│   ├── alexnet_watermark.json     # Target watermark embedding layers for AlexNet (Conv3–Conv5)
│   └── resnet18_watermark.json    # Target watermark embedding layers for ResNet-18 (Res5 / layer4)
├── imgs/
│   └── framework.png              # Overview diagram of FedSOV
├── requirements.txt               # Core Python dependencies
└── README.md
```

### Environment Setup

The implementation is developed and tested with Python 3.8+ and PyTorch 1.8.1+:

```bash
pip install -r requirements.txt
```

### Code Release Plan

- [x] Overall framework description and architecture diagram
- [x] Watermark embedding layer configurations (`configs/`) and environment specification (`requirements.txt`)
- [ ] Hash watermark generation module (Algorithm 1)
- [ ] Federated training and watermark embedding pipeline (Algorithm 2)
- [ ] Two-step ownership verification and evaluation scripts (Algorithm 3)
