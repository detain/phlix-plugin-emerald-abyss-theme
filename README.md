# Emerald Abyss Theme for Phlix

A deep oceanic ui-theme plugin for Phlix with teal accents.

## Theme Identity

| Field | Value | Description |
|-------|-------|-------------|
| **ID** | `emerald-abyss` | Theme identifier |
| **Name** | Emerald Abyss | Display name |
| **Extends** | `midnight` | Base theme |
| **Accent** | `#2dd4a8` | Primary teal accent |
| **Dark** | `true` | Dark theme |

### Color Palette

#### Background & Surfaces
- **Background**: `#061009` - Deepest dark (kept clear of the OLED/TV black-crush floor)
- **Surface**: `#0b1913` - Primary surface
- **Surface 2**: `#12251e` - Elevated surface
- **Surface 3**: `#142d25` - Highest elevation
- **Surface Glass**: `rgba(11, 25, 19, 0.65)` - Translucent surface (tracks Surface)
- **Surface Glass Strong**: `rgba(6, 16, 9, 0.85)` - Backdrop variant (tracks Background)

#### Text
- **Text**: `#e8f5f0` - Primary text (bright mint white)
- **Text Muted**: `#8fbcaa` - Secondary text
- **Text Subtle**: `#679a86` - Tertiary text (>= 4.5:1 on bg/surface/surface-2 per R6.5b)
- **Text Faint**: `#62937d` - Hint/placeholder ink - AA-bound on painted grounds (5.52:1 on --bg)
- **Text On Accent**: `#030807` - Ink for text and icons that sit on accent fills

#### Borders
- **Border**: `#1a3329` - Default border
- **Border Subtle**: `#0f211b` - Subtle dividers
- **Border Strong**: `#2a4d3e` - Emphasized borders

### Boundary contrast posture [S-themes-22]

Measured against the seven graded surfaces
`tests/TokenContrastTest.php` grades (the elevation stack, both composited
glass layers, and the input fill), the graded boundary tiers are
`--border` `#1a3329` at 1.08..1.43:1 and `--border-strong` `#2a4d3e` at 1.56..2.05:1;
`--border-subtle` `#0f211b` is inner-separator decoration, pinned only by
the luminance-ramp law. These are decorative hairlines — below WCAG
1.4.11's 3:1 non-text floor on every ground — and deliberately so until
the owner rules on a boundary lift; no shipped hex moves here.

Where the host paints it: phlix-ui sets `var(--border)` panel and control
rules and `var(--border-strong)` card and menu outlines (68
`var(--border-strong)` seats across 49 files, measured at phlix-ui f07d5abb23f6, e.g. `MediaCard.vue`,
`UserMenu.vue`, `AuthCard.vue`), while its static contrast lock
`src/tokens/contrast.test.ts` designates `--border*` decorative and grades
no boundary ratio. The theme-side twin carries the duty: every sub-floor
pair is pinned as measured `BOUNDARY_DEBT`, and a `--border-strong` lift
that clears 3:1 reddens that debt law, forcing each row's retirement into
positive law. The luminance ramp subtle < border < strong stays strict
either way.

#### Atmosphere Effects
- **Ambient**: `rgba(45, 212, 168, 0.18)` - Teal ambient glow
- **Vignette**: `rgba(0, 0, 0, 0.65)` - Edge darkening
- **Grain Opacity**: `0.035` - Film grain intensity

### Accent Ramp

| Token | Value |
|-------|-------|
| `--accent` | `#2dd4a8` |
| `--accent-hover` | `#5eead4` |
| `--accent-active` | `#14b8a6` |
| `--accent-soft` | `rgba(45, 212, 168, 0.15)` |
| `--accent-ring` | `rgba(45, 212, 168, 0.50)` |
| `--accent-text` | `#2dd4a8` |

### Legacy Aliases

The five `--color-*` names from `phlix-tokens` `src/css/colors.css` this
theme explicitly overrides, each mirroring its modern token byte-exactly —
a tested law (`tests/TokenContrastTest.php`). The remaining `--color-*`
names the shipped SPA reads stay intentionally unset here and arrive
inherited through `extends: midnight` — re-census 2026-12-02 at `phlix-ui`
origin/master `14eb7ca8` (component-only: exact-form `var(--NAME)` reads in
`phlix-ui`'s `src` tree, `*.vue` / `*.ts`, excluding the
`deadColorTokens.test.ts` pin literals and the dev-only `swatches.html`
page) finds seven of the 18 names now unset (17 before `--color-muted`
joined the declaration via phlix-tokens v0.2.4, adopted by the server
2026-12-12 at `fe194e39` — forwarded by `phlix-ui`'s `themeTokens.ts`, read
by no shipped component) with live readers:
`--color-text-secondary` (8 sites), `--color-primary` (3 shipped-SPA
photo-page sites, plus the dev-only swatch sheet), `--color-error-bg` (2),
`--color-error` (2), and `--color-success`, `--color-warning`,
`--color-info` (1 each). An earlier revision of this list carried only the
five status names and treated `--color-primary` as dev-only — primary
became a shipped-SPA read with the 2026-11-29 photo work, and
`--color-text-secondary` / `--color-error-bg` were missing; the roster now
is census-derived.

| Token | Mirrors | Value |
|-------|---------|-------|
| `--color-bg` | `--bg` | `#061009` |
| `--color-surface` | `--surface` | `#0b1913` |
| `--color-text` | `--text` | `#e8f5f0` |
| `--color-text-muted` | `--text-muted` | `#8fbcaa` |
| `--color-border` | `--border` | `#1a3329` |

## Installation

This package is **not published to Packagist** (its
`repo.packagist.org/p2/detain/phlix-plugin-emerald-abyss-theme.json` metadata
endpoint answers 404, verified 2026-11-12), so a plain

```bash
composer require detain/phlix-plugin-emerald-abyss-theme
```

resolves nothing — and it was never the install route anyway: the Phlix server
does not scan Composer's `vendor/` for plugins. The plugin loader stages
plugins under the server's `var/plugins/` from digest-pinned sources and
verifies the bytes before extracting anything (remote sources without a pin are
refused by design, not by accident).

The supported route is the official plugin catalog — this repo is listed in
[`detain/phlix-plugins`](https://github.com/detain/phlix-plugins) with a pinned
`ref` + `artifactSha256`:

1. Log in as an admin user.
2. Open **Admin → Plugins** (`/app/admin/plugins`).
3. Find **Emerald Abyss Theme** in the catalog and press **Install**.

## After installing: enable, then select

**Installing this plugin changes nothing on its own.** The install step only
stages the code under `var/plugins/`. Two further steps follow, and each one is
a deliberate gate rather than a bug — this is the estate's install ≠ enable
law (documented for the whole family in the
[`phlix-plugin-sample-theme`](https://github.com/detain/phlix-plugin-sample-theme)
README):

1. **An admin enables it.** Enabling is what registers the theme: the loader's
   `enable()` hands this plugin's entry class to the theme registry precisely
   because it implements `Phlix\Theming\ThemeSourceInterface`. Flip the plugin's
   switch in **Admin → Plugins**, or from the `phlix-server` install directory:

   ```bash
   php bin/phlix plugin:enable phlix-plugin-emerald-abyss-theme
   ```

2. **Each member selects it.** An enabled theme is *offered*, never *forced*.
   Every member who wants the look picks **Emerald Abyss** in their own theme
   settings; members who chose something else keep what they had.

Disabling the plugin deregisters the theme ids it contributed.

## Requirements

- PHP 8.3+
- Phlix Server 0.44.0+

## Development

Install dependencies and run the PHPUnit suite (`phpunit.xml`, bootstrapped by `tests/bootstrap.php`):

```bash
composer install
vendor/bin/phpunit --colors=always
```

Static analysis at level 9 over `src/`, `tests/` and `scripts/` — `composer phpstan`
already passes `-c phpstan.neon`, whose `scanDirectories` registers the `dev-stubs/`
contracts. Of those two stubs, only `Phlix\Theming\ThemeSourceInterface` is host-only
(declared by the server, in no Composer package at all); `Phlix\Shared\Plugin\LifecycleInterface`
ships in `detain/phlix-shared` and is stubbed here only for the case where that package
is absent:

```bash
composer phpstan
```

PSR-12 coding standard over `src/`, `tests/`, `dev-stubs/`, and `scripts/`:

```bash
composer phpcs
```

CI (`.github/workflows/test.yml`) runs all three checks on PHP `8.3`, `8.4` and `8.5`, and uploads coverage to Codacy from the `8.3` leg. A dedicated Security Audit job additionally checks the committed lock (runtime and development dependencies) via `scripts/security-audit-check.php`.

## License

MIT License - see [LICENSE](LICENSE) for details.

## Links

- [GitHub Repository](https://github.com/detain/phlix-plugin-emerald-abyss-theme)
- [Phlix](https://github.com/detain/phlix-server)

## Author

Joe Huss <detain@interserver.net>
