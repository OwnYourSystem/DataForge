# Backlog: industry fit

Status: **proposed** on 6 December 2026. Not accepted.

This page collects what DataForge must and could add to cover the most common
pain on enterprise data platforms. It does not change the roadmap in
[overview.md](overview.md). Items marked **ADR-006** are outside the version 1
scope (overview, section 7). They need a new ADR before work starts.

---

## 1. The test case

A public job posting (December 2026) for a design-authority role at a Nordic
retail group was used as a test case. The role leads a move from Azure Synapse
to Databricks. The company is not named here, and it is not a customer or a
design partner.

The pain in the posting is common across the industry, not specific to 1
company:

| Pain | Common? |
|---|---|
| Leaving Synapse (to Databricks or Fabric) and retiring legacy parts | Yes. Both vendors run migration programs for it |
| Ownership, data products, and data contracts | Yes. Every data mesh effort meets it |
| Lineage and quality as platform capabilities | Yes |
| A design review forum that is predictable | Yes |
| Standards for agentic and ML systems | Yes, but out of scope for DataForge |
| Privacy for retail and commerce data | Specific to the sector |

Code conversion is becoming a commodity: Databricks made Genie Migrate
generally available on 12 November 2026, with Synapse as a source, and
Microsoft has a migration assistant for Fabric. The **decisions** are not
covered by these tools: what to move, what to retire, who owns it, and who
breaks. That is the gap DataForge points at.

### The 12-month goals of the role, against DataForge

| Goal in the posting | DataForge fit |
|---|---|
| At least 1 legacy component fully decommissioned | **Strong.** Decommission readiness report (item M8) |
| A review forum that is predictable | **Strong.** The PR check labels each change "needs review" or "safe" (M6) |
| An adopted Databricks standard | **Good.** Policy checks on Terraform and dbt pull requests (C1) |
| An agreed data product alignment model | **Support only.** Ownership clusters (C3). People decide |
| Approved agentic and ML patterns | Out of scope |
| Development plans for 4 architects | Out of scope (leadership) |

3 of 6 goals covered, 1 supported.

---

## 2. Already in place

Do not redo these:

- README and overview lead with the problem. The learning portal is archived.
- CLI and GitHub Action as the delivery form (overview, goal 1).
- Owners from dbt `meta`, Unity Catalog tags, and CODEOWNERS, with a gap list
  of assets that have no owner.
- No LLM decides impact. The owner list comes from graph traversal.
- ADRs 001, 004, 005. Threat model.
- Terraform for the reference platform, validated.

---

## 3. Must, inside the current roadmap

| # | Item | Phase |
|---|---|---|
| M1 | **Apply Phase 1.** Everything else needs a running estate | 1 |
| M2 | **Collector interface** that is pluggable. Start with Unity Catalog, dbt manifest, Terraform plan and state. Design it so Synapse, ADF, and Fabric collectors can be added later | 2 |
| M4 | **Cross-layer graph** with an owner on each node | 2 |
| M5 | **"Unknown owner" as a result.** The gap list is the first useful output, not an error | 2 |
| M6 | **PR check** with blast radius, affected owners, and a label: "needs review" or "safe" | 3 |
| M7 | **Data contract gate.** The check fails when a change breaks a dbt model contract | 3 |
| M9 | **Synthetic retail estate** on the reference platform: source, platform, and analytics teams, with recorded fixtures for offline CI (rule 6) | 1 to 2 |
| M10 | **ADRs for the new design:** collector interface, graph model, no AI, contract rules. Update ADR README | 2 |

## 4. Must, needs ADR-006 (outside version 1 scope)

| # | Item | Why |
|---|---|---|
| M3 | **Usage capture over time** for legacy sources. Log queries for weeks, so "last used" means something. Check how long Synapse keeps query history before the design | Needed for M8 |
| M8 | **Decommission readiness report.** For each legacy object: consumers, owners, last use, and the state of its replacement | The pain that conversion tools do not solve |
| M11 | **Synapse and ADF collectors** | Legacy side of the graph |

---

## 5. Could

| # | Item |
|---|---|
| C1 | Policy as code for platform standards (owner tag required, medallion layer rules, Unity Catalog grants), with adoption in percent over time |
| C2 | Power BI collector for the consumer side |
| C3 | Ownership cluster view, to support decisions on the data product model |
| C4 | OpenLineage export, so DataForge works next to Purview or Atlan and does not compete with them |
| C5 | Fabric collector |
| C6 | Change events sent to the shared OYS evidence ledger (the link to WITNESS) |

## 6. Keep out

- AI, agentic, or ML features. Deterministic output is the edge.
- Changes in meaning (overview, section 7). Metadata cannot see them.
- A catalog UI.

---

## 7. Conflicts and risks

1. **Rule 3, problem before product.** M3, M8, and M11 are product features,
   and there are 0 design partners. Proposal: build them only on the
   synthetic estate, as public proof (goal 2), and make no product claim
   (rule 1).
2. **The gate result is not decided.** Check 1 fails by 1 case. This backlog
   does not change that decision.
3. **Time.** Azudit is the main OYS build from December 2026 to May 2027.
   DataForge is the shared lab in that period. M1, M9, and M10 fit the lab
   role. The rest competes for the same hours.
4. **Weak legacy lineage.** Synapse has no native column lineage. The
   decommission report depends on usage capture (M3).
5. **Crowded neighbors.** Purview, Atlan, Collibra, and Unity Catalog lineage
   cover parts of this. The edge must stay the PR-time check across
   Terraform, Unity Catalog, and dbt, plus the legacy side.

## 8. Proposed order

1. M1, M9: Phase 1 applied, synthetic estate in place.
2. M2, M4, M5: graph with owners on Unity Catalog and dbt.
3. M6, M7: PR check and contract gate.
4. ADR-006, then M3, M11, M8: 1 time-boxed slice of the decommission report
   on the synthetic estate.
5. Could items only when a design partner asks for them.
