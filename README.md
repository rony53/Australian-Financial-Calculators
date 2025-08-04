# Australian Financial Calculators - Complete Formulas Reference

## Table of Contents
1. [Loan Repayment Calculator](#loan-repayment-calculator)
2. [Income Tax Calculator](#income-tax-calculator)
3. [Savings Calculator](#savings-calculator)
4. [Compound Interest Calculator](#compound-interest-calculator)
5. [Extra Repayment Calculator](#extra-repayment-calculator)
6. [Lump Sum Repayment Calculator](#lump-sum-repayment-calculator)
7. [How Long to Repay Calculator](#how-long-to-repay-calculator)
8. [Split Loan Calculator](#split-loan-calculator)
9. [Leasing Calculator](#leasing-calculator)
10. [Property Buying Cost Calculator](#property-buying-cost-calculator)
11. [Property Selling Cost Calculator](#property-selling-cost-calculator)
12. [Credit Card Calculator](#credit-card-calculator)
13. [Reverse Mortgage Calculator](#reverse-mortgage-calculator)
14. [Income Annualisation Calculator](#income-annualisation-calculator)
15. [Income Gross Up Calculator](#income-gross-up-calculator)
16. [Savings Goal Calculator](#savings-goal-calculator)
17. [Savings Goal Deposit Calculator](#savings-goal-deposit-calculator)
18. [Fortnightly Repayment Calculator](#fortnightly-repayment-calculator)
19. [Mortgage Switching Calculator](#mortgage-switching-calculator)
20. [Budget Planner](#budget-planner)

---

## Loan Repayment Calculator

### Principal and Interest Loan Formula
```
Monthly Payment = P × (r × (1 + r)^n) / ((1 + r)^n - 1)
```
Where:
- P = Principal loan amount
- r = Monthly interest rate (annual rate ÷ 12)
- n = Total number of payments (years × 12)

### Interest Only Loan Formula
```
Monthly Payment = P × r
```
Where:
- P = Principal loan amount
- r = Monthly interest rate (annual rate ÷ 12)

### Other Payment Frequencies
```
Fortnightly Payment = Monthly Payment × 12 ÷ 26
Weekly Payment = Monthly Payment × 12 ÷ 52
```

### Total Interest Formula
```
Total Interest = (Monthly Payment × Total Payments) - Principal
```

---

## Income Tax Calculator

### Progressive Tax Brackets (2024-25)
```
Tax = Base Tax + (Taxable Income in Bracket × Marginal Rate)
```

### Medicare Levy
```
Medicare Levy = Taxable Income × 0.02 (for residents)
```

### HELP/HECS Repayment
```
HELP Repayment = Taxable Income × Repayment Rate
```

### Total Tax Formula
```
Total Tax = Income Tax + Medicare Levy + HELP Repayment
Effective Tax Rate = (Total Tax ÷ Taxable Income) × 100
```

---

## Savings Calculator

### Compound Interest with Regular Contributions
```
Balance = Initial Investment + Monthly Contribution
Monthly Interest = Balance × Monthly Rate
New Balance = Balance + Monthly Interest
```

### Goal Achievement Calculation
```
Goal Achievement % = (Total Saved ÷ Savings Goal) × 100
Time to Goal = Months until goal reached ÷ 12
```

### Interest Earned Formula
```
Total Interest = Sum of all monthly interest payments
```

---

## Compound Interest Calculator

### Compound Interest Formula
```
Final Balance = P × (1 + r/n)^(n×t) + PMT × ((1 + r/n)^(n×t) - 1) / (r/n)
```
Where:
- P = Principal amount
- r = Annual interest rate
- n = Number of times interest is compounded per year
- t = Time in years
- PMT = Regular contribution

### Effective Annual Rate
```
Effective Annual Rate = ((1 + Monthly Rate)^12 - 1) × 100
```

### Compound Effect
```
Compound Effect = Total Interest - Simple Interest
Simple Interest = (Principal × Rate × Time) + (Contribution × Rate × Time × (Time + 1) ÷ 2)
```

---

## Extra Repayment Calculator

### New Monthly Payment
```
New Monthly Payment = Current Payment + Extra Amount
```

### Interest Saved Formula
```
Original Total Interest = (Current Payment × Total Payments) - Loan Balance
New Total Interest = (New Monthly Payment × New Term) - Loan Balance
Interest Saved = Original Total Interest - New Total Interest
```

### Time Saved
```
Time Saved = Original Term - New Term
```

---

## Lump Sum Repayment Calculator

### New Loan Balance After Lump Sum
```
New Balance = Current Balance - Lump Sum Amount
```

### Interest Savings
```
Interest Saved = Original Total Interest - New Total Interest
```

### Loan Term Reduction
```
New Term = Calculate remaining payments with new balance
```

---

## How Long to Repay Calculator

### Repayment Timeline
```
Remaining Balance = Principal - (Monthly Payment - Interest Payment)
Years to Repay = Total months ÷ 12
```

### Total Interest Calculation
```
Total Interest = (Monthly Payment × Total Payments) - Principal
```

---

## Split Loan Calculator

### Fixed Rate Portion
```
Fixed Payment = Fixed Principal × (r × (1 + r)^n) / ((1 + r)^n - 1)
```

### Variable Rate Portion
```
Variable Payment = Variable Principal × (r × (1 + r)^n) / ((1 + r)^n - 1)
```

### Total Payment
```
Total Payment = Fixed Payment + Variable Payment
```

---

## Leasing Calculator

### Monthly Lease Payment
```
Monthly Payment = (Capitalized Cost - Residual Value) ÷ Lease Term + Money Factor × (Capitalized Cost + Residual Value)
```

### Money Factor
```
Money Factor = Annual Interest Rate ÷ 2400
```

### Total Lease Cost
```
Total Cost = Monthly Payment × Lease Term + Down Payment
```

---

## Property Buying Cost Calculator

### Stamp Duty Calculation (NSW Example)
```
If First Home Buyer and Price ≤ $800,000:
    Stamp Duty = $0
Else:
    If Price ≤ $80,000:
        Stamp Duty = Price × 0.0125
    Else If Price ≤ $300,000:
        Stamp Duty = $1,000 + (Price - $80,000) × 0.015
    Else If Price ≤ $1,000,000:
        Stamp Duty = $4,300 + (Price - $300,000) × 0.04
    Else:
        Stamp Duty = $32,300 + (Price - $1,000,000) × 0.055
```

### LMI (Lenders Mortgage Insurance)
```
LVR = Loan Amount ÷ Purchase Price
If LVR > 80%:
    If LVR ≤ 85%: LMI Rate = 1.5%
    Else If LVR ≤ 90%: LMI Rate = 2.5%
    Else If LVR ≤ 95%: LMI Rate = 3.5%
    Else: LMI Rate = 4.5%
LMI = Loan Amount × LMI Rate
```

### Total Costs
```
Total Additional Costs = Stamp Duty + Legal Fees + Inspection Fees + LMI + Bank Fees + Other Costs
Total Cost = Purchase Price + Total Additional Costs
Cash Required = Total Cost - Loan Amount
```

---

## Property Selling Cost Calculator

### Agent Commission
```
Commission = Sale Price × Commission Rate
```

### Capital Gains Tax
```
Capital Gain = Sale Price - Purchase Price - Costs
CGT = Capital Gain × CGT Rate
```

### Net Proceeds
```
Net Proceeds = Sale Price - Total Selling Costs
```

---

## Credit Card Calculator

### Minimum Payment
```
Minimum Payment = Balance × Minimum Payment Rate
```

### Interest Charged
```
Daily Interest = Balance × Daily Rate
Monthly Interest = Sum of daily interest for the month
```

### Payoff Time
```
Months to Payoff = Calculate iterative payment schedule
```

---

## Reverse Mortgage Calculator

### Principal Limit
```
Principal Limit = Property Value × Principal Limit Factor
```

### Available Funds
```
Available Funds = Principal Limit - Existing Mortgage
```

### Payment Options
```
Lump Sum = Available Funds
Line of Credit = Available Funds
Monthly Payment = Available Funds ÷ Payment Term
```

---

## Income Annualisation Calculator

### Annual Income Conversion
```
Annual Income = Current Income × Conversion Factor
```

### Conversion Factors
```
Weekly to Annual: × 52
Fortnightly to Annual: × 26
Monthly to Annual: × 12
Quarterly to Annual: × 4
```

### Additional Income Sources
```
Total Annual Income = Primary Income + Additional Income Sources
```

---

## Income Gross Up Calculator

### Net to Gross Conversion
```
Gross Income = Net Income + Tax + Medicare Levy + HELP Repayment
```

### Tax Calculation
```
Tax = Calculate using progressive tax brackets
Medicare Levy = Gross Income × 0.02
HELP Repayment = Gross Income × Repayment Rate (if applicable)
```

---

## Savings Goal Calculator

### Time to Reach Goal
```
Target Amount = Current Savings + (Monthly Contribution × Months) + Interest
Solve for Months using compound interest formula
```

### Required Monthly Contribution
```
Monthly Contribution = (Target Amount - Current Savings) ÷ ((1 + r)^n - 1) ÷ r
```
Where:
- r = Monthly interest rate
- n = Number of months

---

## Savings Goal Deposit Calculator

### Required Deposit Amount
```
Required Deposit = (Target Amount - Current Savings) ÷ ((1 + r)^n - 1) ÷ r
```

### Regular Contribution Formula
```
Monthly Contribution = Required Deposit ÷ Number of Months
```

---

## Fortnightly Repayment Calculator

### Fortnightly Payment
```
Fortnightly Payment = Monthly Payment × 12 ÷ 26
```

### Interest Savings
```
Interest Saved = Original Total Interest - New Total Interest
```

### Time Saved
```
Time Saved = Original Term - New Term
```

---

## Mortgage Switching Calculator

### Break-even Analysis
```
Switching Cost = New Loan Fees + Discharge Fees + Legal Costs
Monthly Savings = Current Payment - New Payment
Break-even Months = Switching Cost ÷ Monthly Savings
```

### Net Benefit
```
Net Benefit = (Monthly Savings × Remaining Term) - Switching Cost
```

---

## Budget Planner

### Income Allocation
```
Total Income = Primary Income + Secondary Income + Other Income
```

### Expense Categories
```
Housing = Rent/Mortgage + Utilities + Insurance
Transport = Fuel + Public Transport + Maintenance
Food = Groceries + Dining Out
Entertainment = Recreation + Subscriptions
Savings = Emergency Fund + Investment Contributions
```

### Budget Balance
```
Net Income = Total Income - Total Expenses
Surplus/Deficit = Net Income - Savings Goals
```

---

## Additional Financial Formulas

### Amortization Schedule
```
Principal Payment = Monthly Payment - Interest Payment
Remaining Balance = Previous Balance - Principal Payment
```

### Effective Interest Rate
```
Effective Rate = ((1 + Nominal Rate ÷ Compounding Periods)^Compounding Periods - 1) × 100
```

### Present Value
```
Present Value = Future Value ÷ (1 + Rate)^Time
```

### Future Value
```
Future Value = Present Value × (1 + Rate)^Time
```

### Debt-to-Income Ratio
```
DTI Ratio = (Total Monthly Debt Payments ÷ Gross Monthly Income) × 100
```

### Loan-to-Value Ratio
```
LVR = (Loan Amount ÷ Property Value) × 100
```

---

## Australian-Specific Considerations

### First Home Buyer Benefits
- Stamp duty exemptions up to $800,000 (NSW)
- First Home Owner Grant
- First Home Super Saver Scheme

### Investment Property Tax
- Negative gearing benefits
- Capital gains tax discounts
- Depreciation deductions

### Superannuation
- Employer contributions (10.5% from 2024)
- Personal contributions
- Government co-contributions

### Medicare Levy Surcharge
```
Surcharge = Taxable Income × Surcharge Rate (if no private health insurance)
```

---

*Note: All formulas are designed for Australian financial conditions and regulations. Tax rates, thresholds, and regulations may change annually. Always consult with a qualified financial advisor for current rates and personalized advice.* 