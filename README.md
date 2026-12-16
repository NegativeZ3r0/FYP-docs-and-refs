# Hybrid GNN-LLM Pipeline for C/C++ Vulnerability Detection and Patch Suggestion

An automated security analysis pipeline that combines **Code Property Graphs (CPGs)**, **Graph Neural Networks (GNNs)**, and **Large Language Models (LLMs)** to detect software vulnerabilities in C/C++ code changes and generate actionable patches.

---

## Overview

Traditional static analysis tools often struggle with high false-positive rates or lack deep semantic context, while standalone LLMs face token limits and struggle to reason over large, multi-file repositories. This hybrid approach solves both problems:

1. **Structural Filtering (GNN):** Converts code changes into Code Property Graphs, isolates only the affected subgraphs, and uses a GNN trained on **MegaVul** to rapidly classify whether a change introduces a vulnerability.
2. **Semantic Reasoning & Remediation (LLM):** Passes only the flagged vulnerable subgraphs—along with their structural context—to an LLM to explain the root cause (e.g., buffer overflow, use-after-free) and suggest a targeted patch.

---

## Pipeline Workflow

1. **Graph Representation:** Parse the cached parent C/C++ codebase and incoming code changes into a unified Code Property Graph (AST, CFG, and PDG/Data-Flow edges) using Joern.
2. **Subgraph Isolation:** Extract the localized subgraphs impacted by the code diff (slicing around modified nodes and taint paths) to avoid processing the entire repository.
3. **GNN Model Training:** Train a multi-relational GNN classifier (such as `FastVulnGNN`) on the **MegaVul** dataset to distinguish between vulnerable and safe code structures.
4. **Vulnerability Classification:** Run inference on the isolated subgraphs to classify each modified region as **Vulnerable** or **Safe**.
5. **LLM Explanation & Patch Generation:** If a subgraph is classified as **Vulnerable**, serialize the subgraph context and source snippet to an LLM to generate a human-readable vulnerability explanation and a candidate security patch.

---

## Dataset

| **Dataset** | **Type** | **Languages / CWEs** | **Scale / Key Stats** | **CPG & GNN Training Relevance** |
| :--- | :--- | :--- | :--- | :--- |
| [**MegaVul**](https://github.com/Icyrockton/MegaVul#getting-started) | Real-World | C/C++, Multiple CWEs | 952 vuln, 15,871 non-vuln (1,904 balanced) | Includes pre-computed Joern CPGs with 33 node and 21 edge types; ideal for `FastVulnGNN`. |

---

## Learning Resources & References

### Video Lectures & Playlists
* **3Blue1Brown:** [Neural Networks](https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=YywqY28auQHWvN2x)
* **Welch Labs:** [Neural Networks Demystified](https://youtube.com/playlist?list=PLiaHhY2iBX9hdHaRr6b7XevZtgZRa1PoU&si=drADguQHWvN2x)
* **Stanford CS224W:** [Machine Learning with Graphs (Jure Leskovec)](https://youtube.com/playlist?list=PLoROMvodv4rOP-ImU-O1rYRg2RFxomvFp&si=aWfrEHd7_dotZrvL)
* **Vizuara:** [Graph Neural Networks - Theory, Applications and Research](https://youtube.com/playlist?list=PLPTV0NXA_ZSg4Pimkso0nHxwYMB6IGX7l&si=LLfTAqWyhhvchRFj)
* **Talk:** [Graph-based Vulnerability Discovery — Featuring Dr. Tom Ganz](https://www.youtube.com/watch?v=KWG5v1oHwMM)
* **ICLR 2021 Keynote:** [Geometric Deep Learning: The Erlangen Programme of ML — Michael Bronstein](https://www.youtube.com/watch?v=w6Pw4MOzMuo&pp=0gcJCRMMAYcqIYzv)

### Articles & Industry Tools
* **Codebadger:** [GitHub Repository](https://github.com/qcri/codebadger) | [Official Website](https://www.codebadgertech.com/)
* **NiteAgent:** [Building an AI Code Review Agent](https://niteagent.com/blog/building-ai-code-review-agent/?hl=enIN#:~:text=Multi%2DAgent%20Code%20Review%20Architecture%20The%20production%20architecture,review%2C%20deduplicates%2C%20%E2%94%82%20%E2%94%82%20prioritizes%2C%20formats%20output)
* **DZone:** [Modern Vulnerability Detection: Using GNNs to Find Subtle Bugs](https://dzone.com/articles/modern-vulnerability-detection-gnns-subtle-bugs)
* **Keygraph:** [Agentic SAST](https://keygraph.io/agentic-sast)

### Related Repositories
* **SAP Security Research:** [Taint Graph Extractor](https://github.com/SAP-archive/security-research-taintgraphs)
