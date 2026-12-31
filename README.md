# Film Rebate AI

**An AI system that asks instead of guessing.** It prepares a screen production's claim for New Zealand's government rebate: It assesses every cost, cites the clause it relied on, and leaves the decision to an accountant.

This is a working prototype. The source code is private, and this page shows how it works. All data shown is synthetic.

**[Watch the demo (2 min 28 s)](film-rebate-ai-demo.mp4)**

![Review queue listing sample costs with their status, clause and confidence](images/review-queue.png)

## The problem

New Zealand refunds part of what a production spends in the country. To claim it, an accountant tests every cost against the criteria, finds the evidence, and defends both to an independent auditor.

## How a cost becomes a claim

```mermaid
flowchart TD
    A[Invoices, receipts, deal memos] --> B[Textract reads the page<br/>Claude extracts the facts]
    R[Cost report] -->|Loads directly| C
    B --> C{Rules test the cost<br/>against the criteria}
    C -->|Clear case| E[Accountant approves<br/>or overrides with a reason]
    C -->|Fact missing| Q[System asks one question]
    Q -->|Answer| C
    C -->|Judgement needed| D[Claude weighs the criteria<br/>and must cite a clause]
    D --> E
    E --> F[Claim, built from approved costs only]
    E --> G[(Append-only audit log)]
```

## When a fact is missing, it asks

![A camera hire marked Unsure, with the exact question the system needs answered](images/asks-a-question.png)

The accountant answers, the rules run again, and the cost qualifies with its clause cited.

![The same camera hire, now Qualifiable under clause 16.2](images/reassessed.png)

## Design decisions

- **Rules first, model second.** Clear cases are settled by rules, which are cheap, repeatable and easy to audit. Claude is consulted only where the criteria call for judgement.
- **No clause, no assessment.** An assessment without a cited clause is rejected before anyone sees it.
- **The model never sets a figure.** It can suggest an amount it reads from a scanned page, but only the accountant can confirm it.
- **Sensitive numbers are redacted.** Tax, bank and passport numbers are taken out of documents before Claude reads them.
- **A person signs off.** Only approved costs reach the claim, and every decision is logged.

![Audit log entries showing who approved each cost and under which clause](images/audit-log.png)

## Results

| Measure | Result |
|---|---|
| Costs settled by rules in the demo | 12 of 16, once their facts were supplied |
| Estimated time saved | 83 hours per 1,000 costs (my estimate: Six minutes by hand against one here, not yet piloted) |
| Automated tests | More than 660 passing |
| First commit to working prototype | Four weeks |

## Built with

TypeScript, Node.js, Next.js, PostgreSQL, n8n, Claude, AWS (Textract, Comprehend, S3) and Claude Code.

Not affiliated with the New Zealand Film Commission. Copyright Logan Ballantine. All rights reserved.
