# Intercept Assets

Shared brand and static assets for [Intercept AI](https://github.com/InterceptIt) — CSS, JavaScript, and related frontend resources used across products and sites.

## Contents

```
assets/
├── css/   # Shared stylesheets
├── js/    # Shared scripts
└── LICENSE
```

## Usage

Clone or vendor files into consuming apps (dashboard, marketing, docs). Prefer stable class names and CSS variables so products stay visually consistent.

```bash
git clone https://github.com/InterceptIt/assets.git
```

Reference styles or scripts from your app, for example:

```html
<link rel="stylesheet" href="/path/to/assets/css/your-file.css" />
<script src="/path/to/assets/js/your-file.js"></script>
```

Exact filenames grow as assets are added under `css/` and `js/`.

## Guidelines

- Prefer CSS variables for color, spacing, and typography
- Keep shared JS dependency-free unless agreed across consumers
- Avoid breaking public class or script APIs without a migration note

## Related repositories

| Repo | Role |
|------|------|
| [dashboard](https://github.com/InterceptIt/dashboard) | Product UI |
| [server](https://github.com/InterceptIt/server) | Backend API |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE)
