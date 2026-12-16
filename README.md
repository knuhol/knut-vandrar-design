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
| [`admin/design-system/`](admin/design-system/) | KV-37 admin component library, editable reference screens, verification captures and [library documentation](admin/design-system/README.md) |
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

Open the `.pen` file from your local checkout using **File → Open** in Pencil. Start with [`admin.lib.pen`](admin/design-system/admin.lib.pen) for the reusable admin components and shared variables. Open [`reference.pen`](admin/design-system/reference.pen) for editable examples and verification captures. Keep its `captures/` directory beside it so the relative image paths resolve.

For public work, open [`public.lib.pen`](public/design-system/public.lib.pen) for reusable components and [`reference.pen`](public/design-system/reference.pen) for the public website examples. Keep the Pencil files and the repository’s shared asset directories in the checkout so relative references resolve. See the [public design-system guide](public/design-system/README.md) for the source baseline, component inventory and responsive conventions.

The admin reference contains the original library snapshot, and KV-48 contains its own component definitions. Use a relative library path where Pencil supports it and verify the link from the saved feature file.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
