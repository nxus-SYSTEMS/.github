## nxus.SYSTEMS

Developer infrastructure for provider-agnostic AI, reasoning engines, and CLI-first automation.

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
| [**nxusKit**](https://github.com/nxus-SYSTEMS/nxusKit) | Provider-agnostic AI SDK for Rust, Go, Python, and C ABI: LLMs, local models, CLIPS rules, Z3 solvers, Bayesian networks, ZEN decision tables, and `nxuskit-cli`. |
| [**nxusKit Examples**](https://github.com/nxus-SYSTEMS/nxusKit-examples) | Production nxusKit examples for Rust, Go, Python, and CLI/Bash: streaming, structured output, provider routing, local models, CLIPS, solvers, Bayesian networks, and ZEN. |
| [**nxusKit Celerat Codex Plugin**](https://github.com/nxus-SYSTEMS/nxus-codex-plugins) | Codex Plugin marketplace that helps Codex implement nxusKit integrations, pick examples, prototype with `nxuskit-cli`, and explain Community vs. Pro boundaries before code changes. |
| [**nxus Docs**](https://github.com/nxus-SYSTEMS/nxus-docs) | Public docs for nxus.SYSTEMS: nxusKit SDK, examples, Codex Plugin guidance, licensing, API references, and CLI/Bash workflows. |

### Codex Plugin

[Install nxusKit Celerat](https://docs.nxus.systems/codex-plugins/install/) using the canonical guide and its published release pin.

Celerat combines integration skills with a bundled local, read-only MCP discovery server for examples and recipes (Python 3.11+). It does not install the SDK. Plugin and SDK versions are independent; the published plugin does not establish SDK v2.0.0 qualification.

### Languages And Surfaces

GitHub's automatic language widgets are intentionally compact: repository pages show byte-weighted Linguist breakdowns, while organization cards and sidebars may surface only primary languages. The public project surface is broader:

- **Rust** - SDK core, wrappers, examples, and native integration work
- **Go** - Go SDK package, service-oriented examples, and CLI-friendly integrations
- **Python** - Python SDK package, automation examples, and rapid prototyping
- **C / C ABI** - native `libnxuskit` boundary used by the language wrappers
- **CLI/Bash** - `nxuskit-cli`, JSON-first smoke tests, setup workflows, and Codex Plugin install paths
- **CLIPS** - rule-engine examples and hybrid validation workflows
- **JavaScript / Astro / MDX** - public documentation site

### Most Used Topics

Core topics across public repositories include:

`nxuskit` · `sdk` · `ai` · `llm` · `cli` · `bash` · `rust` · `go` · `python` · `c-abi` · `clips` · `constraint-solver` · `bayesian-network` · `decision-tables` · `codex` · `codex-plugin` · `examples` · `docs`

For commercial inquiries, use the contact form at [nxus.systems/contact](https://nxus.systems/contact).
