---
name: wp-child-theme-architecture
description: >-
  Enforces the mandatory Child-Theme-First architecture for all WordPress and Elementor projects.
  Use whenever writing ANY custom CSS, JS, HTML, or PHP on a WordPress site. Strictly forbids
  putting custom CSS on Elementor pages/widgets, raw HTML/script widgets, or persistent code inside
  wp-content/novamira-sandbox/. Defines modular child-theme layout, filemtime() asset enqueuing,
  safe snippet migration, and backup/linting workflow.
---

# WordPress Child-Theme-First Architecture

**Non-Negotiable Rule:** Every line of custom CSS, JavaScript, HTML template markup, and PHP written for a WordPress site **MUST** live inside the active Child Theme in a clean, modular structure.

---

## 1. Strictly Forbidden Locations (Zero Exceptions)

1. **Elementor Page / Widget Custom CSS & HTML Widgets:**
   - Do **NOT** write custom CSS in Elementor's page settings, container/widget "Custom CSS" boxes, or `<style>` tags inside `html` widgets.
   - Do **NOT** write JavaScript in `<script>` tags inside `html` widgets or `wp_head`/`wp_footer` inline echoes.
   - Use Elementor Global Variables, Default Styles, and Global Classes for native Elementor styling; put all custom CSS/JS in the Child Theme's `assets/css/` and `assets/js/`.

2. **Novamira Sandbox (`wp-content/novamira-sandbox/`):**
   - `novamira-sandbox/` is **only** for ephemeral diagnostic scripts (and must be cleaned up after use).
   - **NEVER** deploy persistent features, performance fixes, WooCommerce hooks, shortcodes, CSS, or JS into `wp-content/novamira-sandbox/`.

3. **Unstructured `functions.php` or Scattered DB Snippets:**
   - Do **NOT** dump hundreds of lines directly into `functions.php`.
   - Do **NOT** leave production logic scattered in Code Snippets / Angie if a Child Theme is active; consolidate into `inc/*.php`.

---

## 2. Standard Modular Child Theme Structure

```text
wp-content/themes/<child-theme>/
├── style.css                  # Theme header only (Parent Template declaration)
├── functions.php              # Clean module loader ONLY (require_once inc/*.php)
├── inc/
│   ├── enqueue.php            # Asset registration & conditional enqueuing
│   ├── helpers.php            # Shared data formatters & utility functions
│   ├── shortcodes.php         # Shortcode callbacks (using ob_start + template-parts)
│   ├── woocommerce.php        # WooCommerce & HPOS customizations
│   ├── elementor.php          # Elementor hooks (query/{id}, Atomic style compilation)
│   └── perf.php               # Defer/cache/optimization hooks
├── assets/
│   ├── css/
│   │   ├── main.css           # Global custom styles (RTL/logical properties)
│   │   └── shop.css           # Page/feature-specific styles (conditionally loaded)
│   └── js/
│       └── main.js            # Idempotent frontend scripts
├── template-parts/
│   └── product-card.php       # Reusable HTML/PHP partials
└── woocommerce/               # WooCommerce template overrides (only when hooks aren't enough)
```

### Clean `functions.php` Loader Pattern
```php
<?php
defined( 'ABSPATH' ) || exit;

$inc_files = [
    'inc/helpers.php',
    'inc/enqueue.php',
    'inc/shortcodes.php',
    'inc/elementor.php',
    'inc/woocommerce.php',
    'inc/perf.php',
];

foreach ( $inc_files as $file ) {
    $path = get_stylesheet_directory() . '/' . $file;
    if ( file_exists( $path ) ) {
        require_once $path;
    }
}
```

### Cache-Busting Enqueue Pattern (`inc/enqueue.php`)
Always use `filemtime()` for `ver` so browser and CDN caches invalidate automatically on every edit:
```php
<?php
defined( 'ABSPATH' ) || exit;

add_action( 'wp_enqueue_scripts', function () {
    $dir = get_stylesheet_directory();
    $uri = get_stylesheet_directory_uri();

    $css = $dir . '/assets/css/main.css';
    if ( file_exists( $css ) ) {
        wp_enqueue_style(
            'child-main',
            $uri . '/assets/css/main.css',
            [],
            (string) filemtime( $css )
        );
    }

    $js = $dir . '/assets/js/main.js';
    if ( file_exists( $js ) ) {
        wp_enqueue_script(
            'child-main',
            $uri . '/assets/js/main.js',
            [],
            (string) filemtime( $js ),
            [ 'in_footer' => true, 'strategy' => 'defer' ]
        );
    }
}, 20 );
```

### Shortcode + Template Part Pattern
Keep HTML out of `inc/*.php` strings and always use `ob_start()` / `ob_get_clean()` (never `echo` directly from a shortcode):
```php
add_shortcode( 'my_feature', function ( $atts ) {
    $atts = shortcode_atts( [ 'limit' => 8 ], $atts, 'my_feature' );
    ob_start();
    get_template_part( 'template-parts/my-feature', null, $atts );
    return ob_get_clean();
} );
```

---

## 3. Pre-Flight Dry-Run, Audits & Safe Deployment Checklist

1. **Verify Active Child Theme:** Confirm `wp_get_theme()->get_stylesheet()` is a child theme. If only a parent theme is active, create and activate a child theme first.
2. **Backup First:** Create a `ZipArchive` backup of the child theme in `wp-content/backups/` before modifying files.
3. **Syntax & Collision Dry-Run:**
   - Run `php -l` on every PHP file before deploying.
   - Guard direct access (`defined( 'ABSPATH' ) || exit;`) and wrap shared helpers in `if ( ! function_exists( '...' ) )`.
   - When moving functions from Code Snippets, Angie, or `novamira-sandbox/` into `inc/*.php`, **disable or delete the old snippet/sandbox file BEFORE activating the new module** to prevent `Cannot redeclare` fatal errors.
4. **Hook & Code Quality Audit:**
   - `elementor/query/{id}` callbacks use `$wpdb` + `static $running = false;` (never `WP_Query`/`get_posts`).
   - Shortcodes use `ob_start()` / `ob_get_clean()` (never raw `echo`).
   - WooCommerce order meta uses HPOS APIs (`$order->get_meta()`, `wc_get_page_screen_id('shop-order')`).
   - `MutationObserver` callbacks are idempotent (`:not([data-bound])`).
5. **Purge Full Cache Chain & Smoke Test:** After deploying CSS/JS/PHP changes, clear Elementor CSS cache, WooCommerce transients (if applicable), and the active page cache (WP Rocket / LiteSpeed / `advanced-cache.php`), then run a `curl` HTTP `200` + error-string check on `/`, key pages, and `/wp-json/`. If REST/MCP disconnects, fall back to manual `curl` & log inspection per `RULES.md`.
