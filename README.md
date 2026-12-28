# Thermodynamics of Mixtures

A computational study of the thermodynamic behavior of binary mixtures using Python. This academic project explores vapor–liquid equilibrium (VLE), liquid–liquid equilibrium (LLE), and phase stability through different thermodynamic models.

## Project Overview

The project is divided into two parts:

### Part I — Acetone–Methanol System

- Vapor–liquid equilibrium calculations using:
  - Peng–Robinson equation of state (\(\phi\)–\(\phi\)).
  - NRTL activity coefficient model (\(\gamma\)–\(\phi\)), assuming an ideal vapor phase.
  - Ideal Raoult's law.
- Bubble-point and dew-point calculations.
- Temperature–composition diagrams (T–x–y).
- Flash calculations using the Rachford–Rice equation.
- Phase stability analysis using Gibbs free energy and the tangent plane distance criterion.

### Part II — 1-Butanol–Water System

- Liquid–liquid equilibrium analysis.
- NRTL activity coefficients.
- Gibbs free energy of mixing.
- Symmetric Margules model.
- Binodal curve and common tangent analysis.

## Technologies and Libraries

- Python
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
thermodynamics-of-mixtures/
├── notebooks/
│   └── thermodynamics_of_mixtures.ipynb
├── report/
│   └── report.pdf
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/thermodynamics-of-mixtures.git
cd thermodynamics-of-mixtures
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Academic Context

Developed as part of coursework in Chemical Engineering at the University of Concepción, Chile.

The repository includes the computational notebook and the corresponding academic report.

## Notes

The results depend on the thermodynamic models, parameters, and assumptions used in the calculations. They should be interpreted within the scope of the original academic study.
