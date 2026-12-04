---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the team 13 people today, as the LinkedIn company page lists?
- [ ] Is FRM Layer S.r.l. the entity, and "FRM Level SRL" on the LinkedIn ad a typo?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Was FRM Layer founded in April 2026, with Federica Pulcino joining as co-founder in June?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Does Essential include 2 seats, as the plans page says, rather than the blog's one user?
- [ ] Can a plan be cancelled any time with 30 days' notice, though the terms renew it yearly?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Does the monthly fee pay the lawyer's work on the included requests, with nothing billed apart?
- [ ] Are the plan prices before VAT?
- [ ] Is the On Demand coordination fee told only in the quote, never published?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Is the written quote sent within 48 hours, as the site says, rather than the terms' 36?
- [ ] Does Iusful choose the lawyer for the case, as the home page says, rather than the company?
- [ ] Will the security page with SOC 2 Type 2 return, now that /sicurezza redirects home?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do companies above 50 employees buy only On Demand today?

### [[01-foundations/02-audience/02-segments/03-partners-rounds-and-handovers.md]]

- [ ] Has a company already bought a round, a shareholders' agreement or a sale from Iusful?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Are criminal, family and court procedure the only matters Iusful refuses?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Do companies of 3 to 15 employees sign most often, as the size row assumes?

### [[02-wiki/01-product-marketing/01-context/02-personas/founder/profile.md]]

- [ ] The founder or owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/finance-manager/profile.md]]

- [ ] The finance and administration manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-office-manager/profile.md]]

- [ ] The HR or office manager is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Does any rival answer within 24 hours on a plan near 500 EUR a month?

### [[01-foundations/04-narrative/messaging.md]]

- [ ] Is the 58.4% the OCF share calling a lawyer only "quando serve", not companies with none?
- [ ] Is the 9.2% WorldCC's 2014 figure, since its 2025 paper says almost 9% and 8.6%?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are ilTuoAvvocato, Lumine and Lawhive the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
