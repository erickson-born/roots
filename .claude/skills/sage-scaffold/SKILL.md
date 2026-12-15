---
name: sage-scaffold
description: Scaffold a new piece of the Sage theme following its conventions - a template for the WordPress hierarchy, a selectable page template, a partial, a section, a Blade component, or a view composer that supplies data to views. Also the single reference for the theme's conventions (escaping, translation, styling, generated theme.json, rebuild and verification). Use when asked to add or create a template, page layout, post-type view, partial, component or view composer in web/app/themes/sage, or before changing existing theme files.
---

# Scaffold a Sage view or view composer

All paths below are relative to the theme, `web/app/themes/sage`. Before writing a file, open the existing file of the same kind that is closest to what you need and follow its structure. The examples here are copied from this theme's own patterns.

## 1. Choose what to create

| The user wants | Create | Section |
| --- | --- | --- |
| A different layout for a kind of request (a post type, an archive, a taxonomy, the front page) | `resources/views/<hierarchy-name>.blade.php` | Hierarchy template |
| A layout editors can pick per page in the admin | `resources/views/template-<name>.blade.php` | Page template |
| Different markup for one post type inside an existing template | `resources/views/partials/content-<...>.blade.php` | Partial |
| A site-wide region such as a header or footer | `resources/views/sections/<name>.blade.php` | Section |
| A reusable piece of UI with parameters | `resources/views/components/<name>.blade.php` | Component |
| Data or logic that a view needs | `app/View/Composers/<Name>.php` | View composer |

Most requests need a view **and** a composer: the view holds markup, the composer holds queries and logic. Do not put `WP_Query`, `get_posts()`, `get_field()` or conditional business logic in a Blade file.

## 2. Create the view

### Hierarchy template

WordPress picks the template by file name, exactly as in a classic theme, with `.blade.php` instead of `.php`: `front-page`, `home`, `single-<post-type>`, `archive-<post-type>`, `taxonomy-<taxonomy>`, `category`, `author`, `404`, and so on. Files go directly in `resources/views`, not in a subfolder.

```blade
@extends('layouts.app')

@section('content')
  @while(have_posts()) @php(the_post())
    @include('partials.page-header')
    @includeFirst(['partials.content-page', 'partials.content'])
  @endwhile
@endsection
```

To show the sidebar, add a `sidebar` section; `layouts/app.blade.php` renders the `<aside>` only when that section exists:

```blade
@section('sidebar')
  @include('sections.sidebar')
@endsection
```

### Page template

Name the file `template-<name>.blade.php` and start it with a Blade comment that holds the template name. WordPress reads that comment to list the template in the editor.

```blade
{{--
  Template Name: Landing Page
--}}

@extends('layouts.app')

@section('content')
  @while(have_posts()) @php(the_post())
    @include('partials.content-page')
  @endwhile
@endsection
```

To offer it for other post types, add a `Template Post Type: post, page` line inside the same comment.

### Partial

`single.blade.php` already looks for a post-type-specific partial before the default one:

```blade
@includeFirst(['partials.content-single-' . get_post_type(), 'partials.content-single'])
```

So for a post type `event`, creating `partials/content-single-event.blade.php` is enough; no template change is needed. The existing `Post` composer serves `partials.content-*`, so `$title` and `$pagination` are available in the new partial without more code.

### Section

Create `resources/views/sections/<name>.blade.php` and include it from `layouts/app.blade.php` with `@include('sections.<name>')`. `$siteName` is available in every view.

### Component

An anonymous Blade component: one file, parameters declared with `@props`, used as `<x-name />`. A file in a subfolder, `components/card/media.blade.php`, is used as `<x-card.media />`.

```blade
@props([
  'title' => null,
  'href' => null,
])

<article {{ $attributes->merge(['class' => 'rounded-lg p-4']) }}>
  @if ($title)
    <h3 class="text-lg font-semibold">{{ $title }}</h3>
  @endif

  {{ $slot }}
</article>
```

Always pass `$attributes->merge([...])` to the root element so callers can add classes and attributes. Use a component when the markup takes parameters and has no WordPress query of its own; use a partial when it renders the current post.

## 3. Create the view composer

Composers in `app/View/Composers` are discovered automatically; there is nothing to register. The class name is free, but name it after what it serves.

```php
<?php

namespace App\View\Composers;

use Roots\Acorn\View\Composer;

class Events extends Composer
{
    /**
     * List of views served by this composer.
     *
     * @var array
     */
    protected static $views = [
        'archive-event',
        'partials.content-single-event',
    ];

    /**
     * Retrieve the event date.
     */
    public function date(): ?string
    {
        return get_post_meta(get_the_ID(), 'event_date', true) ?: null;
    }
}
```

Rules that are easy to get wrong:

- **View names use dots, not slashes, and no extension**: `partials.content-single-event` for `resources/views/partials/content-single-event.blade.php`. `*` is a wildcard: `partials.content-*`, or `'*'` for every view. A wrong name fails silently: the variable is simply undefined in the view.
- **Each public method becomes a variable with the method's name**: `date()` gives `$date`, `siteName()` gives `$siteName`. Keep helper methods `protected` or `private` so they do not leak into the view.
- **In the view, `{{ $date }}` prints the value.** The variable can also be called, `$pagination()`, which `partials/content-page.blade.php` uses in its `@if`.
- **Check for name clashes.** Several composers can serve one view. `Post` already gives `$title` and `$pagination` to `partials.page-header`, `partials.content` and `partials.content-*`, and `App` gives `$siteName` to everything. A second composer that defines the same name on the same view overrides or is overridden without warning.
- **Give methods return types** and return `null` rather than an empty string for "nothing", so views can test with `@if ($value)`.
- Inside a composer, `$this->view->name()` gives the current view name, which `Post::title()` uses to behave differently in the page header.

## 4. Theme rules

These apply to every change in the theme, not only to new files.

- **Escaping.** `{{ $value }}` escapes and is the default. Use `{!! $value !!}` only for HTML that WordPress has already prepared (menu output, `get_the_title()`, pagination links) or that the composer escaped. In attributes that hold URLs, use `{{ esc_url($url) }}`.
- **Translation.** Wrap every user-facing string with the `sage` text domain: `{{ __('Read more', 'sage') }}`.
- **WordPress functions that echo** (`the_content()`, `body_class()`, `wp_head()`) are called with `@php(the_content())`, not inside `{{ }}`.
- **Styling.** Use Tailwind CSS v4 utility classes and existing theme tokens. Add custom CSS to `resources/css/app.css` only when utilities cannot express it.
- **Scripts.** Add behaviour in `resources/js/app.js` or a module it imports. Do not add a new Vite entry point for one component; the four in `vite.config.js` are enough (`resources/css/app.css` and `resources/js/app.js` for the front end, `resources/css/editor.css` and `resources/js/editor.js` for the block editor).
- **Generated `theme.json`.** The `theme.json` WordPress reads is generated at `public/build/assets/theme.json` by merging the theme-root `theme.json` with the Tailwind theme. Never edit the generated file. Edits to the root `theme.json` or to Tailwind theme values only take effect after a rebuild.
- **Build output** goes to `public/build` and is not committed.
- **Vite `base`** is hard-coded to `/app/themes/sage/public/build/` in `vite.config.js`. Do not rename the theme directory without changing it.
- **Leave the theme-root `index.php` alone.** It only hands off to Blade.
- **PHP classes** live in `app/`, PSR-4 autoloaded as `App\`.

## 5. Rebuild and verify

1. **Rebuild assets** when you changed anything under `resources/css` or `resources/js`, the root `theme.json` or `vite.config.js`, or added Tailwind classes in Blade or PHP files. Tailwind only generates CSS for classes it finds in the source files, so a utility class that is new to the theme has no effect until the build runs:

   ```sh
   cd web/app/themes/sage && npm run build
   ```

   When a Vite dev server is running, do not stop it and do not build over it; it serves changes on save. Say in your report that `npm run build` is still needed once it stops.

2. **Lint the PHP** from the project root. This covers theme PHP:

   ```sh
   composer lint
   ```

   Fix reports in your own files with `composer lint:fix`. Pint does not check Blade files.

3. **Look at the page.** If the site is not running, start it with the `run-site` skill. Request a URL that actually uses the new view and check for `200` and no error text:

   ```sh
   curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/<path>
   curl -s http://localhost:8000/<path> | grep -iE 'fatal error|undefined variable|view \[.*\] not found'
   ```

   A page template only renders after a page has been assigned to it in the admin, and a post-type view needs at least one published post of that type. If no such content exists, say that the view could not be checked in the browser rather than reporting it as working.

4. **If the old markup still shows,** the compiled Blade cache is stale. With WP-CLI: `wp acorn view:clear`. Without it, ask before deleting compiled views under `web/app/cache/acorn`.

## Outside this skill

- Registering a custom post type or taxonomy is not a view concern. It needs to exist first (in a custom plugin or a new bootstrap file listed in `functions.php`); ask the user where they want it.
- Theme supports, menus, sidebars and editor asset wiring go in `app/setup.php`; WordPress filters go in `app/filters.php`. To add another bootstrap file, add its name to the `collect(['setup', 'filters'])` list in `functions.php`.
- Full-site editing (`block-templates`) and core block patterns are disabled on purpose in `app/setup.php`. Do not re-enable them unless asked, and do not create files in `templates/`, `parts/` or `patterns/` to work around that.
