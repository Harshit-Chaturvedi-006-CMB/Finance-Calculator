# Finance Calculator

A simple single-page finance calculator built in HTML, CSS, and JavaScript. This tool demonstrates common time-value-of-money calculations for lump-sum and series cash flows, with a lightweight UI and reusable formula engine.

## What is included

- `Finance.html` — the complete finance calculator application
- No build tools or dependencies required

## Concepts used

### Time Value of Money
The calculator is based on the principle that money has time value: a rupee today is worth more than a rupee in the future because it can earn interest.

### Interest rate and compounding
The formulas assume an annual nominal interest rate and annual compounding.

### Lump-sum vs. uniform series
- Lump-sum calculations handle one-time present or future values.
- Uniform series calculations handle repeated equal payments or receipts over a period.

## Modes and formulas

### 1. Single Payment Future Value (`spfv`)
- Formula: `F = P × (1 + i)^n`
- Inputs: present value, annual interest rate, years
- Use case: find how much a lump sum invested today will grow to after `n` years.

### 2. Single Payment Present Value (`sppv`)
- Formula: `P = F / (1 + i)^n`
- Inputs: future value goal, annual interest rate, years
- Use case: determine the amount you must invest today to reach a future target.

### 3. Uniform Series Compound Amount (`usca`)
- Formula: `F = A × ((1 + i)^n - 1) / i`
- Inputs: annual deposit, annual interest rate, years
- Use case: estimate the future value of equal yearly deposits (e.g., recurring savings).

### 4. Sinking Fund Deposit (`sfd`)
- Formula: `A = F × i / ((1 + i)^n - 1)`
- Inputs: target amount, annual interest rate, years
- Use case: calculate the yearly payment needed to reach a future fund goal.

### 5. Uniform Series Present Value (`uspv`)
- Formula: `P = A × ((1 - (1 + i)^{-n}) / i)`
- Inputs: annual cash flow, annual interest rate, years
- Use case: find the present value of a series of future equal payments, such as annuities or loan installments.

### 6. Capital Recovery Formula (`crf`)
- Formula: `A = P × (i × (1 + i)^n) / ((1 + i)^n - 1)`
- Inputs: loan amount or present value, annual interest rate, years
- Use case: compute the amount of annual payment needed to repay a loan or recover investment cost.

## Code structure

The app stores each calculation mode in a `formulas` JavaScript object. Each mode includes:

- `fields` — the input labels required for the calculation
- `calc` — a function that computes the result using the entered values
- `text` — a formatted summary string shown to the user
- `summary` — a short explanation of the calculation

The app flow:

1. User selects a calculation type from the dropdown.
2. The script generates the required numeric input fields.
3. When the user clicks **Calculate**, the selected formula computes the result.
4. The result is displayed in a readable sentence.
5. Calculation history is stored in `localStorage`.

## Example applications

- `spfv`: planning how much a one-time investment grows in a fixed period.
- `sppv`: computing how much to save today for a future holiday or purchase.
- `usca`: projecting the accumulated value of regular yearly savings.
- `sfd`: determining the contribution needed each year to reach a future goal.
- `uspv`: valuing a stream of fixed future payments today.
- `crf`: estimating annual repayment for a loan or asset purchase.

## How to use

1. Open `Finance.html` in a browser.
2. Enter a description for the calculation.
3. Select the calculation type.
4. Fill in the numeric inputs.
5. Click **Calculate** to see the result.

## Notes

- All amounts are shown in Indian rupees (`₹`) for examples.
- Interest rate inputs use percentage values (for example, `8` for 8%).
- The app stores calculation history in the browser, so results persist across page refreshes.
