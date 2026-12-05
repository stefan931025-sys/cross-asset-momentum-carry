# Cross-Asset Momentum & Carry Alpha Engine

![Cross-Asset Momentum & Carry Alpha Engine CI](https://github.com/stefan931025-sys/cross-asset-momentum-carry/actions/workflows/ci.yml/badge.svg)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg)

A systematic multi-factor alpha generation engine combining time-series momentum, carry yield differentials, and target volatility position scaling across liquid asset classes.

---

## Strategy Design & Core Features

* **Multi-Factor Alpha Construction:** Combines normalized momentum Z-scores (60% weight) and yield differentials (40% weight).
* **Volatility Targeting:** Dynamically scales leverage and position sizes based on rolling annualized asset volatility relative to portfolio target risk.
* **Risk Controls:** Enforces hard portfolio caps on leverage, asset concentration, and maximum drawdown parameters.

---

## Mathematical Specifications

### 1. Multi-Factor Alpha Score

$$z_i = w_{\text{mom}} Z(\text{Momentum}) + w_{\text{carry}} Z(\text{Carry})$$

### 2. Volatility-Targeted Position Sizing

$$w_i^* = \frac{\sigma^{\text{Target}}}{\sigma_{r,i}} \cdot \tanh(z_i)$$

---

## Repository Structure

```text
cross-asset-momentum-carry/
├── .devcontainer/           # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml           # GitHub Actions automated test workflow
├── core/
│   └── macro_overlay.py     # Multi-factor alpha & macro overlay
├── tests/
│   └── test_macro_overlay.py # Automated pytest suite
├── .gitignore
├── LICENSE
├── main.py                  # Main execution pipeline script
├── README.md                # System documentation
├── repo_auditor.py          # Static AST analysis governance tool
└── requirements.txt         # Python dependencies
