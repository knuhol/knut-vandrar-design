# Knut vandrar design

Design system, UI/UX mockups, interaction specifications and visual assets for the Knut vandrar platform.

| Source | Responsibility |
| --- | --- |
| [Linear](https://linear.app/knutvandrar) | Authoritative functional requirements and approved product decisions |
| Pencil | Authoritative visual design specifications after approval |
| `knut-vandrar-design` | Versioned Pencil source files, reusable libraries and design assets |
| [`knut-vandrar`](https://github.com/knuhol/knut-vandrar) | Implementation of approved requirements and designs |

## Repository layout

| Directory | Contents |
| --- | --- |
| [`admin/design-system/`](admin/design-system/) | Standard Admin Pencil library and [implementation reference](admin/design-system/README.md) |
| [`admin/features/`](admin/features/) | Admin feature mockups, including [KV-48](admin/features/kv-48.pen) |
| [`public/design-system/`](public/design-system/) | Public website component library, editable reference screens, and [source mappings](public/design-system/README.md) |
| `public/features/` | Public-site feature mockups |
| `branding/` | Brand source files and guidelines |
| `assets/icons/` and `assets/illustrations/` | Shared source assets |

## Start a Pencil task

Open this checkout as the Pencil workspace. **Select `/knut-vandrar-design` in the composer
at the start of every design task**, including in an existing chat. Supply the Linear issue
and the target surface. A previous conversation or the built-in pen.dev skill is insufficient.

If the skill is missing or stale, use **Add SKILL.md file…** with the
[workspace skill](.agents/skills/knut-vandrar-design/SKILL.md) from this checkout and
select it again. Before any canvas edits, check the agent’s reply against the current files.
If it cannot identify the applicable rules and design source, stop and resolve the missing context.
For external agents using Pencil tools, explicitly invoke the same repository skill.

## Open designs in Pencil

Open the `.pen` file from your local checkout using **File → Open** in Pencil. Start with [`admin-components.lib.pen`](admin/design-system/admin-components.lib.pen) and the [implementation map](admin/design-system/README.md#implementation-entry-point) for Standard Admin. The earlier [`admin.lib.pen`](admin/design-system/admin.lib.pen) and [`reference.pen`](admin/design-system/reference.pen) provide historical examples and verification captures. Keep its `captures/` directory beside it so the relative image paths resolve.

For public work, open [`public.lib.pen`](public/design-system/public.lib.pen) for reusable components and [`reference.pen`](public/design-system/reference.pen) for the public website examples. Keep the Pencil files and the repository’s shared asset directories in the checkout so relative references resolve. See the [public design-system guide](public/design-system/README.md) for the source baseline, component inventory and responsive conventions.

The admin reference contains the original library snapshot, and KV-48 contains its own component definitions. Use a relative library path where Pencil supports it and verify the link from the saved feature file.

## Workflow

1. Read the corresponding Linear issue before designing. Record functional decisions in Linear as they are made.
2. Keep one feature file and one canvas per issue. Use the lowercase issue ID as the filename, such as `kv-48.pen`. Group related screens and states together and reuse established components and variables.
3. Review the mockups in Pencil and obtain explicit visual approval. With authorization, publish a versioned Pencil snapshot and attach its share link to the Linear issue. When updating a published snapshot, preserve its existing share URL.
4. Commit related design changes at meaningful, owner-authorized milestones. Keep source files and required assets together, use portable relative paths, and keep temporary exports out of Git.

See [AGENTS.md](AGENTS.md) for the design and review conventions.

### Batch design verification

Use this workflow for design-system batches, including KV-74 and future KV-78 work. Keep functional approvals in Linear, visual approvals and contracts in Pencil, and scope and sequencing in the applicable execution plan.

1. **Planning readiness.** The planner identifies supported consumers and states, parent/child geometry ownership, real dependency edges, accepted decisions, and the smallest needed change. Specify representative and adverse cases, exclusions and how acceptance will be tested. An independent reviewer checks the actual evidence and scope before execution.
2. **Design execution.** The separately authorized designer stays inside the verified scope, preserves working hierarchy and workflows, and uses accepted library components and tokens. Escalate a missing supported interface or a different dependency before expanding scope.
3. **Independent saved-design verification.** The reviewer inspects the exact saved revision in Pencil with resolved assets. Check state and variant coverage, actual rendered bounds, padding, spacing, row heights, alignment, typography, density, long content, overflow, desktop and narrow reflow, component links and overrides. Trace represented states and interactions against their owning source. Verify live interactions and business behaviour separately during authorized application implementation. Record measured values and evidence against specific nodes. A nominal property, screenshot without a resolved asset or completed checklist cannot establish a pass.
4. **Correction and recheck.** The designer corrects objective defects before owner review. The independent reviewer verifies the corrected saved revision and repeats affected checks. Hold any affected specimen that cannot be verified.
5. **Owner acceptance.** Present representative verified reusable components, genuine visual alternatives and material unresolved trade-offs with a recommendation. Keep comprehensive coverage and adverse specimens with the designer and independent reviewers so the owner can focus on acceptance decisions. Keep established decisions and component, level and phase acceptance gates. Record acceptance against the reviewed revision. Separate acceptance from authorization to start the next scope.

Hand reviewed node IDs, measurements, decisions and process lessons to ChatGPT for the separate process documentation. Keep historical audits as evidence. Reuse this workflow without creating a parallel specification or a new verification system.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
