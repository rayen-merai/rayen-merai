<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Rayen Merai: ML and security student looking for a PFE internship">
<img src="./assets/log.svg" width="100%" alt="ETAP internship 2026, ISIMA since 2024, CS baccalaureate, CCNA 2">
<img src="./assets/stack.svg" width="100%" alt="Machine learning, programming, security, systems and networking skills">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rayen--merai-39d353?style=for-the-badge&labelColor=0d1117)](https://www.linkedin.com/in/rayen-merai/)
[![Email](https://img.shields.io/badge/Email-merairayen05-39d353?style=for-the-badge&labelColor=0d1117)](mailto:merairayen05@gmail.com)

</div>

## `~/projects`

### 🛡️ [AI web vulnerability scanner](https://github.com/rayen-merai/ai-web-vulnerability-scanner)
Finds reflected XSS and SQL error indicators, and flags unusual HTTP responses with an Isolation Forest.

```mermaid
flowchart LR
  T[Authorized target] --> C[Same-origin crawler]
  C --> X[XSS and SQLi probes]
  C --> H[Header and cookie checks]
  C --> F[Isolation Forest]
  X --> R[(JSON / HTML report)]
  H --> R
  F --> R
  R --> D[Flask dashboard]
```

### ☁️ [Private mini-cloud](https://github.com/rayen-merai/opennebula-mini-cloud)
OpenNebula on KVM with an isolated VM network, snapshots and scripted backups.

```mermaid
flowchart LR
  A[Admin browser] --> S[Sunstone UI]
  subgraph FE[Front-end]
    S --> O[OpenNebula]
    B[(Backups)]
  end
  subgraph KVM[KVM host]
    H[libvirt / QEMU]
    subgraph N[Isolated network 10.10.10.0/24]
      W[vm-web]
      DB[vm-db]
      V[vm-3]
    end
    H --> N
  end
  O -- SSH --> H
  H -. rsync backups .-> B
```

### 📚 [T1D-RAG](https://github.com/rayen-merai/t1d-rag)
A local chatbot that answers questions about type 1 diabetes from one research paper, with page citations.

```mermaid
flowchart LR
  P[Research paper PDF] --> I[Chunk and embed] --> V[(ChromaDB)]
  Q[Question in FR or EN] --> V
  V -- top 6 chunks --> L[Qwen 2.5 on Ollama]
  L --> A[French answer with page numbers]
```

### 🧠 [Brain MRI classification](https://github.com/rave-code/CT-SCAN)
Tumor / no tumor with classical ML. The tuned SVM reached **97.8% accuracy** on an 80/20 image-level split (educational project, not a medical tool).

```mermaid
flowchart LR
  M[MRI image] --> G[Grayscale 128×128]
  G --> HOG[HOG: shape]
  G --> LBP[LBP: texture]
  HOG --> F[Feature vector]
  LBP --> F
  F --> SVM[Tuned RBF SVM]
  F --> KNN[KNN, k=5]
  SVM --> Y{Tumor?}
  KNN --> Y
```

### Also built
- [RAG chatbot](https://github.com/rayen-merai/rag-chatbot) for question answering over documents.
- [Mental health text classification](https://github.com/rayen-merai/MentalHealthClassification).
- Linux server hardening on Ubuntu: Lynis audit, UFW, Fail2ban and SSH keys.
