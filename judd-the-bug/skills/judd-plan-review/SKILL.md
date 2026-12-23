---
name: judd-plan-review
description: Check Sentry subscription terms, usage, billing history and budgets. Forecast charges and data loss for new apps, traffic changes, trials, sponsorships and sampling decisions.
---

# Forecast Sentry usage and cost

Answer the owner’s question first. For a bill, give the expected total and data at risk. For coverage, recommend what solves the problem. Use only supplied facts in simulations. Never change settings, start trials or authorize spending.

## Decide what is worth keeping

Name the evidence at stake. Identify waste. Recommend paying more when the extra evidence justifies the price. Say what it costs, what it helps diagnose and what a cheaper option loses. Included usage is a pricing threshold unless it is a hard limit. Respect explicit spending limits and check whether the account enforces them.

## Find the numbers

Use approved read access for the named organization. Prefer documented Sentry MCP tools, CLI commands or public APIs. [Organization statistics](https://docs.sentry.io/api/organizations/retrieve-event-counts-for-an-organization-v2/) help explain losses. Accepted counts and sampled searches cannot establish a bill.

For gaps, confirm the organization in the owner’s authorized browser. Check **Settings → Subscription**, **View all usage** by project and **Receipts & Notifications → View all receipts** for history. Read relevant dates, currency, totals and categories only. Avoid payment details, invoice files and private endpoints. Without access, request redacted figures, never credentials. Give conditional estimates without guessing prices.

Check source, date, cycle, reset, included units, billed usage, rates, shared and category limits and spend so far. Verify trial or sponsorship end dates and next-plan terms separately from the reset. The agreement overrides [public pricing](https://docs.sentry.io/pricing/).

## Forecast the cycle

Compare similar periods. Explain changes in demand or prices. Separate base fees, extras, taxes, credits and Grok costs. Add daily demand × days left to usage so far. Include drops, spikes and other projects.

For launches, multiply daily actions by units per action and cycle days. Add background traffic. Compare typical and high demand in one table. Give exhaustion dates and when to check usage. For steady traffic, compare usage with allowance × elapsed days ÷ cycle days.

For sampling, use judd-telemetry-review. Reserve fixed jobs first. Name the sampled traffic and show totals. Trace sampling predicts average volume. It cannot cap spending or reduce logs. If needed, give a separate log byte target and total.

## Price the options

Price each category’s excess at verified rates. Subtract incurred charges to find new demand. Total extras equal spend so far plus the smaller of new demand and remaining eligible funds. Separate optional coverage from the current bill.

For a shared cap, split the timeline at each allowance cutoff. Deduct active overages from the remaining balance in each interval. Divide the balance left by the combined daily charge. Add elapsed days and round up only the final day. Show the cutoff math briefly, likely losses and one practical way to preserve useful evidence within the cap.
