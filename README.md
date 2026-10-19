# Apps & projects site

Plain HTML and CSS served by GitHub Pages, with no build step. Light and dark follow the visitor's setting.

```
index.html                     Home: list of apps and projects
styles.css                     Shared styles
boomerang-it/index.html        Boomerang It support page (App Store "Support URL")
boomerang-it/privacy/index.html Boomerang It privacy policy (App Store "Privacy Policy URL")
```

## Placeholders to replace before launch

| Placeholder | Where |
|---|---|
| `[Developer Name]` | `index.html` (title and heading), `boomerang-it/privacy/index.html` |
| `support@example.com` | Every page (contact links) |

Find them all: `grep -rn "Developer Name\|example.com" .`

## Adding an app or project

1. Make a folder (e.g. `plantime/`) with `index.html` (support) and `privacy/index.html`, copying Boomerang It's pages as a start.
2. Add its `icon.png` (256 px) and `favicon.png` (64 px).
3. Copy one `<li>` in the list on `index.html`.

A privacy policy is per app: each app collects different data.
