# Vol 11 — ERPNext Implementation

## Kya hai

ERPNext ko aik business ke liye poora setup karna: company structure, modules (Selling, Buying, Stock, Manufacturing, Accounts, HR, CRM), workflows, permissions, reports, print formats, aur data migration. Sirf install karna nahi — business ka tareeqa-e-kaar ERPNext me dhalna hai. Ye hub ki HERO skill hai, aur tumhari pehchan hai.

Proof: NexTash me 4+ saal full-stack developer aur ERP specialist — ERP development aur deployments lead kiye hain. Apna fmc app (Food Manufacturing for ERPNext) GitHub pe 19 stars ke sath live hai, aur frappe-sensei 79-rule code-review tool hai jo tumhari code quality ka saboot hai.

## Demand kyun hai

Har chhoti-bari company ko ERP chahiye, lekin implementation karne wale kam hain. Upwork pe ERPNext ke long, hourly, implementation-grade jobs steady aate hain — Nov 2026 ki aik posting: US distributor, ERPNext v16 migration, $18-25/hr, 30+ hrs/week, 3-6 months, paid pilot pehle. Frappe Forum pe bhi roz hiring posts aati hain. Jo developer sirf install karta hai, wo $5 wali race me hai; jo implementation karta hai, wo premium leta hai.

## Kya kaam milta hai

- Nayi implementation: company setup, Chart of Accounts, items, customers, suppliers, opening balances
- Migration: Tally, QuickBooks, legacy ERP ya Excel se data migration (v14 → v15 → v16 upgrades samet)
- Custom apps: DocType, workflow, report, print format, dashboard — zero core changes (upgrade-safe)
- Manufacturing: BOM, Work Orders, batch traceability, expiry, costing — fmc is ka proof hai
- Integrations: Shopify, payment gateway, WhatsApp, biometric/ZKTeco, REST API
- Support retainers: monthly support, improvements, training

## Kya chahiye

- Frappe Framework: DocTypes, Server Scripts, Client Scripts, whitelisted methods, background jobs, hooks
- Python, JavaScript, MariaDB, bench, Git — aur v15/v16 ke breaking changes ka ilm
- ERPNext modules ki gehraai: Stock, Manufacturing, Accounts, HRMS, CRM — aik module deep, baaki working knowledge
- Business samajh: accounting basics (debit/credit, COA), inventory (valuation, batches), manufacturing flow
- frappe-sensei jaisa tool apne code pe chalao — client ko quality ka saboot dikhao

## Best platforms

- Upwork — primary. Long hourly implementations, migrations, retainers. Poori detail `platforms/upwork.md` me hai.
- Frappe Forum — 0% fee, direct high-intent hires. Roz Job category check karo.
- LinkedIn / direct — B2B owners, COOs, finance heads. 0% fee, demo + case study se convert hota hai.
- Fiverr — packaged gigs: install/setup, custom report, migration — reviews ke liye.
- Frappe Marketplace / Partners — subcontract overflow, Phase 3-4 me.

## Rates — andaza, guarantee nahi

Start $22-25/hr se karo. 3-5 five-star reviews ke baad $30-35/hr ki taraf jao. Pehle 2-3 jobs pilot price pe lo — chhota fixed-price pilot ($150-300), free kaam kabhi nahi. Rate live Upwork/Fiverr pe check karo, ye guide sirf direction hai.

## Lead-gen flow

1. Portfolio: fmc + frappe-sensei pinned repos, har aik ka 2-min Loom walkthrough, aur 1 migration case study (problem → DocTypes → screenshots → outcome).
2. Upwork: saved searches "ERPNext", "Frappe", "ERPNext migration" — roz 2-3 tailored proposals, har aik me client ka masla, 1 proof link, 3-step plan, paid pilot offer. Poora routine `leads/README.md` me hai.
3. Forum: naye [Hiring] posts pe 4-6 ghante me reply — sawal ka jawab, relevant kaam, price, agla step.
4. LinkedIn: hafte me 1 demo post — "pehle vs baad" format, end pe "ERPNext kaam ho to DM karo."

## Start plan — pehle 30 din

- Week 1: Upwork profile 100% complete (title, overview, 4 portfolio items, rate $22-25, ID verify), Fiverr 3 gigs, Forum + LinkedIn setup
- Week 2: 10-12 proposals, 2 Forum replies, pehli LinkedIn post
- Week 3: 10-12 proposals, follow-ups, 3-5 targeted LinkedIn DMs
- Week 4: Pehla paid pilot close karo + review mango; Month 1 review likho
