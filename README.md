YpathRAG: Pathology-Oriented Retrieval-Augmented Generation

中文概要：YpathRAG 是面向病理学高门槛场景的 RAG 框架与评测套件，采用双通道杂交检索（BGE-M3 稠密检索 + 病理词表驱动的稀疏检索）与LLM 支持证据校验，形成“检索—判别—生成”的闭环，服务于可信、可追溯的医学问答与证据生成。
English: YpathRAG is a pathology-oriented RAG framework and benchmark suite. It couples dual-channel hybrid retrieval (BGE-M3 dense + pathology-lexicon sparse) with an LLM-based supportive-evidence verifier to close the retrieval–judgment–generation loop.

What’s in this repo (scope)

Framework code (planned): hybrid retrieval pipeline, re-ranking, and evidence verification.

Reproducible configs (planned): pinned seeds & configs for end-to-end runs.

Benchmarks (reference only):

YpathR（2,440 queries, 14 candidates/question, labeled pos/neg）

YpathQA-M（300 hard questions with gold answers & keywords）
注：仓库默认提供构建与评测脚本，数据按许可从来源重建或经用户自备。

Docs (minimal for now): this README as the canonical citation landing page.

Key highlights

Hybrid retrieval for pathology: BGE-M3 dense + pathology-lexicon sparse.

Supportive-evidence verifier: reduces hallucination via evidence checking.

Designed for reproducibility: deterministic configs & seeds (to be released).

Status

This repository is being open-sourced in stages. Initial public release focuses on framework description and citation; code/configs will be added incrementally.

Citation

If you use YpathRAG in academic work, please cite:

@misc{YpathRAG_2025,
  title         = {YpathRAG: A Retrieval-Augmented Generation Framework and Benchmark for Pathology},
  author        = {Deshui Yu and Yizhi Wang and Saihui Jin and Taojie Zhu and Fanyi Zeng and Wen Qian
                   and Zirui Huang and Jingli Ouyang and Jiameng Li and Zhen Song and Tian Guan and Yonghong He},
  year          = {2025},
  eprint        = {2510.08603},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  note          = {Code and resources: https://github.com/<your-user-or-org>/YpathRAG}
}


For citing the software itself:

@software{YpathRAG_software,
  title   = {YpathRAG: Pathology-Oriented Retrieval-Augmented Generation},
  author  = {Yu, Deshui and Contributors},
  year    = {2025},
  url     = {https://github.com/<your-user-or-org>/YpathRAG},
  version = {v0.1.0}
}

License

TBD (recommended: Apache-2.0 or MIT). Please check LICENSE once published.

Contact

Maintainer: 余德水 (Deshui Yu)

Issues/Requests: please open a GitHub Issue in this repository.
