# Cross-Asset Momentum & Carry Alpha Engine

![CI Workflow](https://github.com/stefan931025-sys/cross-asset-momentum-carry/actions/workflows/ci.yml/badge.svg)
![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A systematic multi-factor alpha generation engine combining time-series momentum, carry yield differentials, and target volatility position scaling across liquid asset classes[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).

## 🚀 Strategy Design & Core Features

* **Multi-Factor Alpha Construction:** Combines normalized momentum Z-scores (60% weight) and yield differentials (40% weight)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
* **Volatility Targeting:** Dynamically scales leverage and position sizes based on rolling annualized asset volatility relative to portfolio target risk[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).
* **Risk Controls:** Enforces hard portfolio caps on leverage, asset concentration, and maximum drawdown parameters[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span).

---

## 📊 Mathematical Specifications

### 1. Multi-Factor Alpha Score

$$x_i = w_{\text{mom}} Z(\text{Momentum}) + w_{\text{carry}} Z(\text{Carry})$$

### 2. Volatility-Targeted Position Sizing

$$w_i^* = \frac{\sigma^{\text{Target}}}{\sigma_{e, i}} \cdot \tanh(x_i)$$

---

## 📁 Repository Structure

```text
cross-asset-momentum-carry/
├── .devcontainer/             # Devcontainer configuration for Codespaces[span_18](start_span)[span_18](end_span)
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions automated test workflow[span_19](start_span)[span_19](end_span)
├── core/
│   └── macro_overlay.py       # Multi-factor alpha & macro overlay module[span_20](start_span)[span_20](end_span)
├── tests/
│   └── test_macro_overlay.py  # Automated pytest suite[span_21](start_span)[span_21](end_span)
├── main.py                    # Main execution pipeline script[span_22](start_span)[span_22](end_span)
├── repo_auditor.py            # Static AST analysis governance tool[span_23](start_span)[span_23](end_span)
├── requirements.txt           # Python dependencies[span_24](start_span)[span_24](end_span)
└── README.md                  # System documentation[span_25](start_span)[span_25](end_span)
