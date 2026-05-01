## nxus.SYSTEMS

Infrastructure for AI providers, reasoning engines, and practical enterprise workflows.

We build developer tools for applications that need more than a single LLM client: provider-agnostic model access, local and cloud inference, rules, solvers, Bayesian reasoning, decision tables, and CLI-first automation.

### Developer Resources

- [Documentation](https://docs.nxus.systems)
- [nxusKit SDK](https://github.com/nxus-SYSTEMS/nxusKit)
- [nxusKit Examples](https://github.com/nxus-SYSTEMS/nxusKit-examples)
- [nxusKit Celerat Codex Plugin](https://github.com/nxus-SYSTEMS/nxus-codex-plugins)
- [Commercial Website](https://nxus.systems)

### Current Public Projects

| Project | Purpose |
|---------|---------|
| [**nxusKit**](https://github.com/nxus-SYSTEMS/nxusKit) | Multi-language SDK for LLM providers, CLIPS rule engines, Z3 constraint solving, Bayesian networks, ZEN decision tables, C ABI, and `nxuskit-cli` workflows. |
| [**nxusKit Examples**](https://github.com/nxus-SYSTEMS/nxusKit-examples) | Production examples across Rust, Go, Python, and CLI/Bash for LLM patterns, rule engines, solvers, Bayesian networks, and decision tables. |
| [**nxusKit Celerat Codex Plugin**](https://github.com/nxus-SYSTEMS/nxus-codex-plugins) | Codex Plugin marketplace that helps Codex implement nxusKit integrations, pick examples, prototype with `nxuskit-cli`, and explain Community vs. Pro boundaries before code changes. |
| [**nxus Docs**](https://github.com/nxus-SYSTEMS/nxus-docs) | Public product documentation hosted at [docs.nxus.systems](https://docs.nxus.systems). |

### Codex Plugin

Install nxusKit Celerat from the public Codex Plugin marketplace repository:

```bash
codex plugin marketplace add nxus-SYSTEMS/nxus-codex-plugins --ref v0.1.0
```

Then install **nxusKit Celerat** from the Codex plugin directory. The v0.1 plugin is skills-only: no MCP server, app connector, lifecycle hook, telemetry, or automatic SDK installer.

### Languages And Surfaces

GitHub's automatic language chart is byte-weighted, so Rust is expected to dominate because the SDK core and many examples are Rust-heavy. The public project surface is broader:

- **Rust** - SDK core, wrappers, examples, and native integration work
- **Go** - Go SDK package, service-oriented examples, and CLI-friendly integrations
- **Python** - Python SDK package, automation examples, and rapid prototyping
- **C / C ABI** - native `libnxuskit` boundary used by the language wrappers
- **CLI/Bash** - `nxuskit-cli`, JSON-first smoke tests, setup workflows, and Codex Plugin install paths
- **CLIPS** - rule-engine examples and hybrid validation workflows
- **JavaScript / Astro / MDX** - public documentation site

### Most Used Topics

Core topics across public repositories include:

`nxuskit` · `sdk` · `ai` · `llm` · `cli` · `rust` · `go` · `python` · `c-abi` · `clips` · `constraint-solver` · `bayesian-network` · `decision-tables` · `codex` · `codex-plugin` · `examples` · `docs`

For commercial inquiries, use the contact form at [nxus.systems/contact](https://nxus.systems/contact).
