# 8th Pay Salary Calculator

A simple, responsive web calculator that estimates a new basic salary from a 7th CPC basic pay using a selected fitment factor.

> **Important:** This is an unofficial estimation tool. The fitment factors included in the calculator are assumptions/options from the original project and should not be treated as official 8th Pay Commission recommendations or government salary calculations.

## Features

- Enter 7th CPC basic pay.
- Select a fitment factor:
  - 2.86
  - 2.08
  - 1.92
- Calculates estimated new basic pay.
- Displays the calculation steps.
- Shows validation for invalid or empty input.
- Runs entirely in the browser.
- No backend, database, framework, or installation required.

## Calculation

The calculator uses:

```text
New Basic Pay = 7th CPC Basic Pay × Fitment Factor
```

Example:

```text
₹50,000 × 2.08 = ₹1,04,000
```

## Project Structure

```text
8th-pay-salary-calculator/
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── bug_report.md
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── index.html
```

## Run Locally

No installation is required.

1. Download or clone the repository.
2. Open `index.html` in any modern browser.
3. Enter the basic pay.
4. Select a fitment factor.
5. Click **Calculate Salary**.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. Open the repository's **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. Save the settings.
6. GitHub will provide a public Pages URL.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript

## Limitations

This calculator estimates **basic pay only**. It does not calculate:

- DA
- HRA
- TA
- Other allowances
- Deductions
- Pension
- Income tax
- Arrears
- Actual government pay-matrix revisions

The project should therefore be treated as an educational/estimation calculator rather than an official salary calculator.

## Disclaimer

The project does not represent the Government of India, the 8th Central Pay Commission, or any government department. Always verify official pay rules, fitment factors, and revised pay matrices from official government sources before making financial decisions.

## License

Released under the MIT License. See `LICENSE`.
