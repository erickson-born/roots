---
name: add-env-var
description: Add or change a configuration setting in this Bedrock project - a new environment variable, a WordPress constant such as WP_MEMORY_LIMIT or WP_DEBUG, an API key or other secret, or a per-environment override. Use when asked to add a setting, config value, constant, env var, feature flag or credential, or when tempted to edit web/wp-config.php or hard-code a secret.
---

# Add a configuration setting

All configuration lives in `config/application.php`, with per-environment overrides in `config/environments/{WP_ENV}.php`. **Never edit `web/wp-config.php`**: it only loads those files. Never call PHP's `define()` for a setting either; use `Config::define()`, so that an environment file can still override the value before `Config::apply()` turns it into a constant.

Run commands from the project root.

## 1. Decide where the value belongs

| The value | Where it goes |
| --- | --- |
| Is the same in every environment and not secret | `Config::define('NAME', value);` in `config/application.php`. No environment variable. |
| Differs by environment type only (for example debugging on in development) | Production value in `config/application.php`, override in `config/environments/development.php` or `staging.php`. No environment variable. |
| Is a secret, or differs per machine or server | An environment variable, read with `env()`. Follow all the steps below. |

There is no `production.php`: `config/application.php` holds the production values, and `WP_ENV` defaults to `production` when unset. Keep environment files small and make them deviate from production as little as possible.

## 2. Add it to `.env.example`

Only for an environment variable. `.env.example` is the committed list of every variable the project reads, so a variable that is missing there is invisible to the next person.

- Use an upper-case name with underscores. Prefix third-party settings with the service name, for example `MAILGUN_API_KEY`.
- Put a **placeholder**, never a real secret, as the value. Use a working default only for non-secret values.
- Add a one-line comment when the name does not explain itself. Comment the line out if the variable is optional, as `WP_DEBUG_LOG` is.

```dotenv
# Transactional email (https://example.com/account/api-keys)
MAILGUN_API_KEY='your-api-key'
```

## 3. Add the real value to `.env`

`.env` is git-ignored and holds the real values for this machine. Add the same line there with the real value. If the user has not given the value, add the line with the placeholder and tell them to fill it in. Do not print secrets from `.env` back in your reply.

`.env.local`, when present, overrides `.env`. Real environment variables set on the server take precedence over both files, which is how production normally gets its values.

## 4. Define the constant

Add a `Config::define()` call to `config/application.php`, under the "Custom Settings" block or next to related settings:

```php
Config::define('MAILGUN_API_KEY', env('MAILGUN_API_KEY'));
```

`env()` converts values, because of the options set at the top of the file:

| In `.env` | PHP receives |
| --- | --- |
| `true`, `false` | booleans |
| `null` | `null` |
| `123` | integer `123` |
| `'quoted text'` | the string without quotes |
| variable not set | `null` |

Choose the default operator on purpose:

- `env('X') ?? 'default'` uses the default only when the variable is **unset**. Use this when `false` or `0` are valid values, as `WP_POST_REVISIONS` does.
- `env('X') ?: 'default'` also replaces `false`, `0` and an empty string. Use it only when those are not meaningful, as `DB_HOST` does.

If the site cannot work without the variable, add its name to a `$dotenv->required([...])` call near the top of `config/application.php`, so that a missing value fails at boot with a clear message instead of later with a confusing one. Do not make optional settings required.

## 5. Override per environment (only when needed)

To give one environment a different value, redefine it in that environment's file. The file is loaded after the definitions in `application.php` and before `Config::apply()`, so the later definition wins:

```php
// config/environments/development.php
Config::define('MAILGUN_API_KEY', env('MAILGUN_API_KEY') ?? 'test-key');
```

An environment file needs `use Roots\WPConfig\Config;` and, if it reads variables, `use function Env\env;` at the top. To support a new environment name, create `config/environments/<name>.php`; it is picked up when `WP_ENV` has that value.

## 6. Use the value in code

Read the **constant**, not the environment variable. Plugin and theme code should not call `env()`: that bypasses the per-environment overrides.

```php
if (defined('MAILGUN_API_KEY') && MAILGUN_API_KEY) {
    // ...
}
```

Theme files are namespaced (`App`); PHP falls back to the global constant, so `MAILGUN_API_KEY` works there unchanged.

## 7. Verify

Load the configuration without WordPress and print the constant. Substitute the name; for a secret, print only whether it is set.

```sh
php -r 'require "vendor/autoload.php"; require "config/application.php"; var_dump(defined("MAILGUN_API_KEY") && MAILGUN_API_KEY !== null);'
```

For a non-secret value, `var_dump(NAME);` shows the converted type, which catches the `'true'` string versus `true` boolean mistake. Then:

```sh
composer lint
git status --short
```

`git status` must show `.env.example` and the `config/` files, and must **not** show `.env`. If the site is running, request the homepage and check that it still returns `200`.

For a final check against Bedrock conventions, the `bedrock-config-reviewer` agent reviews changes to `config/` and `.env` files.

## Changing or removing a setting

- Renaming: change `.env.example`, `.env`, the `Config::define()` call and every use of the constant together. Search with `grep -rn "OLD_NAME" config web/app/themes/sage/app web/app/mu-plugins .env.example`. Tell the user that servers need the renamed variable too.
- Removing: delete it from the same places, including any `required([...])` entry.

## Do not

- Commit a real secret, in `.env.example`, `config/` or anywhere else. If one was committed, tell the user it must be rotated; deleting the line does not remove it from history.
- Store configuration in the database with `update_option()` when it differs per environment. Databases get copied between environments.
- Add a variable to `.env` only. It works on this machine and nowhere else.
