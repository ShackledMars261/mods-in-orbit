# Mods in Orbit

A mod manager for **MIO: Memories in Orbit**, inspired by [Gale](https://github.com/Kesomannen/gale/tree/master).

> ⚠️ This project is in early development. Expect missing features and breaking changes.

## Built With

- [Tauri](https://tauri.app/) — native desktop shell
- [SvelteKit](https://kit.svelte.dev/) — frontend framework
- [Tailwind CSS](https://tailwindcss.com/) — styling
- [Rust](https://www.rust-lang.org/) — backend logic

## Installation

1. Go to the [Releases](https://github.com/ShackledMars261/mods-in-orbit/releases) page
2. Download the latest installer for your platform (`.exe` or `.msi` for Windows)
3. Run the installer and follow the prompts

The app will notify you when updates are available and can install them automatically.

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS)
- [Yarn](https://yarnpkg.com/)
- [Rust](https://www.rust-lang.org/tools/install) (stable)

### Running locally

```bash
yarn install
yarn tauri dev
```

### Building

```bash
yarn tauri build
```

## Releases

Releases are triggered by pushing a version tag. Before tagging, make sure to bump the version in `package.json`, `src-tauri/tauri.conf.json`, and `src-tauri/Cargo.toml`.

```bash
# 1. Bump version in package.json, src-tauri/tauri.conf.json, and src-tauri/Cargo.toml
# 2. Commit the change
git commit -m "bump version to 1.2.3"

# 3. Tag and push
git tag app-v1.2.3
git push && git push --tags
```

The CI pipeline will build the app, sign the artifacts, and publish a GitHub Release automatically.

## Contributing

Contributions are welcome! Please open an issue before starting work on anything significant so we can discuss the approach first.