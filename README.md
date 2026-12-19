# Understanding JEPA: Architectures, LLM Integration, and Anti-Collapse Mechanisms
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25423629.svg)](https://doi.org/10.5281/zenodo.25423629)

**Author:** David KH Chan  
**Affiliation:** Wildnerve AI | Independent AI & Neural Network Researcher  
**Date:** December 18, 2026  
**DOI:** [10.5281/zenodo.xxxxxxx](https://doi.org/10.5281/zenodo.xxxxxxx) *(Update this link once Zenodo generates it)*

## 📄 Overview
Joint Embedding Predictive Architectures (JEPAs) represent a paradigm shift in machine learning, moving away from pixel/token-level reconstruction toward learning abstract representations in embedding space. 

This whitepaper explores the evolution of JEPA variants, with a specific focus on **LLM-JEPA**. While LLM-JEPA offers significant gains in representation structure and parameter efficiency, it suffers from a ~2x training overhead and relies on generative loss to prevent representation collapse. 

To address this, this document analyzes **SADL** (Supply And Demand Loss), a zero-overhead regularizer, and explores its theoretical complementarity with the **B.R.A.I.N.** (BabyBIONN) bio-inspired neural architecture, which tackles collapse at the population and cross-temporal levels.

## 📥 Download
- [📄 Download Full Whitepaper (PDF)](./Understanding%20JEPA%20-%20Google%20Docs.pdf)

## 📌 Key Contributions
1. **Comprehensive Taxonomy:** A categorized breakdown of 20+ JEPA variants across vision, 3D, multimodal, and LLM domains.
2. **LLM-JEPA Analysis:** Detailed breakdown of advantages (LoRA-friendliness, zero inference overhead) and limitations (two-view data dependency, hyperparameter instability).
3. **SADL Integration:** Analysis of Supply and Demand Loss as a plug-and-play, one-sided regularizer to prevent representation collapse without auxiliary networks.
4. **B.R.A.I.N. Complementarity:** A formal control-theoretic framework showing how B.R.A.I.N.'s cross-time drift detection (Integral control) perfectly complements SADL's per-batch variance enforcement (Proportional control).
5. **Phase 4/5 Engineering Roadmap:** Actionable design implications for implementing adaptive parameters (`spawn_demand`, `check_collapse` as a drift detector) in post-Transformer architectures.

## 📚 Citation
If you find this whitepaper useful in your research or engineering work, please cite it using the provided `CITATION.cff` file or the format below:

**BibTeX:**  
```bibtex
@techreport{chan2026understanding,
  title={Understanding JEPA: Architectures, LLM Integration, and Anti-Collapse Mechanisms},
  author={Chan, David KH},
  year={2026},
  institution={Wildnerve AI},
  doi={10.5281/zenodo.25423629},
  url={https://github.com/deyvitt/understanding-jepa-whitepaper},
  note={Available at: https://doi.org/10.5281/zenodo.25423629}
}

APA Format:
Chan, D. K. H. (2026). Understanding JEPA: Architectures, LLM Integration, and Anti-Collapse Mechanisms (Version 1.0.0) [Whitepaper]. Wildnerve AI. Zenodo. https://doi.org/10.5281/zenodo.25423629
