# Awesome Cursor Rules

A Chinese-localized edition of [Awesome Cursor Rules](https://github.com/PatrickJS/awesome-cursorrules), with 132 Cursor rule sets across 32 areas including frontend, backend, mobile, AI, and DevOps.

Documentation site: <https://awesome-cursorrules-zh.js.org/>

中文版：[README.md](./README.md)

## What is this?

Cursor reads project-level rule files and uses them to guide AI-generated code. This repository organizes community rules by technology stack and pairs them with Chinese documentation, so they are easy to browse, copy, and adapt.

A rule directory usually contains:

- `.cursorrules`: the legacy single-file format
- `*.mdc`: the newer Cursor rule format
- `README.md`: notes for that rule

## Quick start

```bash
git clone https://github.com/holtwood/awesome-cursorrules-zh.git
cd awesome-cursorrules-zh

# Rules live under docs/rules/, for example:
ls docs/rules/frontend/react/nextjs-typescript
```

Copy the rules you need into your project:

```bash
# Legacy .cursorrules setup
cp docs/rules/frontend/react/nextjs-typescript/.cursorrules /path/to/project/

# Newer .cursor/rules setup
mkdir -p /path/to/project/.cursor/rules
cp docs/rules/frontend/react/nextjs-typescript/*.mdc /path/to/project/.cursor/rules/
```

Then open the project in Cursor. Treat these files as starting points and trim them for your own codebase.

## Rule categories

| Category | Location | Examples |
| --- | --- | --- |
| Frontend | [`docs/rules/frontend/`](./docs/rules/frontend/) | React, Vue, Angular, Svelte, TypeScript |
| Backend | [`docs/rules/backend/`](./docs/rules/backend/) | Node.js, Python, Go, Java, PHP, .NET |
| Mobile | [`docs/rules/mobile/`](./docs/rules/mobile/) | Flutter, React Native, SwiftUI, Compose |
| AI and data | [`docs/rules/ai/`](./docs/rules/ai/), [`docs/rules/data-science/`](./docs/rules/data-science/), [`docs/rules/data/`](./docs/rules/data/) | MLOps, edge AI, Pandas, Spark, Kafka |
| DevOps and cloud | [`docs/rules/devops/`](./docs/rules/devops/), [`docs/rules/cloud/`](./docs/rules/cloud/) | Docker, Kubernetes, Terraform, CI/CD |
| Database and systems | [`docs/rules/database/`](./docs/rules/database/), [`docs/rules/systems/`](./docs/rules/systems/) | Cloud-native databases, C++, Rust |
| Specialized areas | [`docs/rules/blockchain/`](./docs/rules/blockchain/), [`docs/rules/iot/`](./docs/rules/iot/), [`docs/rules/quantum/`](./docs/rules/quantum/) and more | Web3, embedded, quantum computing, biotech |
| General | [`docs/rules/general/`](./docs/rules/general/) | Code style, testing, collaboration habits |

See [`docs/rules/`](./docs/rules/) for the full tree.

## Multi-stack projects

You can use one rule file or split rules by directory:

```text
project/
├── .cursorrules          # shared rules
├── frontend/.cursorrules # frontend rules
└── backend/.cursorrules  # backend rules
```

With the newer format, you can place `.mdc` files from different rule sets together under `.cursor/rules/`. More rules are not always better: conflicting or irrelevant rules add noise.

## Documentation

- [Quick start](https://awesome-cursorrules-zh.js.org/en/getting-started.html)
- [Installation guide](https://awesome-cursorrules-zh.js.org/en/installation-guide.html)
- [Best practices](https://awesome-cursorrules-zh.js.org/en/best-practices.html)
- [Troubleshooting](https://awesome-cursorrules-zh.js.org/en/troubleshooting.html)

## Local maintenance

```bash
npm ci
npm --prefix docs ci

npm run lint        # Markdown lint
npm test            # site structure tests
npm run check       # lint + tests + docs build
```

Documentation changes should update both `docs/zh/` and `docs/en/`.

## Contributing and license

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) first.

This is a localized edition of [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules). License: [MIT](./LICENSE).
