# B-BBEE Scorecard Reality Check

**Discipline:** Software Engineering

An interactive B-BBEE scorecard calculator built from the South African Department of Trade and Industry (the dtic) Amended Codes of Good Practice (Government Gazette No. 36928). It lets small and medium business owners test compliance scenarios—showing how QSEs and EMEs can reach Level 4 status through skills development and supplier spending without selling company equity.

Live demo: https://bongamanzini.github.io/bee-simulator-reality-check/

## What it does

- Models the five official Gazette 36928 scorecard pillars with interactive sliders:
  - Ownership (25 points)
  - Management Control (15 points)
  - Skills Development (20 points + 5 bonus)
  - Enterprise and Supplier Development (40 points + 4 bonus)
  - Socio-Economic Development (5 points)
- Applies the statutory weighting formulas and sub-minimum targets in real time as inputs change.
- Calculates the total score and resulting B-BBEE status (Level 1 down to Non-Compliant) for QSEs (R10M–R50M turnover) and EMEs (below R10M).

## Stack

- HTML5
- Vanilla JavaScript
- Tailwind CSS

## Running locally

The app runs from `index.html` with no build step or package dependencies.

1. Clone the repository:
   ```bash
   git clone https://github.com/BongaManzini/bee-simulator-reality-check.git
   cd bee-simulator-reality-check
   ```
2. Open `index.html` in a web browser.
