# Human Underwriter vs. AI: Why timing errors matter more than model complexity

By Art Akopian, Founder and CEO of Banrox

A 4-page visual brief by Art Akopian on hybrid credit underwriting, where a machine learning risk model works alongside a human underwriter. Using a fictional case, it shows how a paycheck that clears one day after month end can look like a 50% income drop to a model, and why earned income and spendable cash must be kept on separate dates.

PDF: https://banroxart.github.io/assets/files/Human-Underwriter-vs-AI.pdf

## Questions this brief answers

### Why can an AI credit model misread a borrower's income?

If a paycheck clears one calendar day after month end, monthly deposit totals can show a large drop even when monthly earnings did not change. A human underwriter can match the deposit to the pay stub and see the timing.

### Does fixing the income fact make the loan safe?

Not always. The brief shows a fictional case where the borrower's June 30 checking balance was $160 against a $300 payment, a $140 shortfall, even though June earnings were intact.

## Full text of the pages

### Page 1

DUAL INTELLIGENCE EDITORIAL FICTIONAL CASE Human Underwriter vs. AI Did June’s pay fall by half, or did the money arrive late? HUMAN JUDGMENT AI RISK MODEL The underwriter traces a July 1 deposit to June’s pay stub. Net pay held at $4,800 for the month. $300 PAYMENT DUE June payroll deposits fell 50%. The model flags the drop but can’t tell which pay period the check covers. $160 JUNE 30 BALANCE $140 SHORTFALL The lender rules out a month-end payment. The $2,400 paycheck arrived one day after the proposed due date. By Art Akopian linkedin.com/in/art-akopian-4b7b9b287

### Page 2

DUAL INTELLIGENCE EDITORIAL THE APPLICATION The missing paycheck Maya earned $4,800 in June. Her bank recorded $2,400 in payroll deposits. Both figures are right. It’s August. Maya applies for a loan with a $300 monthly payment. The lender tests how a month-end debit would have fit her budget. Her payroll deposits totaled $4,800 in May, $2,400 in June and $7,200 in July. Did her earnings really swing that far? The lender uses a machine learning model trained on past borrowers’ repayment records. It estimates the risk of default from patterns in credit and bank data. In Maya’s file, the drop in deposits raises the estimate. An underwriter asks for the pay stub that goes with the $2,400 deposit on July 1. The reference number and amount match her June 30 pay stub. I would keep both dates. June 30 is when Maya was due to be paid. July 1 is when she could spend the money. Backdate the deposit by a day and a $140 shortfall vanishes on paper. Would a later payment work? Try July 2. After rent, Maya would have $660 available. The $300 payment would clear. Her car payment would take the account $90 below zero the next day. DATE ACTIVITY CHANGE ACTUAL BALANCE WITH JULY 2 DEBIT June 30 Closing balance : $160 $160 July 1 Payroll deposit +$2,400 $2,560 $2,560 July 2 Rent −$1,900 $660 $360 July 3 Car payment −$450 $210 −$90 Fictional checking account. The replay changes only the loan payment. No overdraft actually occurred. The arithmetic is simple. The choice of rule belongs to the lender. This one requires the balance to stay at or above zero until the next payday. I’d ask Maya whether she has other funds to cover the gap. On this record, I’d rule out both dates and keep her verified income at $4,800. Human Underwriter vs. AI Art Akopian 02 / 04

### Page 3

DUAL INTELLIGENCE EDITORIAL MODEL RESEARCH Who gets a yes? At a 5% risk cutoff, switching models raised approvals overall and cut them among future defaulters. Adding cash flow raised both rates. FinRegLab’s July 2025 study used consumer accounts opened in 2018 and 2019. Researchers set aside 107,789 observations to check predictions against first-year defaults. They then simulated approvals using the same risk cutoff for each model. SIMULATED APPROVALS Model and inputs Logistic regression Credit bureau data Machine learning Credit bureau data Machine learning Credit bureau data + cash flow 5% PREDICTED DEFAULT CUTOFF All borrowers Eventual defaulters 74.88% 22.03% 76.00% 18.88% 76.49% 19.22% The last model would approve 76.49% of all borrowers and 19.22% of those who later defaulted. Each column uses a different denominator. Neither reports the default rate on approved loans. First, hold the data constant. Switching from logistic regression to machine learning raised overall approvals by 1.12 percentage points. Among people who later defaulted, the share approved fell by 3.15 points. Next, give the machine learning model cash flow data. Overall approvals rose another 0.49 points. This time, the share of future defaulters approved also rose, by 0.34 points. Comparing only the first and last rows would hide that trade-off. Who is missing from the test? The study compared statistical models with one another. It tells us little about how an experienced human would have done. Everyone in the sample opened a credit account, so the researchers could not observe repayment by people who were turned down everywhere. FinRegLab, Advancing the Credit Ecosystem (July 2025), Tables 3.2 and 4.6 Human Underwriter vs. AI Art Akopian 03 / 04

### Page 4

DUAL INTELLIGENCE EDITORIAL HUMAN JUDGMENT What did the person add? I would ask the reviewer to name the fact that changed the decision. Then I would ask what the bank pays that reviewer to do. TRADE CREDIT / 2020 SMALL BUSINESS / 2018 Room to disagree A reason to say yes In a randomized trial, Anna Costello, Andrea Down and Mihir Mehta gave half the participating trade creditors a slider to adjust the limits a model recommended for business customers. Some customers got more credit and others less. Total lending held steady. Sumit Agarwal and Itzhak Ben-David studied a U.S. bank that asked some small-business loan officers to find new customers. Bonuses depended mainly on loan volume. The bank assigned officers to the pilot based on which human resources system they used. The gap between actual and recommended lending grew 18% more for those with the slider than for those without. On average, lenders with the slider saw a larger drop in subsequent portfolio risk. But where suppliers competed for a customer, they took on more risk. The study found a 31% increase in new loans and a 24% relative rise in the default rate. Researchers found that officers gave less weight to unfavorable details that were hard to put into a score. A reviewer can know more about a borrower and still have a reason to overlook it. Costello, Down & Mehta, Machine + Man Agarwal & Ben-David, Loan Prospecting The reason Maya deserves A correction fixes a fact in the file. An override sets aside a recommendation. I would record them separately, keep the original risk estimate and check whether different reviewers reach the same decision on similar evidence. U.S. Regulation B generally requires a consumer credit denial notice to give specific reasons or explain how to get them. When people and models share a decision, the reasons must come from the step that caused the denial. Blaming a pay cut would repeat the error the reviewer fixed. “Your account had $160 on June 30 and $210 after rent and your car payment. Neither covered the proposed $300 payment.” Regulation B, 12 CFR § 1002.9(a)(2) and (b)(2), official interpretation 9(b)(2)-7 Human Underwriter vs. AI Art Akopian 04 / 04

## About the author

Art Akopian is the Founder and CEO of Banrox, a financial technology company building consumer financial intelligence and data infrastructure. He writes about consumer credit, underwriting, banking innovation, and financial infrastructure.
