# SolderChain Compliance Guide

> last touched by me (Nico) at like 1:47am before the Hannover trip. if something's wrong here, check with Priya — she actually talked to the lawyers. I am not a lawyer. this document is not legal advice. please do not sue us.

---

## Why you're reading this

Because someone (probably your PM) finally asked "are our components conflict-free?" and you said "I think so?" and now you're here.

Good news: it's not that complicated. Bad news: the industry has spent 30 years making it feel complicated so you'll hire consultants.

SolderChain tries to automate most of this. But you still need to understand what you're automating, otherwise you'll just confidently generate wrong reports.

---

## RoHS — Restriction of Hazardous Substances

**What it is:** EU directive 2011/65/EU (RoHS 2, updated by 2015/863 adding four phthalates — yeah, plasticizers, welcome to the fun). Restricts specific hazardous materials in electrical/electronic equipment sold in the EU.

**Restricted substances (as of RoHS 3 / the phthalate amendment):**

| Substance | Max concentration (by weight of homogeneous material) |
|---|---|
| Lead (Pb) | 0.1% |
| Mercury (Hg) | 0.1% |
| Cadmium (Cd) | 0.01% |
| Hexavalent chromium (Cr VI) | 0.1% |
| Polybrominated biphenyls (PBB) | 0.1% |
| Polybrominated diphenyl ethers (PBDE) | 0.1% |
| DEHP (phthalate) | 0.1% |
| BBP (phthalate) | 0.1% |
| DBP (phthalate) | 0.1% |
| DIBP (phthalate) | 0.1% |

**"Homogeneous material" is the important phrase here.** It doesn't mean 0.1% of the whole product. It means 0.1% of any single material you can't mechanically separate further. A PCB is not homogeneous — the copper layer, the FR4, the soldermask are all separate homogeneous materials.

This trips up a LOT of engineers who think "my finished board is 99.9% RoHS compliant so I'm fine." No. Your solder joints are their own thing. Your component leads are their own thing.

<!-- TODO: add diagram here. drew something on the whiteboard, need to photograph it before Kenji erases it again -->

**Exemptions exist.** There are currently 40+ exemptions for things like certain medical devices, industrial monitoring equipment, lead in high-melting-point solder, etc. They expire on rolling schedules and the EU keeps updating them. SolderChain pulls exemption status from the official EUR-Lex feed — check the dashboard for current expiry dates on any exemptions you're relying on. If the feed is broken again, check ticket #441, Dmitri has been "looking into it" since March.

**Who it applies to:** Manufacturers placing EEE on the EU market. If you're contract manufacturing for a brand, figure out in your contract who carries the compliance obligation. This has burned people.

**What you need:** A technical file. Declaration of Conformity. CE mark. In practice you need material data from your component suppliers in the form of IPC-1752A declarations or equivalent. SolderChain ingests these automatically if your suppliers support the API — otherwise you're uploading PDFs like it's 2008.

---

## REACH — Registration, Evaluation, Authorisation and Restriction of Chemicals

REACH is broader and weirder than RoHS. EU regulation 1907/2006. The short version: if your product contains Substances of Very High Concern (SVHCs) above 0.1% w/w and you're supplying articles into the EU, you have communication obligations. If the concentration is above 0.1% AND your annual volume exceeds 1 tonne, you may have registration and notification obligations to ECHA.

**The SVHC Candidate List** is what you actually track. It started with 15 substances in 2008 and is now over 240. It updates twice a year (June and December usually). Every update is a "did any of my components just fall out of compliance" moment.

SolderChain watches the ECHA updates and flags newly-listed SVHCs against your BOM. This is the whole reason I built the substance graph — so when ECHA adds something new, you don't have to manually re-check 800 part numbers.

<!-- честно говоря я не был уверен что это будет работать когда я это писал -->

**The "article supplier" communication duty:** If you supply an article containing an SVHC >0.1% w/w, you must provide information sufficient to allow safe use to your customers, upon request within 45 days. You should also proactively inform professional users. This is not optional. It's also something a lot of companies quietly ignore until they get a letter.

**What about REACH Authorization?** SVHCs that make it onto Annex XIV require formal authorization to use after a sunset date. This is rare for typical electronics components but not unheard of. Certain chromates, specific flame retardants. Check Annex XIV specifically if your product uses industrial coatings or specialty finishes.

**Practical note:** REACH compliance documentation is usually separate from RoHS. Your supplier might hand you a RoHS certificate and think they're done. Ask specifically for REACH SVHC declarations. Some suppliers combine them; many don't.

---

## Conflict Minerals (3TG)

This one has the most political baggage and the most confusing enforcement landscape. Deep breath.

**What are conflict minerals?** Tin, tantalum, tungsten, and gold — "3TG" — when sourced from the Democratic Republic of Congo or adjoining countries (collectively "Covered Countries") in ways that finance armed groups.

**The rule that applies to most people:** SEC Rule 13p-1 under Dodd-Frank Section 1502. Applies to SEC-registered issuers whose products *may* contain 3TG *necessary to the functionality or production* of those products. If you're not publicly traded in the US, this rule doesn't directly apply to you. BUT.

Your customers who ARE public companies need to file conflict mineral reports. They're going to push that obligation down to you via contract. Welcome to supply chain due diligence even if you're a 12-person startup.

**The OECD Due Diligence Guidance** (5-step framework) is what most serious compliance programs follow regardless of SEC jurisdiction:

1. Establish strong company management systems
2. Identify and assess risks in the supply chain
3. Design and implement a strategy to respond to identified risks
4. Carry out independent third-party audit of smelters/refiners (via RMAP)
5. Report annually on supply chain due diligence

**The Responsible Minerals Initiative (RMI)** maintains the Responsible Minerals Assurance Process (RMAP) — a list of "conformant" smelters and refiners. If your supply chain traces to RMAP-conformant facilities, you're in reasonably good shape for due diligence purposes.

SolderChain's 3TG module maps your BOM to known smelter networks using CMRT data your suppliers provide. The Conflict Minerals Reporting Template (CMRT) is the industry standard form — version 6.x last I checked, though RMI updates it. Suppliers should be providing these. If they're not, that's a red flag you should probably flag to procurement.

<!-- TODO: Leilani was asking about the EU Conflict Minerals Regulation (2017/821) which applies to EU importers of the raw minerals themselves, not finished products — need a section on this, it's different enough to matter. blocked since April 3. -->

**The DRC-adjacent countries list as of last update:**
Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia. This list is worth double-checking via the regulation text — I copy-pasted this from memory at midnight.

---

## What SolderChain does with all this

- Ingests IPC-1752A, IPC-1752B, and flat CSV substance declarations
- Maps component substances against RoHS restricted list + REACH SVHC Candidate List (updated on ECHA schedule)
- Generates per-BOM compliance roll-up with homogeneous material breakdowns where supplier data supports it
- Tracks CMRT uploads per supplier, flags gaps in 3TG coverage
- Generates audit-ready reports in EU DoC format and SEC 1502 format

What it does NOT do:
- Tell you whether your specific use case qualifies for an RoHS exemption. That requires a lawyer or at least someone more awake than me.
- Audit your suppliers. It trusts the data they give you. Garbage in, garbage out.
- Make promises about REACH authorization timelines. Check ECHA directly for sunset dates.

---

## Quick reference: "is my product in scope?"

**RoHS:** Are you selling electrical/electronic equipment (or sub-assemblies) in the EU? Yes? In scope. Medical devices and industrial equipment have their own categories with different rules.

**REACH:** Are you placing articles in the EU market? Do any contain SVHCs? Probably yes to both. In scope.

**Conflict Minerals (Dodd-Frank):** Are you an SEC registrant? In scope directly. Otherwise: does a public company buy your stuff? Then indirectly in scope via contracts.

---

## External resources that are actually useful

- ECHA SVHC Candidate List: https://echa.europa.eu/candidate-list-table
- RMI CMRT and smelter list: https://www.responsiblemineralsinitiative.org
- EUR-Lex RoHS exemptions: https://eur-lex.europa.eu (search 2011/65/EU annexes)
- IPC-1752 standard: you have to pay IPC for this one, sorry

---

*this guide covers the basics as I understand them as of mid-2026. regulations change. i am not tracking them in real time. if you're about to sign a contract worth more than you make in a year, please get an actual compliance consultant. Priya can recommend one — she has a card somewhere.*