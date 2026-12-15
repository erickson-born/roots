---
name: setup
description: Set up this Bedrock/Sage project from a fresh clone, or repair a partly set-up checkout - install root and theme dependencies, create .env with generated salts, start the database, build theme assets, and install WordPress. Use when asked to set up, bootstrap, install or onboard the project, or when .env, vendor/, web/wp/ or the theme build is missing.
---

# Set up the project

Every step is safe to repeat. Check the state first and skip what is already done, so the skill also repairs a half-finished setup. Run commands from the project root unless a step says otherwise.

## 1. Check the tools

```sh
php -v && php -m | grep -i mysqli
composer --version
node -v
docker info --format '{{.ServerVersion}}'
command -v wp || echo "WP-CLI not installed"
```

Required: PHP ≥ 8.3 with the `mysqli` extension, Composer, Node ≥ 22.13, and a running Docker daemon. If one is missing or too old, stop and tell the user what to install. Do not install system tools yourself.

WP-CLI is optional. Remember whether it is present; step 6 depends on it.

## 2. Install root dependencies

```sh
composer install
```

This also installs WordPress core into `web/wp` and the Composer-managed plugins and themes into `web/app`.

## 3. Create `.env`

Skip this step when `.env` exists. **Never overwrite an existing `.env`**: it may hold real credentials. If it exists but still contains `generateme`, replace only those values.

```sh
cp .env.example .env
```

The defaults in `.env.example` already match `docker-compose.yml` (`DB_HOST='127.0.0.1:3307'`, user, password and database all `bedrock`) and set `WP_ENV='development'` and `WP_HOME='http://localhost:8000'`.

Replace each of the eight `generateme` values with its own random string. Generate them locally, one per key:

```sh
php -r 'foreach (["AUTH_KEY","SECURE_AUTH_KEY","LOGGED_IN_KEY","NONCE_KEY","AUTH_SALT","SECURE_AUTH_SALT","LOGGED_IN_SALT","NONCE_SALT"] as $k) echo $k, "=\x27", bin2hex(random_bytes(32)), "\x27\n";'
```

Write the eight lines into `.env` in place of the placeholder lines. Do not print the final `.env` back to the user and do not commit it; `.env` is git-ignored.

## 4. Start the database

```sh
docker compose up -d --wait
```

MySQL is published on host port **3307**. If the command fails because the port is taken, tell the user rather than changing the port, since `DB_HOST` depends on it.

## 5. Install and build the theme

The theme is a separate Composer and npm project, and none of its build output is committed.

```sh
cd web/app/themes/sage
composer install
npm install
npm run build
```

## 6. Install WordPress

Check whether WordPress is already installed in the database:

- With WP-CLI: `wp core is-installed` exits 0 when it is.
- Without WP-CLI: start the site (see the `run-site` skill) and request the homepage. A `302` redirect to `/wp/wp-admin/install.php` means it is not installed.

If it is installed, skip to step 7.

### With WP-CLI

Ask the user for the site title, admin username and admin email if they have not given them. Do not invent an email address. Leave out `--admin_password` so that WP-CLI generates one and prints it; pass that password on to the user once.

```sh
wp core install --url=http://localhost:8000 --title="<title>" --admin_user=<user> --admin_email=<email> --skip-email
wp theme activate sage
```

### Without WP-CLI

Start the site with the `run-site` skill and ask the user to finish these two steps in the browser, because they choose the admin credentials there:

1. Open <http://localhost:8000/wp/wp-admin/install.php> and complete the install form.
2. Go to Appearance → Themes and activate **Sage**.

Mention that installing WP-CLI (`brew install wp-cli`) makes this step and later plugin work scriptable. `wp-cli.yml` is already configured, so `wp` works from the project root.

## 7. Verify

Use the `run-site` skill to start the site and confirm the homepage returns `200` with no error text. Then run the checks:

```sh
composer lint
composer test
```

Report what was done, what was skipped because it already existed, anything the user still has to do in the browser, and the URLs: site <http://localhost:8000>, admin <http://localhost:8000/wp/wp-admin>.

## Starting over

`docker compose down -v` deletes the database and all its data. Run it only when the user explicitly asks to reset the database, and confirm first.
