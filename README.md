# Bug Reporting and Defect Tracking

## Overview
This project contains structured bug reports created during QA testing. It demonstrates the ability to identify defects, document reproducible steps, assign priority levels, and clearly communicate expected versus actual results.

The defects were identified across key application workflows including shopping, checkout, and navigation.

---

## Objective
- Identify and document software defects clearly
- Provide reproducible steps for developers to investigate issues
- Assign priority based on impact and severity
- Ensure clear communication of expected vs actual system behavior

---

## Scope
- Functional defect identification
- UI and navigation issues
- Checkout and payment workflow validation
- Data consistency validation (cart totals, pricing, etc.)

---

## Testing Environment
- Operating System: Windows 10  
- Browser: Google Chrome Version 128.0.6613.138 (64-bit)

---

## Defect Coverage
- Shopping cart calculation inconsistencies
- Checkout validation issues (e.g., missing payment method)
- Button and navigation failures
- UI behavior inconsistencies across pages
- Data mismatch between pages (cart vs payment totals)

---

## Sample Bug Reports

| Bug ID | Title | Priority | Status | Summary |
|--------|------|----------|--------|---------|
| BUG_01 | Total price and product count displayed incorrectly after page update | Critical | New | Cart values do not match expected totals after refresh |
| BUG_02 | User can place order without selecting payment method | High | New | Checkout allows submission without required validation |
| BUG_03 | "Book a Table" button does not function on Shop page | High | New | Button does not trigger expected behavior |
| BUG_04 | Cart subtotal and total mismatch on Payment Method page | Critical | New | Totals differ between shopping cart and checkout |

---

## Bug Report Structure
Each defect includes:
- Bug title and description
- Priority and status
- Environment details
- Preconditions
- Steps to reproduce
- Expected results
- Actual results

---

## Tools Used
- Manual testing  
- Excel (defect tracking and documentation)

---

## Key Findings
- Multiple defects were identified in core user workflows
- Checkout process contained validation gaps
- Data inconsistencies were observed between system pages
- Several UI elements did not behave as expected

---

## Files
- bug_reports.xlsx  

This file contains multiple tabs representing different testing areas, including:
- Checkout and payment defects  
- Navigation and UI-related issues  

---

## Notes
This project demonstrates real-world QA practices, including defect identification, structured bug reporting, prioritization, and clear communication with development teams.# bug-reporting-and-defect-tracing
Structured bug reporting project demonstrating defect tracking, prioritization, and reproducible issue documentation. Color formatting in screenshots (e.g., highlighting critical defects and failure scenarios) was added for visual clarity and to emphasize key findings. The test cases and results in the source file accurately reflect the documented outcomes.
