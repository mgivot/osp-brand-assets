# Olson Superior — Public Brand Assets

Public CDN-served brand assets (logos, icons) for use in **Google Docs reports, branded emails, and anywhere that needs a public image URL**.

> ⚠️ **Public repo.** Only brand/marketing assets that are meant to be seen publicly belong here. **Never** commit anything sensitive (customer data, credentials, internal docs).

## How to use — jsDelivr CDN URLs

Every file is served at a stable, fast CDN URL via [jsDelivr](https://www.jsdelivr.com/):

```
https://cdn.jsdelivr.net/gh/mgivot/osp-brand-assets@main/<path>
```

Example — the primary logo for a white/light background:

```
https://cdn.jsdelivr.net/gh/mgivot/osp-brand-assets@main/logos/Olson_Primary_Black.png
```

(`@main` always serves the latest. Pin to a tag or commit — `@v1`, `@<sha>` — if you ever need a frozen version.)

## Logo suite — which to use

Pick the **color** by background, the **lockup** by context:

| Background | Use color | Example file |
|---|---|---|
| White / light (docs, emails) | **Black** | `logos/Olson_Primary_Black.png` |
| Obsidian / dark | **Ivory** (warm) or **White** | `logos/Olson_Primary_Ivory.png` |

| Lockup | File stem | When |
|---|---|---|
| Primary | `Olson_Primary_*` | Default — headers, report title blocks |
| Secondary | `Olson_Secondary_*` / `Secondary-Flat_*` | Alternate lockup, tighter spaces |
| Badge | `Olson_Badge_*` | Square/emblem contexts |
| Monogram | `Olson_Monogram_*` | Favicons, tiny marks |

Color suffixes: `_Black`, `_Ivory`, `_White`.

## SOP — adding a new asset

1. Drop the file into the right folder (e.g. `logos/` or a new `icons/`, `email/`, `report/` folder). **Use a URL-safe name** — no spaces (use `-` or `_`).
2. `git add . && git commit -m "add <asset>" && git push`
3. The file is live within a minute at `https://cdn.jsdelivr.net/gh/mgivot/osp-brand-assets@main/<path>`.
4. (Optional) If you replaced an existing file and need the CDN to refresh immediately, purge it: `https://purge.jsdelivr.net/gh/mgivot/osp-brand-assets@main/<path>`.

## Source

Logos exported from the Olson Superior brand kit (`stryke-osp/config/olson-superior/brand-assets/logos/`). Brand guide: palette = Obsidian `#211B1B`, Burnt Copper `#9E3223`, Heritage Ivory `#EFEAD4`.
