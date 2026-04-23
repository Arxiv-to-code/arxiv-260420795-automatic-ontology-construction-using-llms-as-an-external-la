# Automatic Ontology Construction Using LLMs as an External Layer of Memory, Verification, and Planning for Hybrid Intelligent Systems

> Unofficial implementation scaffold — arXiv:2604.20795

[![arXiv](https://img.shields.io/badge/arXiv-2604.20795-b31b1b.svg)](https://arxiv.org/abs/2604.20795)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)]()

## Paper

**Automatic Ontology Construction Using LLMs as an External Layer of Memory, Verification, and Planning for Hybrid Intelligent Systems**  
Pavel Salovskii, Iuliia Gorshkova  
[https://arxiv.org/abs/2604.20795](https://arxiv.org/abs/2604.20795)

### Abstract

This paper presents a hybrid architecture for intelligent systems in which large language
models (LLMs) are extended with an external ontological memory layer. Instead of relying
solely on parametric knowledge and vector-based retrieval (RAG), the proposed approach
constructs and maintains a structured knowledge graph using RDF/OWL representations,
enabling persistent, verifiable, and semantically grounded reasoning.   The core
contribution is an automated pipeline for ontology construction from heterogeneous data
sources, including documents, APIs, and dialogue logs. The system performs entity
recognition, relation extraction, normalization, and triple generation, followed by
validation using SHACL and OWL constraints, and continuous graph updates. During
inference, LLMs operate over a combined context that integrates vector-based retrieval
with graph-based reasoning and external tool interaction.   Experimental observations on
planning tasks, including the Tower of Hanoi benchmark, indicate that ontology
augmentation improves performance in multi-step reasoning scenarios compared to baseline
LLM systems. In addition, the ontology layer enables formal validation of generated
outputs, transforming the system into a generation-verification-correction pipeline.   The
proposed architecture addresses key limitations of current LLM-based systems, including
lack of long-term memory, weak structural understanding, and limited reasoning
capabilities. It provides a foundation for building agent-based systems, robotics
applications, and enterprise AI solutions that require persistent knowledge,
explainability, and reliable decision-making.

---

## Overview

This repository provides a structured implementation scaffold for the above paper.
The core algorithms are stubbed out — contributions to complete the implementation are welcome.

## Project Structure

```
.
├── main.py              # Entry point (train / eval / infer)
├── requirements.txt     # Python dependencies
├── config.yaml          # Hyperparameter config
├── data/                # Dataset directory (not included)
└── outputs/             # Training outputs
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Train (stub — implement main.py first)
python main.py --mode train --config config.yaml

# Eval
python main.py --mode eval --checkpoint outputs/checkpoints/best.pt
```

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Model architecture | 🚧 Stub | See `Model.forward()` in main.py |
| Training loop | 🚧 Stub | See `train()` in main.py |
| Data loading | 🚧 Stub | See `load_data()` in main.py |
| Evaluation | 🚧 Stub | See `Model.evaluate()` in main.py |

## Citation

```bibtex
@article{automatic2026,
  title={Automatic Ontology Construction Using LLMs as an External Layer of Memory, Verification, and Planning for Hybrid Intelligent Systems},
  author={Pavel Salovskii and Iuliia Gorshkova},
  journal={arXiv preprint arXiv:2604.20795},
  year={2026}
}
```

## License

MIT
