# 🩺 Complexity and Approximability Analysis of DVH-Cover in Radiotherapy

**Author:** Jery Rodríguez Fernández  
**Institution:** University of Havana, Faculty of Mathematics and Computer Science  
**Year:** 2026

## 📄 About this Repository
This repository contains the final research document: **"Complexity and approximability analysis of tumor coverage under dose-volume constraints (DVH-Cover) in radiotherapy."**

The document provides a formal mathematical and computational analysis of treatment planning in Intensity-Modulated Radiation Therapy (IMRT). Specifically, it isolates the combinatorial subproblem arising from dose-volume constraints (e.g., "no more than 20% of the lung may receive more than 20 Gy").

## 🔬 Key Contributions
- **Formal Model:** Defines the abstract combinatorial problem **DVH-COVER** with explicit linear dose hypotheses.
- **Combinatorial Characterization:** Proves that under the linear model, DVH-COVER is exactly the **RED-BLUE SET COVER** problem.
- **Complexity:** Proves that DVH-COVER is **NP-complete** (and strongly NP-hard) via a reduction from the **SET COVER** problem, even when restricted to 0/1 data.
- **Inapproximability:** Demonstrates that no polynomial-time algorithm can approximate the problem within a factor `(1 - ε) ln n` unless `P = NP`.
- **Approximation Algorithm:** Provides a weighted greedy algorithm with a guaranteed approximation factor of `f · H_s` (where `f` is the maximum number of beamlets reaching a single organ voxel).
- **Extensions:** Explores the extension with positive tolerance, showing the problem remains hard and the greedy algorithm loses its guarantee.
- **Machine Learning Connection:** Discusses how these rigorous theoretical results can be used to evaluate machine learning methods in radiotherapy planning (quality certificates and fallback solutions).

## 📚 Keywords
`radiotherapy` `IMRT` `dose-volume constraints` `NP-hardness` `approximation algorithms` `inapproximability` `Red-Blue Set Cover` `Set Cover` `combinatorial optimization` `machine learning` `treatment planning`

## ⚖️ License
This document is licensed under the **MIT License**. You are free to share and adapt the material, provided that appropriate credit is given to the author.
