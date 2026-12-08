# akarm13/skills

Personal Agent Skills for restrained UI craft, plain technical writing, pre-ship UI/copy audits, and TanStack Start development.

## Included skills

| Skill | Activation | Purpose | Entry point |
| :--- | :--- | :--- | :--- |
| `make-it-normal` | Auto | Cut unmotivated UI chrome, fake telemetry, context leakage, and generic AI aesthetics while enforcing clean layout, spacing, color, and typography defaults. | [SKILL.md](skills/make-it-normal/SKILL.md) |
| `say-it-normal` | Auto | Write technical explanations, proposals, PRs, status updates, and interface copy in plain, direct human English without losing precision or adding AI tells. | [SKILL.md](skills/say-it-normal/SKILL.md) |
| `is-it-normal` | Manual (`/is-it-normal`) | Run a combined UI and copy sanity audit on a diff, PR, route, or set of files, fix clear slop and defects directly, flag decisions, and re-verify. | [SKILL.md](skills/is-it-normal/SKILL.md) |
| `tanstack-start` | Auto | Build and debug `@tanstack/react-start` apps (`createServerFn`, middleware, server routes, selective SSR, and Vite/Rsbuild wiring). | [SKILL.md](skills/tanstack-start/SKILL.md) |

## Install

### Any agent (`skills` CLI)

```bash
# Pick skills interactively
npx skills add akarm13/skills

# Install all skills globally for all detected agents
npx skills add akarm13/skills --all -g
```

### Claude Code plugin

```text
/plugin marketplace add akarm13/skills
/plugin install akarm13-skills@akarm13-skills
```

## Layout

```text
.
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   ├── is-it-normal/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── make-it-normal/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── say-it-normal/
│   │   ├── SKILL.md
│   │   └── references/
│   └── tanstack-start/
│       ├── SKILL.md
│       └── references/
├── LICENSE
└── README.md
```

## License

MIT
