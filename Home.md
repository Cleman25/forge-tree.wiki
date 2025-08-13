# Tree Forge Wiki

Welcome to the **Tree Forge** Wiki!  
This documentation will help contributors, maintainers, and users understand how the project works, how to set it up locally, and how to contribute effectively.

---

## 📜 Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Getting Started](#getting-started)
4. [Development Workflow](#development-workflow)
5. [Branching Strategy](#branching-strategy)
6. [Testing](#testing)
7. [Release Process](#release-process)
8. [CI/CD Pipelines](#cicd-pipelines)
9. [Publishing to npm](#publishing-to-npm)
10. [Contributing](#contributing)
11. [License](#license)

---

## Overview

Tree Forge is a modular, high-performance system for generating and managing structured data in hierarchical formats. It provides a robust API, developer tooling, and automated release pipelines.

**Core features:**
- Modular node-based architecture
- Automated release workflows
- CI/CD integration with GitHub Actions
- npm package publishing
- Semantic versioning and prerelease tagging

---

## Architecture
```
tree-forge/
├── src/ # Core source code
├── tests/ # Unit and integration tests
├── package.json # Project metadata and scripts
├── .github/workflows/ # CI/CD workflows
└── docs/ # Additional documentation
```

**Key Technologies:**
- **Node.js** (v20+)
- **TypeScript**
- **npm** for package management
- **GitHub Actions** for CI/CD
- **Jest** or **Vitest** for testing

---

## Getting Started

### 1️⃣ Prerequisites
- Node.js >= 20
- npm >= 9
- Git

### 2️⃣ Clone the repository
```bash
git clone https://github.com/your-org/tree-forge.git
cd tree-forge
```

### 3️⃣ Install dependencies
```bash
npm ci
```

### 4️⃣ Build the project
```bash
npm run build
```

### 5️⃣ Run tests
```bash
npm test
```

## Development Workflow
1. Create a new branch from `staging` for your feature or bug fix:
```bash
git checkout -b feature/my-feature staging
```
2. Make your changes and commit:
```bash
git commit -m "feat: add my new feature"
```
3. Push your branch and open a Pull Request into `staging`.

## Branching Strategy
We use **GitHub Flow** with dedicated staging and main branches:
* `main` → Production-ready code only.
* `staging` → Pre-release integration branch.
* `feature/*` → Individual features or fixes.
* `hotfix/*` → Urgent production fixes.

## Testing
We run automated tests before merging to `staging` or `main`.
```bash
npm run test
```
### Test types:
- Unit tests
- Integration tests
- E2E tests (where applicable)

## Release Process
### Prerelease (RC) to npm:
- Triggered by push to `staging`
- Bumps version with `rc` preid
- Publishes to npm with `next` tag
- Creates GitHub prerelease
### Production Release
- Triggered by push to `main`
- Creates and pushes version tag
- Publishes stable package to npm
- Generates GitHub release notes

## CI/CD Pipelines
We use GitHub Actions workflows:
- **build.yml** → Lint, build, and test.
- **prerelease.yml** → RC builds from `staging`.
- **release.yml** → Stable builds from `main`.

## Publishing to npm
### RC Publish:
```bash
npm publish --tag next
```

### Stable Publish:
```bash
npm publish --access public
```
### Requires:
```bash
export NODE_AUTH_TOKEN=<npm_token>
```

## Contributing
1. Fork the repository
2. Create a feature branch from `staging`
3. Make your changes
4. Submit a PUll Request with a clear description
We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages.

## License
This project is licensed under the **MIT License**.  
See the [LICENSE](https://github.com/Cleman25/tree-forge/blob/main/LICENSE.md) file for details.
