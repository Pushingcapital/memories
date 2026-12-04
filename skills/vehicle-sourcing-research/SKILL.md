---
name: vehicle-sourcing-research
description: Research a nationwide vehicle search with hard filters, VIN-level listing checks, stale-listing rejection, and a research-only shortlist.
argument-hint: "[vehicle and hard filters]"
allowed-tools: Web, Read, Grep, Glob
---

# Vehicle sourcing research

## When to use

Use for a request to find vehicles across multiple states or seller channels where exact configuration, mileage, VIN, live availability, and buying evidence matter. Use for research and an owner-review shortlist only.

Do not use this to contact sellers, reserve a vehicle, apply for credit, place a deposit, buy, arrange transport, or make an inventory/price claim without fresh verification.

## Inputs / context to gather

1. Capture hard filters before searching: model years, trim/drivetrain, exterior and interior colors, mileage ceiling, condition, geography, budget, and seller channels.
2. Ask whether ambiguous words such as “black on black” mean exact exterior plus exact cabin color; do not silently treat trim-only black as a match.
3. Establish the transaction boundary: research-only unless the user separately authorizes seller outreach or another consequential action.

## Procedure

1. Search dealer/public listings in state or regional lanes, then search private party, consignment, broker, classifieds, and public auction-style channels if requested.
2. Treat aggregator results as leads. For every finalist, open the primary seller detail page and capture VIN, live availability, model year, exact color/interior, published mileage, seller/location, price/fees, trim/drivetrain, and certification/warranty claims.
3. Reject or downgrade a lead when its live detail page is unavailable, redirects ambiguously, omits the VIN, has stale inventory, fails the exact configuration, or does not confirm price/mileage.
4. Publish a shortlist with a separate near-miss/excluded lane. Label every item as verified, needs same-day confirmation, or rejected; never blend those states.
5. For a selected VIN, require same-day VIN/location proof, an itemized cash buyer’s order, vehicle-history/title evidence, and applicable warranty or certification records before it becomes purchase-ready.

## Efficiency plan

- Run broad discovery in parallel lanes, but spend primary-page verification time only on likely finalists.
- Keep one concise evidence table and store research artifacts under a dated `research/` folder; do not reopen rejected weak listings repeatedly.
- Stop the private/alternative-seller lane once it produces no live VIN-verifiable hard-filter matches; report that outcome and preserve the dealer shortlist rather than manufacturing a ranking.

## Pitfalls and fixes

- Appealing aggregator or marketplace result -> likely stale/syndicated or incomplete -> require the current primary seller page before keeping it as a finalist.
- Exterior appears black but cabin is beige/other -> hard filter fails -> record as near miss, not as a candidate.
- Listing looks buyable but no buyer-order/title/history evidence -> it remains research-only -> do not contact, reserve, finance, deposit, purchase, or transport.

## Verification checklist

- Every reported finalist has a current primary-source URL/page check and a VIN or explicit missing-VIN label.
- Exact exterior and interior filters are separately checked.
- Stale, migrated, unavailable, and weakly verifiable leads are visibly excluded/downgraded.
- The output distinguishes research findings from authorization and buying actions.
