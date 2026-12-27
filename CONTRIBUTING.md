# Contributing to Intercept Assets

Thanks for contributing to shared Intercept brand and frontend assets (CSS, JS, and related static files).

## Ways to contribute

- Report issues via [GitHub Issues](https://github.com/InterceptIt/assets/issues)
- Improve shared styles, scripts, or organization of static assets
- Keep assets consistent with Intercept product branding

## Development setup

```bash
git clone https://github.com/InterceptIt/assets.git
cd assets
```

### Layout

```
assets/
├── css/   # Shared stylesheets
├── js/    # Shared scripts
└── LICENSE
```

Open or reference files from consuming apps (dashboard, marketing site, docs). Prefer small, reusable pieces over one-off copies.

## Making changes

1. Branch from `main`:
   ```bash
   git checkout -b feat/short-description
   ```
2. Keep naming clear and stable for downstream consumers.
3. Avoid breaking class names or public script APIs without a migration note in the PR.
4. Open a PR against `main`.

### Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`

Example: `fix: correct button focus outline token`.

## Pull requests

- Prefer focused PRs; include before/after notes or screenshots for visual changes.
- Call out any consumers that need coordinated updates.
- Do not commit secrets or large binary files unless they are intentional brand assets.
- Optimize images when adding new media.

## Guidelines

- Prefer CSS variables for colors, spacing, and typography so products stay consistent.
- Keep JS dependency-free unless a shared dependency is explicitly agreed.
- Document new public classes or helpers in the PR description.

## Reporting security issues

Do not open a public issue for security vulnerabilities. Contact maintainers privately.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
