# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A [Bedrock](https://roots.io/bedrock/) WordPress project (Composer-managed WordPress) with the [Sage](https://roots.io/sage/) starter theme in `web/app/themes/sage`. Locally it runs on PHP's built-in web server with MySQL 8.4 in Docker. Requires PHP ≥ 8.3 (with `mysqli`), Composer, Node ≥ 22.13, and Docker.

## Commands

### Project root

| Task | Command |
| --- | --- |
| Install PHP dependencies (also installs WordPress core into `web/wp`) | `composer install` |
| Start the database | `docker compose up -d --wait` |
| Run the site | `php -S localhost:8000 -t web` |
| Lint (Pint, `per` preset, check only) | `composer lint` |
| Fix lint | `composer lint:fix` |
| Run tests (Pest) | `composer test` |
| Run a single test file | `vendor/bin/pest tests/Feature/ExampleTest.php` |
| Run tests matching a name | `vendor/bin/pest --filter "example"` |
| MySQL shell | `docker compose exec mysql mysql -ubedrock -pbedrock bedrock` |
| Reset the database (deletes data) | `docker compose down -v` |

The site is at <http://localhost:8000>, the admin at <http://localhost:8000/wp/wp-admin>. WP-CLI is configured through `wp-cli.yml` (`path: web/wp`), so run `wp` from the project root.

### Theme (`web/app/themes/sage`)

The theme is a separate Composer and npm project with its own `vendor`, `node_modules` and lock files. None of its build output is committed, so a fresh clone needs all of these before the site renders:

```sh
cd web/app/themes/sage
composer install
npm install
npm run build
```

| Task | Command |
| --- | --- |
| Production asset build | `npm run build` |
| Vite dev server with hot reloading | `APP_URL=http://localhost:8000 npm run dev` |

`APP_URL` must match `WP_HOME` in `.env`. The PHP server must keep running alongside the Vite dev server. After stopping the dev server, run `npm run build` again, otherwise the site fails with "Vite manifest not found".

## Architecture

### Bedrock layout and boot sequence

- `web/` is the document root. WordPress core lives in `web/wp` (Composer-installed, git-ignored), and the content directory is `web/app` instead of `wp-content`. This is why `WP_SITEURL` is `${WP_HOME}/wp` and asset URLs start with `/app/`.
- Request flow: `web/index.php` → WordPress → `web/wp-config.php` → root `vendor/autoload.php` → `config/application.php` → `wp-settings.php`.
- **Never edit `web/wp-config.php`.** All configuration goes in `config/application.php` (production-oriented defaults) with per-environment overrides in `config/environments/{WP_ENV}.php`. Constants are set with `Config::define()` and applied once by `Config::apply()`, so an environment file can redefine a value set earlier in `application.php`.
- Settings come from `.env` (optionally overridden by `.env.local`) and are read with `Env\env()`. `WP_ENV` defaults to `production` when unset. Add new environment variables to `.env.example` as well.

### Plugins and themes are Composer dependencies

- Add plugins and themes to the root `composer.json` from the WP Packages repository (`wp-plugin/*`, `wp-theme/*`). `composer/installers` places them in `web/app/plugins`, `web/app/mu-plugins` or `web/app/themes` according to package type.
- `web/app/plugins/*` and Composer-installed mu-plugin directories are git-ignored. Custom code that should be committed needs a `.gitignore` exception (as was done for single-file mu-plugins and the `sage` theme; the Composer-installed `ipsum` theme is ignored explicitly).
- `web/app/mu-plugins/bedrock-autoloader.php` lets regular plugins placed in `mu-plugins` load as must-use plugins.
- `DISALLOW_FILE_MODS` is on by default, so plugins and themes cannot be installed or updated from the admin outside the `development` environment. The file editor is always disabled.

### Sage theme

Sage runs a Laravel-style application ([Acorn](https://roots.io/acorn/)) inside the theme:

- `functions.php` loads the theme's own `vendor/autoload.php`, boots Acorn with `App\Providers\ThemeServiceProvider`, then includes `app/setup.php` and `app/filters.php`. To add another bootstrap file, add its name to the `collect(['setup', 'filters'])` list there.
- `app/` is PSR-4 autoloaded as the `App\` namespace (theme `composer.json`). Theme supports, menus, sidebars and editor asset wiring are in `app/setup.php`; WordPress filters go in `app/filters.php`.
- Templates are Blade files in `resources/views`, resolved through the normal WordPress template hierarchy (`index.blade.php`, `single.blade.php`, `page.blade.php`, …). They extend `layouts/app.blade.php` and include from `sections/`, `partials/`, `components/` and `forms/`. The theme-root `index.php` only hands off to Blade.
- View composers in `app/View/Composers` supply data to views. Each declares the views it serves in `protected static $views`, and its public methods become variables in those views (for example `App::siteName()` is available in every view as `$siteName`).
- Assets are built by Vite (`vite.config.js`) with Tailwind CSS v4. There are four entry points: `resources/css/app.css` and `resources/js/app.js` for the front end, `resources/css/editor.css` and `resources/js/editor.js` for the block editor. Output goes to `public/build`. The Vite `base` is hard-coded to `/app/themes/sage/public/build/`, so it must change if the theme directory is renamed.
- The `theme.json` that WordPress actually uses is **generated** at `public/build/assets/theme.json` by merging the theme-root `theme.json` with the Tailwind theme (colours, fonts, sizes, radii); a `theme_file_path` filter in `app/setup.php` redirects to it. Edits to the root `theme.json` or to Tailwind theme values only take effect after a rebuild.
- Full-site editing (`block-templates`) and core block patterns are deliberately disabled in `app/setup.php`.

### Tests and lint scope

- Pest tests live in `tests/` at the project root and bootstrap only the root `vendor/autoload.php`. WordPress is not loaded, so tests cannot call WordPress functions without extra setup.
- Root `pint.json` excludes `web/wp`, `web/app/plugins` and Composer-installed themes and mu-plugins. The Sage theme is not excluded, so root `composer lint` covers theme PHP too.

## Commits

Every commit message follows [Conventional Commits](https://www.conventionalcommits.org/): `type(optional scope): description`, for example `feat: add Sage starter theme`. Use the standard types (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`, `perf`, `build`, `ci`), a lower-case type and an imperative description without a trailing full stop. Mark a breaking change with `!` after the type or a `BREAKING CHANGE:` footer.

Pull request titles use the same format. For a pull request with one commit, use that commit's subject line as the title. For several commits, write one Conventional Commits title that describes the whole change.

## Local environment gotchas

- MySQL is published on host port **3307**, not 3306. `DB_HOST` must be `127.0.0.1:3307` (not `localhost`, which makes PHP try a socket).
- "Error locating autoloader" means `composer install` has not been run in the theme directory.
- "Access denied for user 'bedrock'" usually means the connection reached a different MySQL on port 3306.
