<p align="center">
  <a href="https://roots.io/bedrock/">
    <img alt="Bedrock" src="https://cdn.roots.io/app/uploads/logo-bedrock.svg" height="100">
  </a>
</p>

<p align="center">
  <a href="https://packagist.org/packages/roots/bedrock"><img alt="Packagist Installs" src="https://img.shields.io/packagist/dt/roots/bedrock?label=projects%20created&colorB=2b3072&colorA=525ddc&style=flat-square"></a>
  <a href="https://packagist.org/packages/roots/wordpress"><img alt="roots/wordpress Packagist Downloads" src="https://img.shields.io/packagist/dt/roots/wordpress?label=roots%2Fwordpress%20downloads&logo=roots&logoColor=white&colorB=2b3072&colorA=525ddc&style=flat-square"></a>
  <img src="https://img.shields.io/badge/dynamic/json.svg?url=https://raw.githubusercontent.com/roots/bedrock/master/composer.json&label=wordpress&logo=roots&logoColor=white&query=$.require[%22roots/wordpress%22]&colorB=2b3072&colorA=525ddc&style=flat-square">
  <a href="https://github.com/roots/bedrock/actions/workflows/ci.yml"><img alt="Build Status" src="https://img.shields.io/github/actions/workflow/status/roots/bedrock/ci.yml?branch=master&logo=github&label=CI&style=flat-square"></a>
  <a href="https://twitter.com/rootswp"><img alt="Follow Roots" src="https://img.shields.io/badge/follow%20@rootswp-1da1f2?logo=twitter&logoColor=ffffff&message=&style=flat-square"></a>
  <a href="https://github.com/sponsors/roots"><img src="https://img.shields.io/badge/sponsor%20roots-525ddc?logo=github&style=flat-square&logoColor=ffffff&message=" alt="Sponsor Roots"></a>
</p>

<p align="center">WordPress boilerplate with Composer, easier configuration, and an improved folder structure</p>

<p align="center">
  <a href="https://roots.io/bedrock/">Website</a> &nbsp;&nbsp; <a href="https://roots.io/bedrock/docs/installation/">Documentation</a> &nbsp;&nbsp; <a href="https://github.com/roots/bedrock/releases">Releases</a> &nbsp;&nbsp; <a href="https://discourse.roots.io/">Community</a>
</p>

## Support us

Roots is an independent open source org, supported only by developers like you. Your sponsorship funds [WP Packages](https://wp-packages.org/) and the entire Roots ecosystem, and keeps them independent. Support us by purchasing [Radicle](https://roots.io/radicle/) or [sponsoring us on GitHub](https://github.com/sponsors/roots) — sponsors get access to our private Discord.

### Sponsors

<a href="https://carrot.com/"><img src="https://cdn.roots.io/app/uploads/carrot.svg" alt="Carrot" height="90"></a> <a href="https://wordpress.com/"><img src="https://cdn.roots.io/app/uploads/wordpress.svg" alt="WordPress.com" height="90"></a> <a href="https://www.itineris.co.uk/"><img src="https://cdn.roots.io/app/uploads/itineris.svg" alt="Itineris" height="90"></a> <a href="https://kinsta.com/?kaid=OFDHAJIXUDIV"><img src="https://cdn.roots.io/app/uploads/kinsta.svg" alt="Kinsta" height="90"></a> <a href="https://ploi.io/"><img src="https://cdn.roots.io/app/uploads/ploi.svg" alt="Ploi" height="90"></a>

## Overview

Bedrock is a WordPress boilerplate for developers that want to manage their projects with Git and Composer. Much of the philosophy behind Bedrock is inspired by the [Twelve-Factor App](http://12factor.net/) methodology, including the [WordPress specific version](https://roots.io/twelve-factor-wordpress/).

- Better folder structure
- Dependency management with [Composer](https://getcomposer.org)
  - [`roots/wordpress`](https://wp-packages.org/wordpress-core) package for WordPress core
  - [WP Packages](https://wp-packages.org/) repository for WordPress plugins and themes
- Easy WordPress configuration with environment specific files
- Environment variables with [Dotenv](https://github.com/vlucas/phpdotenv)
- Autoloader for mu-plugins (use regular plugins as mu-plugins)

## Getting Started

This sample project runs WordPress with PHP's built-in web server and a MySQL database in Docker. It includes the [Sage](https://roots.io/sage/) starter theme in `web/app/themes/sage`.

### Requirements

- PHP 8.3 or newer with the `mysqli` extension
- [Composer](https://getcomposer.org)
- [Node.js](https://nodejs.org) 22.13 or newer with npm, to build the Sage theme assets
- [Docker](https://www.docker.com/) with Docker Compose

### Setup

1. Install the dependencies:

   ```sh
   composer install
   ```

2. Start the database:

   ```sh
   docker compose up -d --wait
   ```

   MySQL 8.4 is published on host port **3307**, so it does not clash with a MySQL already running on 3306. Data is kept in the `bedrock-mysql-data` volume.

3. Create your environment file:

   ```sh
   cp .env.example .env
   ```

   The defaults already match the Docker database and `http://localhost:8000`. Replace the `generateme` keys and salts with values from <https://roots.io/salts.html>.

4. Install and build the Sage theme:

   ```sh
   cd web/app/themes/sage
   composer install
   npm install
   npm run build
   cd -
   ```

   The theme has its own Composer dependencies (including [Acorn](https://roots.io/acorn/)), separate from the ones in the project root. Its `vendor`, `node_modules` and `public/build` directories are not committed, so this step is needed on every fresh clone.

5. Start the web server:

   ```sh
   php -S localhost:8000 -t web
   ```

6. Open <http://localhost:8000> and complete the WordPress installer. The admin is at <http://localhost:8000/wp/wp-admin>.

7. Activate the theme under **Appearance → Themes → Sage** in the admin.

### Theme development

Sage uses [Blade](https://roots.io/sage/docs/blade-templates/) templates, [Tailwind CSS](https://tailwindcss.com) and [Vite](https://vite.dev). Run these commands from `web/app/themes/sage`:

| Task | Command |
| --- | --- |
| Build assets for production | `npm run build` |
| Start the Vite dev server with hot reloading | `APP_URL=http://localhost:8000 npm run dev` |

`APP_URL` must match `WP_HOME` in `.env`. Keep the PHP web server running alongside the dev server, and run `npm run build` again when you stop it.

| Path in the theme | Contents |
| --- | --- |
| `resources/views` | Blade templates |
| `resources/css`, `resources/js` | Stylesheet and script sources |
| `app` | Theme setup, filters, service providers and view composers |
| `public/build` | Compiled assets (generated) |

See the [Sage documentation](https://roots.io/sage/docs/installation/) for more.

### Database commands

| Task | Command |
| --- | --- |
| Start the database | `docker compose up -d --wait` |
| Stop it and keep the data | `docker compose down` |
| Stop it and delete the data | `docker compose down -v` |
| View the logs | `docker compose logs -f mysql` |
| Open a MySQL shell | `docker compose exec mysql mysql -ubedrock -pbedrock bedrock` |

### Troubleshooting

- **"Error establishing a database connection"**: check that the container is healthy with `docker compose ps`, and that `DB_HOST` in `.env` is `127.0.0.1:3307`. Use `127.0.0.1`, not `localhost` or `0.0.0.0`.
- **"Access denied for user 'bedrock'"**: you are probably reaching another MySQL on port 3306. Make sure `DB_HOST` includes the `:3307` port.
- **Port 3307 is already in use**: change the host side of the port mapping in `docker-compose.yml` (for example `"3308:3306"`) and update `DB_HOST` to match.
- **"Error locating autoloader"** on the site: run `composer install` in `web/app/themes/sage`.
- **"Vite manifest not found"** on the site: run `npm run build` in `web/app/themes/sage`.

For more on Bedrock itself, see the [Bedrock installation documentation](https://roots.io/bedrock/docs/installation/).

## Community

Keep track of development and community news.

- Join us on Discord by [sponsoring us on GitHub](https://github.com/sponsors/roots)
- Join us on [Roots Discourse](https://discourse.roots.io/)
- Follow [@rootswp on Twitter](https://twitter.com/rootswp)
- Follow the [Roots Blog](https://roots.io/blog/)
- Subscribe to the [Roots Newsletter](https://roots.io/subscribe/)
