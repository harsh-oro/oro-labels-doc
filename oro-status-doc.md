# Loan Status and Labels System

## 1. Introduction

The **Loan Status and Labels System** manages loan lifecycle tracking and display labels for **Gold Loans (GL)** and **Support / Personal Loans (SL / PL)**.

---

## 2. System Components

* **Loan Status**: Database status values tracking loan progress
* **Labels**: Display values shown to users and derived from the loan status
* **Parent Label**: Overall loan labels
* **GL Label**: Gold Loan–specific labels
* **SL / PL Label**: Support Loan / Partner Loan–specific labels

---

## 3. Loan Status, Labels, and Definitions

### 3.1 Gold Loan (GL) Status, Labels, and Description

| GL LABEL                 | GL STATUS                      | DESCRIPTION                                               |
| ------------------------ | ------------------------------ | --------------------------------------------------------- |
| PENDING_GL_APPROVAL      | PENDING_OROCORP_APPROVAL       | Loan application submitted, awaiting internal approval    |
| GL_APPROVED              | OROCORP_APPROVED               | Loan approved internally, processing continues            |
| PENDING_GL_FUND_TRANSFER | PENDING_FUND_TRANSFER          | Loan approved, awaiting fund transfer initiation          |
| GL_DISBURSED             | LOAN_AMOUNT_TRANSFERRED        | Funds transferred to customer account                     |
| BLC_VERIFIED             | BLC_VERIFIED                   | Checker verification completed                            |
| GL_ACTIVE                | GOLD_STORED                    | Gold collateral stored at partner branch (loan is active) |
| GL_ACTIVE                | LOAN_ACCOUNT_CLOSURE_INITIATED | Account closure process initiated (loan still active)     |
| GL_REJECTED              | OROCORP_REJECTED               | Loan application rejected by internal team                |
| GL_CLOSED                | LOAN_CLOSED                    | Loan fully closed and settled                             |
| GL_RENEWED               | LOAN_RENEWED                   | Loan renewed to a new loan                                |
| GL_AUCTIONED             | LOAN_AUCTIONED                 | Gold collateral auctioned due to default                  |
| PRIVATE_SALE_DONE        | PRIVATE_SALES                  | Gold sold through private sale                            |

---

### 3.2 Support Loan / Personal Loan (SL / PL) Status, Labels, and Description

| PL LABEL                   | SL STATUS                | DESCRIPTION                                                                     |
| -------------------------- | ------------------------ | ------------------------------------------------------------------------------- |
| PL_TRIGGERED               | LOAN_INITIATED           | Support loan application initiated                                              |
| PL_INITIATED               | LOAN_INITIATED           | Support loan application initiated                                              |
| PENDING_PL_APPROVAL        | PENDING_OROCORP_APPROVAL | Support loan awaiting internal approval                                         |
| PL_LENDER_APPROVAL_PENDING | OROCORP_APPROVED         | Support loan approved internally, lender approval pending                       |
| PENDING_PL_FUND_TRANSFER   | PENDING_FUND_TRANSFER    | Support loan approved, awaiting fund transfer                                   |
| PL_DISBURSED               | FUND_TRANSFER            | Funds transferred (support loan is active)                                      |
| PL_ACTIVE                  | FUND_TRANSFER            | Support loan is active and disbursed                                            |
| PL_APPROVED                | LOAN_APPROVED            | Support loan fully approved                                                     |
| PL_REJECTED                | LOAN_REJECTED            | Support loan application rejected                                               |
| PL_CLOSED                  | LOAN_CLOSED              | Support loan closed                                                             |
| PL_RENEWED                 | LOAN_RENEWED             | Support loan renewed                                                            |
| PL_AUCTIONED               | LOAN_AUCTIONED           | Support loan auctioned                                                          |
| PL_EXCESS_PENDING          | PL_EXCESS_PENDING        | In case of renewal when support loan has excess and it is yet to be transferred |

---

### 3.3 Parent Loan Status, Labels, and Description

| PARENT LABEL                    | GL LABEL                                                                         | PL LABEL                                                          | DESCRIPTION                                       |
| ------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------- |
| GL_IN_PROGRESS                  | GL_IN_PROGRESS / PENDING_GL_APPROVAL / GL_APPROVED / BLC_VERIFIED / GL_DISBURSED | -                                                                 | Gold Loan is in progress (no Support Loan exists) |
| GL_ACTIVE                       | GL_ACTIVE                                                                        | -                                                                 | Gold Loan is active (no Support Loan)             |
| GL_REJECTED                     | GL_REJECTED                                                                      | -                                                                 | Gold Loan application rejected                    |
| GL_CLOSED                       | GL_CLOSED                                                                        | -                                                                 | Gold Loan closed                                  |
| GL_RENEWED                      | GL_RENEWED                                                                       | -                                                                 | Gold Loan renewed                                 |
| GL_AUCTIONED                    | GL_AUCTIONED                                                                     | -                                                                 | Gold Loan auctioned                               |
| GL_AND_PL_IN_PROGRESS           | GL_IN_PROGRESS                                                                   | PENDING_PL_APPROVAL / PL_LENDER_APPROVAL_PENDING                  | Both Gold Loan and Support Loan are in progress   |
| GL_AND_PL_ACTIVE                | GL_ACTIVE                                                                        | PL_ACTIVE                                                         | Both Gold Loan and Support Loan are active        |
| GL_AND_PL_CLOSED                | GL_CLOSED                                                                        | PL_CLOSED                                                         | Both Gold Loan and Support Loan are closed        |
| GL_AND_PL_RENEWED               | GL_RENEWED                                                                       | PL_RENEWED                                                        | Both Gold Loan and Support Loan are renewed       |
| GL_AND_PL_REJECTED              | GL_REJECTED                                                                      | PL_REJECTED                                                       | Both Gold Loan and Support Loan are rejected      |
| GL_AND_PL_AUCTIONED             | GL_AUCTIONED                                                                     | PL_AUCTIONED                                                      | Both Gold Loan and Support Loan are auctioned     |
| GL_ACTIVE_PL_IN_PROGRESS        | GL_ACTIVE                                                                        | PL_IN_PROGRESS / PENDING_PL_APPROVAL / PL_LENDER_APPROVAL_PENDING | Gold Loan active, Support Loan in progress        |
| GL_IN_PROGRESS_AND_PL_ACTIVE    | GL_IN_PROGRESS                                                                   | PL_ACTIVE                                                         | Gold Loan in progress, Support Loan active        |
| GL_IN_PROGRESS_AND_PL_INITIATED | GL_IN_PROGRESS                                                                   | PL_INITIATED                                                      | Gold Loan in progress, Support Loan initiated     |
| GL_AUCTIONED_PL_PENDING         | GL_AUCTIONED                                                                     | PL_IN_PROGRESS / PENDING_PL_APPROVAL                              | Gold Loan auctioned, Support Loan pending         |
| RENEWAL_INITIATED               | GL_ACTIVE                                                                        | PL_ACTIVE (if exists)                                             | Old loan during renewal process                   |
| PRIVATE_SALE_DONE               | PRIVATE_SALE_DONE                                                                | PRIVATE_SALE_DONE / PL_CLOSED                                     | Gold sold through private sale                    |
| LOAN_REJECTED                   | LOAN_REJECTED                                                                    | null                                                              | Generic loan rejection status                     |

---

## 4. BRL Loan Status / Labels and Description

> For **BRL loans**, loan statuses themselves are shown as labels.

| LOAN STATUS / LABEL      | DESCRIPTION                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| PENDING_OROCORP_APPROVAL | Initial status when a BRL loan is created after customer confirms bank account and plan. Awaiting Orocorp approval. |
| OROCORP_APPROVED         | Admin/Ops approved the BRL loan. Ready for e-sign initiation.                                                       |
| PENDING_FUND_TRANSFER    | E-sign completed. Loan ready for fund disbursement.                                                                 |
| PENDING_PAYMENT_PROOF    | Fund transfer initiated. Awaiting payment proof upload.                                                             |
| APPROVE_PAYMENT_PROOF    | Payment proof uploaded and pending admin approval.                                                                  |
| LOAN_CLOSED              | Terminal status. Payment proof approved and process completed.                                                      |
| OROCORP_REJECTED         | Terminal status. BRL loan rejected by ops team.                                                                     |
| EXCESS_PENDING           | Excess amount pending refund to customer.                                                                           |
| SHORTFALL_PENDING        | Shortfall amount pending payment from customer.                                                                     |
