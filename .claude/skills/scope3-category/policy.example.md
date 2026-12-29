> **EXAMPLE ONLY.** This file shows what a company policy looks like, using a fictional
> machine builder. The skill does NOT read this file. To use a policy: copy it to
> `policy.md` in this folder and replace every line with your company's actual rules.
> Delete lines you have no rule for; the skill then uses the Standard's default and asks
> when a deciding fact is missing.

# Example company policy: Kranz Maschinenbau GmbH (fictional)

Decisions the company has made where the GHG Protocol leaves room. The skill treats each
line as a stated fact. A policy can fill in choices the Standard leaves open. It cannot
override a requirement: if a line conflicts with one, the skill gives the Standard's answer
and flags the conflict.

## Boundary
- Consolidation approach: operational control.
- Reporting year: calendar year.
- Sites: Ulm plant (owned), Stuttgart warehouse (leased), annex building in Ulm (owned, let to a tenant).

## Capital goods (1 vs 2)
- Fixed asset threshold: purchases above EUR 800 net with a useful life over one year are capitalised.
  Everything below is expensed.
- Capitalised = category 2. Expensed = category 1. No exceptions for "durable" items.
- Spare parts and tools for the plant's own equipment are expensed unless the invoice is a
  major overhaul above EUR 5,000, which is capitalised.

## Transport (1 vs 4 vs 9)
- Tier 1 supplier: any supplier with a Kranz purchase order. Mills and sub-suppliers behind
  them are tier 2 or further.
- Inbound freight from a tier 1 supplier is category 4, whoever pays and however it is invoiced
  (Standard, Table 5.7). Freight upstream of tier 1 stays in category 1.
- Outbound freight is category 4 when the carrier invoices Kranz. It is category 9 when the
  customer books or pays the carrier (ex-works or customer-collected).
- Transport between Kranz sites by a third party is category 4.

## Leases (8 vs 13)
- Leased assets Kranz operates (forklifts, the Stuttgart warehouse) are Scope 1/2 under
  operational control. Category 8 is not used.
- The Ulm annex is let under an operating lease and the tenant runs it. Kranz does not
  control its operation, so it is category 13.

## Fuels and energy (3)
- Combustion of purchased fuels is Scope 1. Purchased electricity and district heat are Scope 2.
- Upstream fuel and energy emissions and T&D losses on purchased electricity are category 3.

## Travel and commuting (6, 7)
- Business travel (category 6) includes: flights, rail, rental cars, taxis, and employee-owned
  cars used for work and reimbursed per kilometre. Hotel stays are included.
- Commuting (category 7) is estimated from an annual employee survey. Teleworking is not included.
- Kranz company cars are Scope 1 or Scope 2 (electric), never category 6 or 7.

## Waste (5 vs 12)
- All waste from Ulm and Stuttgart handled by third-party contractors is category 5.
- End-of-life of sold machines, including their crates and packaging, is category 12.

## Sold products (10 vs 11)
- Packaging machines are final products. Direct use-phase emissions (electricity) are reported in
  category 11 over a 12-year design life, in the year of sale.
- Cast housings, drive units and other parts sold to other manufacturers are intermediate
  products. Processing by the customer is category 10. Use-phase of these parts is excluded.
  This is an EXCLUSION, not a free choice: Table 5.11 gives intermediate products a required
  direct use phase, so the exclusion must be disclosed and justified in the public report
  (for example, end use unknown).
- Programmable controllers: sold as components. Reported in category 11 as direct use-phase
  emissions, using a 10-year life. Category 10 is not applied to them.
- Indirect use-phase emissions are not reported (optional).

## Not in the inventory
- Offsets, financial transactions with no activity behind them, and avoided emissions are
  reported outside the inventory.
- Franchises (14) and investments (15): not applicable to Kranz.

## Review
- Policy owner: head of sustainability (fictional). Review every January.
