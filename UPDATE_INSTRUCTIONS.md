# Calculator Update Instructions

## What We've Accomplished

I have successfully updated the following calculator files by removing the "Next Steps" section and replacing it with the new home loan section:

✅ **Updated Files:**
- `compound_interest_calculator.html`
- `loan_repayment_calculator.html` 
- `savings_calculator.html`
- `income_tax_calculator.html`
- `home_loan_offset_calculator.html`

## What Still Needs to Be Done

The following calculator files still need to be updated:

- `extra_repayment_calculator.html`
- `lump_sum_repayment_calculator.html`
- `property_buying_cost_calculator.html`
- `property_selling_cost_calculator.html`
- `split_loan_calculator.html`
- `reverse_mortgage_calculator.html`
- `savings_goal_calculator.html`
- `savings_goal_deposit_calculator.html`
- `budget_planner.html`
- `credit_card_calculator.html`
- `fortnightly_repayment_calculator.html`
- `how_long_to_repay_calculator.html`
- `income_annualisation_calculator.html`
- `income_gross_up_calculator.html`
- `leasing_calculator.html`
- `loan_comparison_calculator.html`
- `mortgage_switching_calculator.html`

## How to Update Each File

### Step 1: Find the "Next Steps" Section
Look for a section that looks like this:
```html
<div style="margin-top: 30px; padding: 20px; background: #f8f9fa; border-radius: 8px;">
    <h3 style="margin-bottom: 15px; color: #2c3e50;">Next Steps</h3>
    <p style="margin-bottom: 15px;">
        <strong>Thank you for your enquiry!</strong> One of our [specialist type] will contact you within
        24 hours to discuss your [topic].
    </p>
    <p>
        <strong>What happens next:</strong>
    <ul style="padding-left: 20px; margin-top: 10px;">
        <li>[List item 1]</li>
        <li>[List item 2]</li>
        <li>[List item 3]</li>
        <li>[List item 4]</li>
    </ul>
    </p>
</div>
```

### Step 2: Replace with New Home Loan Section
Replace the entire "Next Steps" section with this new section:
```html
<div style="margin-top: 30px; padding: 20px; background: #f8f9fa; border-radius: 8px;">
    <h3 style="margin-bottom: 15px; color: #2c3e50; font-size: 24px; font-weight: 600;">Are home loans making your head spin?</h3>
    <p style="margin-bottom: 20px; color: #666; font-size: 16px; line-height: 1.5;">
        An Aussie Broker will take over the research and guide you in choosing the right home loan
    </p>
    <div style="display: flex; gap: 15px; flex-wrap: wrap;">
        <button type="button" style="background: #8e44ad; color: white; border: none; padding: 12px 24px; border-radius: 6px; font-size: 16px; font-weight: 500; cursor: pointer; transition: background-color 0.3s;" onmouseover="this.style.background='#7d3c98'" onmouseout="this.style.background='#8e44ad'">
            I want to refinance
        </button>
        <button type="button" style="background: #8e44ad; color: white; border: none; padding: 12px 24px; border-radius: 6px; font-size: 16px; font-weight: 500; cursor: pointer; transition: background-color 0.3s;" onmouseover="this.style.background='#7d3c98'" onmouseout="this.style.background='#8e44ad'">
            I want to buy a home
        </button>
    </div>
</div>
```

## What the New Section Looks Like

The new section features:
- **Headline**: "Are home loans making your head spin?" in large, bold text
- **Description**: "An Aussie Broker will take over the research and guide you in choosing the right home loan"
- **Two Purple Buttons**: 
  - "I want to refinance"
  - "I want to buy a home"
- **Styling**: Light gray background, purple buttons with hover effects

## Quick Copy-Paste Method

1. Open any of the already updated files (like `compound_interest_calculator.html`)
2. Copy the new home loan section (lines around 608-625)
3. Open a file that needs updating
4. Find and delete the "Next Steps" section
5. Paste the new section in the same location (before the button group)

## Verification

After updating each file, verify that:
- The old "Next Steps" section is completely removed
- The new home loan section appears in the same location
- The buttons are styled correctly with purple background
- The text matches exactly: "Are home loans making your head spin?"

## Files to Reference

Use these updated files as templates:
- `compound_interest_calculator.html` (lines 608-625)
- `loan_repayment_calculator.html` (lines 603-625)
- `savings_calculator.html` (lines 574-596)
- `income_tax_calculator.html` (lines 513-535)
- `home_loan_offset_calculator.html` (lines 566-588)
