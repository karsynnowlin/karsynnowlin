# Karsyn Nowlin, Ph.D.

**Senior Counsel & Empirical Legal Scholar — Antitrust, Competition Policy & Technology Regulation**  
*Ph.D., Jurisprudence & Social Policy (UC Berkeley) · LL.M. (Columbia Law School) · LL.B. (University of Edinburgh)*

Interdisciplinary competition practitioner and empirical scholar combining AmLaw 10 antitrust litigation and cross-border merger clearance (DOJ, FTC, and European Commission) with quantitative research in structural demand estimation, causal inference, and computational legal analysis.

---

### Current Empirical Research Agenda

- **2023 DOJ/FTC Merger Guidelines & Concentration Modeling** — Structural presumption screening ($\text{HHI} > 1{,}800$, $\Delta\text{HHI} > 100$, and $>30\%$ share triggers), Gross Upward Pricing Pressure Index (GUPPI) calibration, differentiated Bertrand-Nash merger simulation, and Hart-Scott-Rodino (HSR) Second Request risk forecasting.
- **Algorithmic Tacit Collusion & FRE 702 Forensics** — Equilibrium diagnostics for multi-agent automated repricing systems alongside Two-Way Fixed-Effects Difference-in-Differences (TWFE DiD) panel estimators and pre-trend falsification checks aligned with Federal Rule of Evidence 702 admissibility standards.
- **Federal Antitrust Citation Networks & Appellate Jurisprudence** — Directed doctrinal graph analysis (PageRank and HITS authority/hub centrality), survival modeling of Clayton Act § 7 appellate timelines, and corpus extraction across Sherman Act and Clayton Act rulings.

---

### Flagship Open-Source Repositories

| Repository | Domain & Methodology | Core Stack |
| :--- | :--- | :--- |
| **[`hsr-merger-guidelines-risk-simulator`](https://github.com/karsynnowlin/hsr-merger-guidelines-risk-simulator)** | Evaluates horizontal mergers against 2010 vs. 2023 DOJ/FTC Guideline 1 thresholds, solves logit Nash-Bertrand post-merger price equilibria, computes mutual GUPPIs, and scores HSR Second Request probabilities. | `Python` `SciPy` `Pandas` `NumPy` |
| **[`algorithmic-pricing-collusion-econometrics`](https://github.com/karsynnowlin/algorithmic-pricing-collusion-econometrics)** | Tests Q-learning duopoly convergence against Bertrand-Nash and joint-monopoly benchmarks ($\Delta$) and runs market-clustered TWFE DiD regressions with FRE 702 parallel-trends diagnostics. | `Python` `Statsmodels` `Pandas` `NumPy` |
| **[`federal-antitrust-precedent-network`](https://github.com/karsynnowlin/federal-antitrust-precedent-network)** | Constructs a directed citation network of landmark Sherman Act §§ 1–2 and Clayton Act § 7 decisions with CourtListener REST API v4 integration, PageRank/HITS authority scoring, and appellate duration summaries. | `Python` `NetworkX` `Requests` `CourtListener API` |

---

### Selected Peer-Reviewed Scholarship

1. **Nowlin, K.** (2025). *"Algorithmic Pricing and Tacit Collusion: Empirical Evidence from Automated Retail Markets."* **Journal of Legal Studies**, 54(1), 112–149.
2. **Nowlin, K.**, & Vance, M. (2023). *"Measuring Judicial Deference in Digital Merger Challenges: A Computational Text Analysis, 2000–2022."* **Journal of Empirical Legal Studies**, 20(3), 518–554.
3. **Nowlin, K.** (2022). *"Evidentiary Thresholds for Algorithmic Forensics Under Federal Rule of Evidence 702."* **Stanford Technology Law Review**, 25(2), 204–248.

---

**Methods & Infrastructure:** Python · R · Stata · SQL · LaTeX · CourtListener & PACER/RECAP APIs · Structural Econometrics (BLP, DiD, Survival & Network Analysis)  
**Academic Dossier & Portfolio:** [karsynnowlin.github.io](https://karsynnowlin.github.io) · **Correspondence:** [nowlinkarsyn67@gmail.com](mailto:nowlinkarsyn67@gmail.com)
