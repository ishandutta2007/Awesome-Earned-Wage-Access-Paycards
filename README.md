# Awesome-Earned-Wage-Access-Paycards

# Top Earned Wage Access & Paycards Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on On-Demand Pay (EWA), Earned Wage Calculation Engines, Virtual & Physical Paycard Issuing, Double-Entry Ledgering & Instant Disbursement Rails*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Earned Wage Access (EWA) & Paycards**. These systems enable employees and gig workers to access accrued wages prior to scheduled payday cycles—combining real-time time-and-attendance accrual engines, double-entry financial ledgers, virtual/physical debit paycard issuing, instant push-to-card/ACH/UPI disbursements, and automated payroll deduction reconciliation.

**Examples** include Paycom Pay, DailyPay, Payactiv, Branch, Rain, Clair, Even (One@Work), Instant Financial, EarnIn, and Wisely by ADP (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput double-entry payment ledgers (TigerBeetle, Formance, Blnk), open-source payroll & time-attendance accrual engines (ERPNext HR, Horilla, Kimai), card-issuing & payment switches (Apache Fineract, Hyperswitch, Mojaloop), and ACH/ISO 20022 disbursement rails — ideal for fintech engineers, HR/payroll architects, embedded finance builders, and neobank developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Paycom Pay & Beti](https://paycom.com)**  
  Unified payroll and payment platform offering employee-guided payroll verification, direct deposit disbursement, and instant paycard funding integrated with time and attendance.

- **[DailyPay](https://dailypay.com)**  
  Enterprise on-demand pay platform connecting directly to employer timekeeping and payroll systems so workers can transfer accrued earnings immediately to any bank account or debit card.

- **[Payactiv](https://payactiv.com)**  
  Financial wellness and Earned Wage Access platform providing instant wage transfers, Visa payroll cards, bill pay, and automated payroll settlement for hourly and salaried workforces.

- **[Branch](https://branchapp.com)**  
  Workforce payments platform offering free instant earned wage payouts, digital wallets, physical/virtual Mastercard paycards, and automated tip disbursements.

- **[Rain](https://rainus.com)**  
  Employer-integrated Earned Wage Access SaaS integrating with major HRIS/timekeeping systems to calculate real-time net accrued wages and disburse funds instantaneously.

- **[Clair](https://getclair.com)**  
  Embedded Earned Wage Access API and digital banking platform enabling payroll, HR, and shift-scheduling apps to offer instant wage advances and Mastercard debit cards.

- **[One@Work (formerly Even)](https://one.app)**  
  Employer-sponsored financial wellness and on-demand pay platform offering real-time net earnings visibility, Instapay advances, and automated savings budgeting.

- **[Instant Financial](https://instant.co)**  
  Earned Wage Access and digital paycard solution tailored for hospitality, retail, and gig enterprises to deliver fee-free daily pay and tips after every shift.

- **[EarnIn](https://earnin.com)**  
  Direct-to-consumer and employer-integrated mobile EWA platform allowing workers to cash out earned hours prior to payday with real-time bank balance alerts.

- **[Wisely by ADP](https://mywisely.com)**  
  Digital paycard and financial management platform integrated with ADP payroll providing early direct deposit, reloadable Visa/Mastercard paycards, and mobile banking features.

## Open-Source GitHub Projects

- **[TigerBeetle](https://github.com)**  
  Mission-critical, distributed financial accounting database engineered in Zig for ultra-high-throughput, strictly serializable double-entry debit/credit transfers, accrued wage holds, and paycard balances.

- **[Formance Ledger (Numary)](https://github.com)**  
  Programmable, open-source double-entry financial ledger and payment orchestration engine written in Go for tracking multi-currency wallets, earned wage accruals, and payroll clawback settlements.

- **[Blnk](https://github.com)**  
  Open-source financial ledger backend built in Go providing double-entry accounting, escrow/holding balances, automated bank reconciliation, and webhook notifications for fintech apps.

- **[Apache Fineract](https://github.com)**  
  Enterprise-grade open-source core banking platform supporting deposit accounts, reloadable wallet/card accounts, automated batch disbursements, and double-entry general ledgering.

- **[Midaz (Lerian Studio)](https://github.com)**  
  Cloud-native, open-source multi-asset financial ledger engineered in Go and Rust for high-concurrency wallet clearing, multi-entity accounting, and real-time balance tracking.

- **[Hyperswitch (Juspay)](https://github.com)**  
  Fast, modular open-source payments switch written in Rust providing unified payout APIs, push-to-card/instant bank routing, and multi-processor reconciliation.

- **[Mojaloop](https://github.com)**  
  Open-source real-time interoperable payment switch designed for instant push-payment clearing, settlement, and mobile wallet disbursements across financial institutions.

- **[ERPNext (Frappe HR & Payroll)](https://github.com)**  
  Complete open-source HR, Time Attendance, and Payroll suite featuring shift check-ins, prorated salary structures, loan/advance deductions, and automated payroll reconciliation.

- **[Horilla HRMS & Payroll](https://github.com)**  
  Modern open-source Human Resource Management and Payroll system built on Python/Django offering biometric/shift attendance tracking, wage accrual calculations, and payslip generation.

- **[Kimai](https://github.com)**  
  Open-source web-based time-tracking platform with REST APIs and webhooks for streaming real-time worked hours and hourly wage accruals into downstream EWA calculation engines.

- **[Traccar / Attendize / TimeTrex Community Edition](https://github.com)**  
  Open-source workforce time-and-attendance and shift-scheduling tools providing raw punch-in/punch-out telemetry needed to compute real-time earned wages.

- **[Moov `ach` (NACHA File Generator & Parser)](https://github.com)**  
  Industry-standard open-source Go library, CLI, and HTTP server for generating, validating, and batching Same-Day and Next-Day US NACHA ACH direct deposit and debit settlement files.

- **[Moov `iso20022` & `fednow`](https://github.com)**  
  Comprehensive open-source financial messaging libraries in Go for constructing ISO 20022 (`pain.001`, `pacs.008`) and real-time instant bank transfer payloads.

- **[Prowide ISO 20022](https://github.com)**  
  Open-source Java framework for parsing, building, and validating ISO 20022 MX instant payment and account statement reconciliation messages.

- **[Payroll Engine (`payroll-engine`)](https://github.com)**  
  Extensible, open-source payroll calculation engine built in C#/.NET supporting country-agnostic wage rules, tax/garnishment estimations, and auditable payrun history.

- **[Kill Bill](https://github.com)**  
  Battle-tested open-source billing, subscription, and payments platform supporting automated payment runs, account credits, and plugin-based card/bank processor connectors.

- **[Temporal](https://github.com)**  
  Durable execution workflow engine widely used in fintech to guarantee idempotent, exactly-once instant wage disbursements and multi-day payroll deduction sagas.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF declarative policy-as-code engine used to enforce dynamic EWA risk guardrails (e.g., max 50% accrued net-wage cap, minimum tenure, cooling-off periods, and fraud velocity limits).

- **[Vault / OpenBao](https://github.com)**  
  Open-source secrets management and encryption engine used to tokenize sensitive PAN paycard numbers, CVVs, bank routing details, and processor HSM keys.

- **[Metabase](https://github.com)**  
  User-friendly open-source BI and analytics workspace enabling finance and risk teams to audit EWA utilization rates, advance settlement ratios, and ledger discrepancies.

### Additional Strong Open-Source Options

- **[jPOS](https://github.com)** — Industry-standard open-source ISO 8583 financial transaction processing framework in Java for building card authorization switches and paycard processors.
- **[Mifos X (OpenMF)](https://github.com)** — Open-source digital financial services web application built on Apache Fineract for managing worker savings accounts, micro-advances, and card wallets.
- **[hledger & Beancount](https://github.com)** — Plain-text double-entry accounting tools ideal for prototyping and auditing EWA advance-to-payroll settlement journal entries.
- **[n8n](https://github.com)** — Self-hostable workflow automation platform for syncing shift completion webhooks from timekeeping apps into ledger accrual engines.
- **[Ory Hydra & Kratos](https://github.com)** — Open-source identity, OAuth2, and MFA infrastructure for securing worker mobile wallets and paycard portals.
