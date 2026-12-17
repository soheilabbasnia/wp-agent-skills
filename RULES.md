# Mandatory WordPress & Elementor Agent Rules

> **Drop-in Rule File:** Copy or reference this file in any WordPress/Elementor project's `.gemini/rules/`, `AGENTS.md`, or system instructions.

---

## 1. Child-Theme-First Mandate (NON-NEGOTIABLE)

**ALL custom code — CSS, JavaScript, HTML templates, and PHP — MUST be placed inside the active Child Theme in a clean, modular directory structure.**

### Required Child Theme Structure
```text
wp-content/themes/<your-child-theme>/
├── style.css                  # Child theme metadata header (keep minimal)
├── functions.php              # Clean module loader ONLY (require_once inc/*.php)
├── inc/
│   ├── enqueue.php            # wp_enqueue_style / wp_enqueue_script with filemtime()
│   ├── helpers.php            # Shared pure helper functions / classes
│   ├── shortcodes.php         # Shortcode registrations (using template-parts/ + ob_start)
│   ├── woocommerce.php        # WooCommerce & HPOS hooks/filters
│   ├── elementor.php          # Elementor hooks (e.g., query/{id}, Atomic style enqueue)
│   └── perf.php               # Performance, asset defer, cache integration
├── assets/
│   ├── css/                   # Modular CSS files (no inline <style> or page-level CSS)
│   └── js/                    # Modular JS files (no inline <script> in widgets)
├── template-parts/            # Reusable HTML/PHP view partials
└── woocommerce/               # WooCommerce template overrides (if needed)
```

### Strictly Forbidden Practices
1. **NO CSS on Elementor pages/widgets:** Never put custom CSS into Elementor's page-level Custom CSS, widget Custom CSS tabs, or `<style>` tags inside Elementor `html` widgets. Put it in `assets/css/*.css` and enqueue it properly. (Use Elementor Global Variables / Default Styles / Global Classes for visual design tokens; use Child Theme CSS for custom rules.)
2. **NO production code in `wp-content/novamira-sandbox/`:** The Novamira sandbox is strictly for temporary, one-off diagnostic scripts. Never leave persistent features, performance tweaks, hooks, CSS, or JS inside `novamira-sandbox/`.
3. **NO inline `<script>` / HTML-widget hacks:** Never dump JS or layout HTML into Elementor `html` widgets or `wp_head`/`wp_footer` echoes. Put JS in `assets/js/*.js` and HTML views in `template-parts/*.php`.
4. **NO monolithic `functions.php` or duplicate snippets:** Keep `functions.php` as a loader for `inc/*.php`. When migrating from Code Snippets / Angie, deactivate/remove the old snippet *before* activating the `inc/*.php` module to prevent `Cannot redeclare` fatal errors.
5. **If no Child Theme is active:** Create and activate a proper child theme *before* writing any custom code.

---

## 2. Safety, Backup & Verification Rules
1. **Backup before theme edits:** Always create a `ZipArchive` backup of the child theme in `wp-content/backups/` before modifying theme files.
2. **Syntax check before deploy:** Run `php -l` on every PHP file locally before uploading/extracting to a live server.
3. **Publish Elementor components:** After editing `e-component` via MCP, always run `elementor-manage-component` with `action: "publish"`.
4. **Snapshot before structural edits:** Save lightweight JSON snapshots in `snapshots/` before editing Global Variables, Default Styles, Global Classes, headers, footers, or homepages.
5. **Pagination & bandwidth discipline:** Always pass small `per_page` (`5` or `10`) and minimal fields (`id`, `title`, `status`) on MCP/REST queries. Prefer `curl`/REST/DOM text inspection over full-page screenshots.
6. **Honest reporting:** A `200 OK` API response is not proof of visual correctness. Verify the live rendered output before reporting a task complete.
