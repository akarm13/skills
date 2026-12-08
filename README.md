# akarm13/skills

Personal Agent Skills for restrained UI design, plain technical writing, and TanStack Start development.

## Included skills

| Skill | Purpose | Entry point |
| :--- | :--- | :--- |
| `no-ui-slop` | Audit and remove unmotivated chrome, fake telemetry, context leakage, emojis, and generic AI UI aesthetics. | [SKILL.md](skills/no-ui-slop/SKILL.md) |
| `explain-better` | Explain technical concepts in plain, direct English without dropping precision. | [SKILL.md](skills/explain-better/SKILL.md) |
| `tanstack-start` | Build and debug `@tanstack/react-start` apps (`createServerFn`, middleware, server routes, selective SSR, and Vite/Rsbuild wiring). | [SKILL.md](skills/tanstack-start/SKILL.md) |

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
│   ├── explain-better/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── no-ui-slop/
│   │   └── SKILL.md
│   └── tanstack-start/
│       ├── SKILL.md
│       └── references/
├── LICENSE
└── README.md
```

## License

MIT
