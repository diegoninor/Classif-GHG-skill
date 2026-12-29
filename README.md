# Scope 3 Category Skill

A Claude skill that classifies a company activity into a GHG Protocol Scope 3 category
(or Scope 1, Scope 2, or outside the inventory).

## The problem
Carbon specialists classify activity data all day. The hard part is the category
boundaries: capital goods or purchased goods, outbound freight in category 4 or 9, a leased
asset in Scope 1/2 or category 8. The answer often depends on one fact (who pays, who
controls the asset, whether it is capitalised). A good answer names that fact and asks for
it when it is missing, instead of guessing.

## Install
Copy `.claude/skills/scope3-category/` into your project's `.claude/skills/` folder, or
into `~/.claude/skills/` for all projects. Then ask a question about Scope 3 categories;
Claude loads the skill from its description.

## Your own company rules (optional)
`policy.md` in the skill folder is a **blank template**. Open it and replace each "(not set)" with your company's decision (capitalisation threshold, consolidation approach, freight invoicing, and so on). `policy.example.md` shows a finished policy for a fictional machine builder; the skill ignores it. With filled lines in `policy.md`, the skill treats each as a stated fact, adds a "Policy applied" line to its answer, and flags any rule that would override a requirement of the Standard (a policy can fill in open choices, not override requirements). With the blank template, it answers from the Standard alone. Don't commit a filled-in policy to a public repository.

## Lists and CSV files
Paste a list, or point Claude at a CSV with an `id` and an `activity` (or `description`) column. Extra columns (supplier, amount, who pays, lease type) are used as facts for that row. The skill returns one row per activity with this fixed header: `id,activity,category,reason,deciding_fact,would_change_if,double_count_risk,confidence`, plus `policy_applied` when `policy.md` has filled lines. Rows with a missing deciding fact are marked `UNCLEAR` with both outcomes, and one question per unclear row is listed below the table. Each row is treated on its own. For large files, split into chunks of a few dozen rows.

## Examples
**1. "We pay a carrier to deliver machines to our customer. Which category is that?"**
Category 4, upstream transportation and distribution. Deciding fact: the company buys the
transport. If the customer paid the carrier it would be category 9. Confidence: high.

**2. "A EUR 12,000 laser cutter was bought. We don't know if accounting capitalised it."**
Category 2 if capitalised, category 1 if expensed; the Standard follows the company's own
accounting. Asks one question: was it booked as a fixed asset? Capitalised is more likely.

**3. "Kranz leases forklifts under an operating lease, operated by Kranz staff, operational
control approach."**
Scope 1 (fuel) or Scope 2 (electricity), not category 8. Under operational control the
lessee normally controls leased assets (Appendix A, Table A.1).

## How well does it work?
The skill was tested on two small sets of fictional cases (24 and 8), with and without the skill, against answers written by a human reviewer. Plain Claude already classifies most of these cases correctly, so **the skill does not measurably improve accuracy**. What it adds is a consistent, source-linked answer format, a question for the deciding fact when it is missing, a fixed CSV layout for lists, and, with a `policy.md`, answers that follow the Standard when a company rule conflicts with it. The test cases, answer keys and raw transcripts are not part of this repository.

## Limits
- Tested on `claude-sonnet-5-5` only. Behaviour on other models may differ.
- Small test sets (24 and 8 cases), one run per case per arm, written and graded by the skill's author, so differences of one or two cases are not meaningful.
- Not official guidance and not endorsed by the GHG Protocol.
- Based on the 2011 Scope 3 Standard and Technical Guidance. A joint GHG Protocol/ISO
  corporate standard is in development; this skill follows the standard currently in force.
- Some rules are judgement calls (lease treatment, intermediate vs final products).
