# KV-74 · Design review recovery

**Historical audit accepted as input to planning.** Commit `a8231ce53ebb0fa74a0059c4b460bb629ad9bbc3` preserves the original review. Phase B was suspended and Batch 5 unaccepted at the checkpoint. This report grants no execution approval.

Keep this directory as a snapshot of one investigation. Future work requires no updates here. For subsequent work go directly to [KV-74 owner decisions](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system), [Standard Admin scope and batch records](../README.md#standard-admin-dashboard), [Foundations](../foundations.md) and the [approved Pencil designs and adjacent contracts](../admin-components.lib.pen). Record changes at their source only.

## Findings in priority order

1. **The original review found most destinations but stopped too soon.** I compared representative examples without requiring a reconstruction of every interface. The missing layer was responsibility for the space and state around those examples. A blank, loading or independently expanding sibling would have exposed the SurfaceLayout gap earlier. The temporary 11-board viewer issue does not explain that omission.
2. **The plan grouped too many decisions under broad headings.** It recorded common rows, ordering, pagination and field groups, but did not show how each approved direction would survive in a real composition. The dependency language also left room for turning internal parts into atoms. Preserve the A/B/C model. Distinguish a required child from a private part or an example.
3. **Execution let whole examples become review units.** Batch 5 contains useful common work and feature evidence. Resolve what the table, identity, disclosure, ordering, information and paging contracts own before reviewing more page examples. Keep approved geometry, mobile translation hierarchy and two-column information treatment even if either proposed master moves. The corrected desktop specimen and batch as a whole were still open at the checkpoint.

The [independent challenge](evidence.md#independent-adversarial-verification) exposed four gaps in the draft. The reviewer rechecked and passed the corrections for live filters, Garmin and credential field layouts, current-job pagination and scroll position during section changes.

## Owner questions at the checkpoint

Planning could proceed without another owner decision. The [Batch 4 notes](../README.md#phase-b--level-1--batch-4) locate the overflow comparison and template-owner question. The creation-mode exploration and registry filtering are in Linear B4 and D1. The audit recommended verifying redundancy and existing behaviour before asking for a change.

## Supporting documents

- [Planning handover](handover.md) gives Sol mid the questions, minimum-change rule and verification gates. No replacement roadmap.
- [Historical appendix](decisions.md) connects the original PDF pages and Pencil boards to the sources of decisions and later replacements.
- [Pattern inventory](patterns.md) and [application reconstructions](coverage.md) trace repeated responsibilities and the arrangements that remain local.
- [Evidence and independent checks](evidence.md) separates original omissions, under-specification, planning loss and execution corrections, including alternatives tested and limitations.

The audit maps 69 interface and workflow entries to 40 pattern references using application `d30a5bc9` and design `f8dc30a`. These counts describe the analysis. They do not prescribe a component count. The review did not certify live behaviour or pixel-perfect fit. The embedded viewer did not resolve four tracked image assets on three boards. Verify those renders before visual acceptance.
