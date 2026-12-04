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

## Open designs in Pencil

Open the `.pen` file from your local checkout using **File → Open** in Pencil. Start with [`admin.lib.pen`](admin/design-system/admin.lib.pen) for the reusable admin components and shared variables. Open [`reference.pen`](admin/design-system/reference.pen) for editable examples and verification captures. Keep its `captures/` directory beside it so the relative image paths resolve.

For public work, open [`public.lib.pen`](public/design-system/public.lib.pen) for reusable components and [`reference.pen`](public/design-system/reference.pen) for the public website examples. Keep the Pencil files and the repository’s shared asset directories in the checkout so relative references resolve. See the [public design-system guide](public/design-system/README.md) for the source baseline, component inventory and responsive conventions.

The admin reference contains the original library snapshot, and KV-48 contains its own component definitions. Use a relative library path where Pencil supports it and verify the link from the saved feature file.

## Workflow

1. Read the corresponding Linear issue before designing. Record functional decisions in Linear as they are made.
2. Keep one feature file and one canvas per issue. Use the lowercase issue ID as the filename, such as `kv-48.pen`. Group related screens and states together and reuse established components and variables.
3. Review the mockups in Pencil and obtain explicit visual approval. With authorization, publish a versioned Pencil snapshot and attach its share link to the Linear issue. When updating a published snapshot, preserve its existing share URL.
4. Commit related design changes at meaningful, owner-authorized milestones. Keep source files and required assets together, use portable relative paths, and keep temporary exports out of Git.

See [AGENTS.md](AGENTS.md) for the design and review conventions.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
