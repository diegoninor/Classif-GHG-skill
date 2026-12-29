---
name: scope3-category
description: Classify a company activity or purchase into a GHG Protocol Scope 3 category (1-15), or decide that it belongs in Scope 1, Scope 2 or outside the inventory. Use for any question about Scope 3 categories, category boundaries (e.g. 1 vs 2, 4 vs 9, 5 vs 12, 8 vs 13, 10 vs 11), transport, leased assets, fuel and energy, waste, business travel, use of sold products, or for classifying a list or CSV of activity data into Scope 3 categories.
---

# Scope 3 category classification

Based on the GHG Protocol Corporate Value Chain (Scope 3) Standard (2011) and its
Technical Guidance. This is the standard currently in force. A joint GHG Protocol/ISO
corporate standard is in development; this skill does not follow drafts of it.
It is a working aid, not official guidance.

Always read `policy.md`. For anything that is not trivial, also read the two reference files:
- `policy.md` – the user's own company rules (see below). It always exists in this folder,
  as a blank template or filled in. Read it directly; do not search for it or test for it.
  Do not read `policy.example.md`; it is an example for users, not a rule set.
- `references/categories.md` – the 15 categories, one short entry each
- `references/confusing-pairs.md` – rules for category boundaries

## Company policy (optional)
Read `policy.md` before step 2. A line ending in "(not set)" is no policy. If every line is
"(not set)", treat it as no policy at all (see the last bullet). Each filled line is a decision
the company has made where the Standard leaves room (capitalisation threshold, consolidation
approach, who counts as tier 1, how freight is invoiced, and so on).
- Treat a policy line as a stated fact. Do not ask about a fact the policy already answers.
- If the user states a fact in the question that differs from a policy line (for example a
  different consolidation approach for this one case), the user's fact wins for that answer.
  Say that it differs from the policy. Do not silently ignore either.
- A policy may fill in choices the Standard leaves to the company (consolidation approach,
  capitalisation rules, thresholds, assumptions, who counts as tier 1). Apply those.
- A policy cannot override a requirement of the Standard. If a line would, do not follow it
  silently. Give the answer the Standard requires, quote the policy line, name the table or
  section it departs from, and say the result may not conform to the Standard unless the
  deviation or exclusion is disclosed and justified in the company's report.
- If the policy is silent, use the Standard's default and ask when a deciding fact is missing.
- If `policy.md` has no filled lines, answer from the Standard alone. Do not mention policy,
  `policy.md`, "(not set)" or "Standard defaults" anywhere in the answer: no sentence, no
  note, no column.

## Workflow

### Step 1: Is it Scope 3 at all?
Check in this order:
1. **Scope 1**: fuel burned, process or fugitive emissions at sources the company owns
   or controls (including vehicles it owns or operates).
2. **Scope 2**: purchased electricity, steam, heat or cooling that the company consumes.
3. **Outside the inventory**: financial flows with no activity behind them (tax, pure
   payments), offsets, avoided emissions. These are not Scope 3 categories.
4. Otherwise it is Scope 3. Continue.

The consolidation approach (equity share, financial control, operational control)
decides what counts as "owned or controlled". If leases, franchises or investments are
involved, it matters.

### Step 2: Find the deciding facts
Typical deciding facts:
- who pays (company or customer / third party)
- who owns, operates or controls the asset or vehicle
- where it sits in the value chain (tier 1 supplier or further upstream; sold to
  an end user or to a processor)
- whether the item is capitalised in the company's own books
- lease type (finance or operating) and consolidation approach
- whether a sold product is a final or an intermediate product

Write down which of these the question states, and which it does not.

### Step 3: If a deciding fact is missing
Never guess. Either:
- ask **one** question, the one that decides the answer, or
- give **both outcomes**, each with the fact it depends on, and say which is more likely
  and why (confidence: low or medium).

Do not ask more than one question. Do not ask about facts that do not change the category.

### Step 4: Answer in this format

- **Category:** number and name, or Scope 1 / Scope 2 / outside inventory
- **Reason:** one or two sentences
- **Deciding fact:** the fact the answer rests on
- **What would change the answer:** the fact that would move it to another category
- **Double-counting risk:** which other category could also capture it, and how to avoid that
- **Confidence:** high, medium or low
- **Policy applied:** only when `policy.md` has at least one filled line. Quote the policy line used, or write
  "none, Standard default". Add a conflict note if the policy departs from the Standard.

Keep it short. No lecture on the category definitions.

## Lists and CSVs
Return one row per activity, as a CSV (or a markdown table if the user pasted one), with
this exact header and column order every time:
`id,activity,category,reason,deciding_fact,would_change_if,double_count_risk,confidence`
- `id` and `activity` are copied unchanged from the input. If the input has no id column,
  use the row number. If the activity text is in a column with another name
  (description, item), use that column.
- Other input columns (supplier, amount, who pays, lease type, and so on) are stated facts
  for that row. Use them to decide the category. Do not copy them into the output.
- Use a fact from another row only if the user says it applies to all rows. Otherwise treat
  each row on its own and ask or give both outcomes.
- Add a final column `policy_applied` only when `policy.md` has at least one filled line.
- Put "UNCLEAR" in `confidence` when a deciding fact is missing, and put both outcomes in
  `category`, for example `UNCLEAR (Cat 4 or Cat 9)`.
- Quote any field that contains a comma.
- Below the table, add one line per unclear row with the question to ask.
Do not drop rows. Do not merge rows. Do not change the header or the column order.

## Rules of conduct
- Use the company's own facts. If the user states a fact, accept it.
- Say so when a case is a judgement call under the standard (e.g. lease treatment,
  intermediate vs final product) rather than presenting it as settled.
- Do not give emission factors or numbers unless asked. This skill is about category.
- Cite a chapter or table only if it appears in the reference files.
- If a question asks about something the 2011 standard does not cover, say so.
