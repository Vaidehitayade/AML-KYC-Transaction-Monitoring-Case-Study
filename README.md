# AML / KYC Transaction Monitoring – Case Study

## Project Goal
I analyzed a dataset of international money transfers to find possible money laundering risks.  
The goal was to show how a financial institution can spot risky transactions using data and dashboards.

## Data & Dashboard
- **10,000 transactions** with a total value of **$25.02B** (average $2.5M per transaction).
- **70%** of transactions came from Illegal sources, **30%** from Legal sources.
- Only **20%** of transactions were reported to authorities.
- **Dashboard pages:** Key KPIs, Fraud Detection (routes, shell companies), and Transaction Details.

## Key Findings
- Top money routes were **China → USA ($338M)**, **Switzerland → USA ($299M)**, **Singapore → Switzerland ($295M)**,  
  **South Africa → Russia ($289M)**, **UK → South Africa ($289M)**, **India → China ($287M)**,  
  **UAE → Russia ($286M)**, **UAE → USA ($286M)**.
- The biggest source countries were **China, South Africa, UK, Brazil, Singapore, Russia, and Switzerland**.
- About **89%** of transactions involved shell companies. Shell activity was higher in 2013.
- Even though most transactions were Illegal, only 1 in 5 were reported to authorities.
- Transactions often peaked around **midnight, 9 AM, and 3 PM**.

## Red Flags
- Large, cross-border transfers going through high-risk countries.
- Use of shell companies to hide ownership.
- Illegal funds linked with property/crypto and offshore accounts.

## Recommendations
- Add stronger checks on the top risky routes.
- Flag all high-value transactions with shell company involvement.
- Improve reporting to authorities – check why 80% of Illegal cases were not reported.
- Watch for unusual transaction spikes at specific hours.
- Apply risk ratings for countries on FATF or EU lists.

## Conclusion
This dashboard helps detect where suspicious money is moving, how it is being hidden, and what steps are missing.  
By acting on these insights, banks can reduce missed cases, improve reports to regulators, and protect themselves from compliance risks.
