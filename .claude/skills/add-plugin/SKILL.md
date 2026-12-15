---
name: add-plugin
description: Add, update or remove a WordPress plugin in this Bedrock project the Composer way. Use when asked to install, add, enable, update, upgrade or remove a plugin or must-use plugin, or to create a custom plugin that is committed to the repository. Do not copy plugin files into web/app/plugins or install from the admin.
---

# Add a plugin

In Bedrock, plugins are Composer dependencies. `web/app/plugins/*` is git-ignored, so a plugin copied in by hand or installed from the admin exists only on one machine and disappears on the next deploy. The record of which plugins the site uses is `composer.json` and `composer.lock`.

Run commands from the project root.

## 1. Decide which case this is

| Case | Go to |
| --- | --- |
| A plugin from the WordPress.org directory | step 2 |
| The same, but it must always be on and impossible to deactivate | step 2, then step 3 |
| A premium or private plugin that is not on WordPress.org | "Premium and private plugins" |
| Custom code written for this project | "Custom plugins" |

## 2. Require the package

The package name is `wp-plugin/<slug>`, where the slug is the last part of the plugin's WordPress.org URL (`wordpress.org/plugins/<slug>/`). If the user gave a display name, confirm the slug before installing: similarly named plugins are common, and the wrong one is a supply-chain risk.

```sh
composer require wp-plugin/<slug>
```

- Let Composer choose the constraint (a caret range on the current version) unless the user asks for a specific version.
- For a tool that is only needed in development, add `--dev`.
- If Composer cannot find the package, the slug is wrong or the plugin is not on WordPress.org. Do not fall back to downloading a zip.

Composer places the plugin in `web/app/plugins/<slug>/`.

## 3. Make it a must-use plugin (only when asked)

A must-use plugin loads on every request and cannot be deactivated in the admin. To install a package there, list it in the `mu-plugins` installer path in the root `composer.json`, **before** the `type:` entry:

```json
"installer-paths": {
  "web/app/mu-plugins/{$name}/": [
    "wp-plugin/<slug>",
    "type:wordpress-muplugin"
  ],
```

Then run `composer install` again (remove `web/app/plugins/<slug>/` first if step 2 already placed it there). `web/app/mu-plugins/bedrock-autoloader.php` loads plugins from subdirectories of `mu-plugins`, so no loader file is needed. Skip step 4: must-use plugins are always active.

## 4. Activate

Activation is stored in the database, not in the repository, so it has to be repeated on each environment.

- With WP-CLI (`command -v wp`): `wp plugin activate <slug>`
- Without WP-CLI: ask the user to activate it in the admin at <http://localhost:8000/wp/wp-admin/plugins.php>, or see the `run-site` skill if the site is not running.

## 5. Verify

```sh
composer validate
git status --short
```

- Only `composer.json` and `composer.lock` should show as changed. If files under `web/app/plugins/` appear, the `.gitignore` is not covering them; stop and find out why.
- Request the homepage and check for a `200` without "Fatal error" (the `run-site` skill has the command). A plugin can break the site on activation.
- Commit `composer.json` and `composer.lock` together, and only when the user asks for a commit.

For a change that touches `composer.json`, `.gitignore` or `web/app/mu-plugins`, the `bedrock-config-reviewer` agent can check the result against Bedrock conventions.

## Updating and removing

```sh
composer update wp-plugin/<slug>     # update one plugin within its constraint
composer require wp-plugin/<slug>:^3.0   # move to a new major version
composer remove wp-plugin/<slug>     # remove
```

Before removing, deactivate the plugin (`wp plugin deactivate <slug>` or in the admin) so that WordPress runs its deactivation hook. If it was listed in the `mu-plugins` installer path, remove that entry too.

After an update, run `wp core update-db` if the plugin's release notes mention database changes, and check the homepage again.

## Premium and private plugins

These are not in the WP Packages repository. Ask the user how the vendor distributes the plugin before doing anything. The usual options are the vendor's own Composer repository or a private Git repository, each added under `repositories` in `composer.json`. Credentials go in `auth.json`, which is git-ignored; never put a licence key or token in `composer.json`.

## Custom plugins

Custom code is committed, so it needs an exception to the ignore rule.

1. Create `web/app/plugins/<name>/<name>.php` with a standard plugin header, or a single file in `web/app/mu-plugins/` for a small must-use plugin. Single-file mu-plugins are already tracked without an exception.
2. For a plugin directory, add an exception to `.gitignore` right after the `!web/app/plugins/.gitkeep` line:

   ```gitignore
   !web/app/plugins/<name>/
   ```

   For a custom must-use plugin in its own directory, the line is `!web/app/mu-plugins/<name>/`.
3. Check that Git now sees it: `git check-ignore -v web/app/plugins/<name>/<name>.php` should print nothing.
4. Root `pint.json` excludes `web/app/plugins`, so `composer lint` does not cover the new plugin unless an exception is added there as well. Tell the user about this rather than changing lint scope silently.

## Do not

- Install, update or delete plugins from the admin screens. `DISALLOW_FILE_MODS` allows it in `development`, but the change is not recorded in `composer.json`.
- Edit files inside a Composer-installed plugin. The next `composer install` overwrites them. Use hooks from a custom plugin or the theme instead.
- Commit anything under `web/app/plugins/` that came from Composer.
