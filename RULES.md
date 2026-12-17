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

## 2. Pre-Flight Dry-Run, Safeguards & Audits (NON-NEGOTIABLE)

Never apply risky changes blindly to a live site. Always pass these gates first:

1. **Backup Gate:** Create a `ZipArchive` backup of the child theme in `wp-content/backups/` before modifying any theme/PHP file, and save a lightweight JSON snapshot in `snapshots/` before editing Elementor Global Styles, Headers, Footers, or Homepages.
2. **Syntax & Symbol Collision Dry-Run:**
   - Run `php -l` locally on every PHP file before uploading/extracting.
   - Grep/check for duplicate function, class, or shortcode names across `inc/*.php`, `functions.php`, and active Code/Angie snippets *before* activating new modules (prevents `Cannot redeclare` fatal errors).
   - Wrap new public helper functions in `if ( ! function_exists( '...' ) )` and guard direct file access with `defined( 'ABSPATH' ) || exit;`.
3. **Database / Search-Replace Dry-Run:** Always run `wp search-replace ... --dry-run --precise` (or preview affected row counts) before executing any DB replacement.
4. **One-Change-at-a-Time (Minimal Blast Radius):** Deploy and verify one logical change at a time instead of bundling unrelated theme, plugin, and Elementor mutations into a single unverified batch.
5. **Post-Change Smoke Audit:** Immediately after any deploy or Elementor publish, run a lightweight HTTP & HTML check (`curl -i -sS -m 10`) on key routes (`/`, `/shop/`, `/wp-json/`) to confirm `HTTP 200`, zero `Fatal error` / `Parse error` / `Uncaught` strings in the output, and that enqueued child-theme CSS/JS assets load with `200`.

---

## 3. Fatal Error & MCP-Disconnect Fallback Protocol

If a change triggers a critical error (`500`, `502`, `503`, white screen) **or** kills WordPress REST / MCP / Novamira access:

1. **Do NOT stop with a vague error.** Immediately inspect the site manually:
   - Run `curl -i -sS -m 10 <site_url>` and `curl -i -sS -m 10 "<site_url>/?nowprocket"` (and `<site_url>/wp-json/`) to capture the exact HTTP status code, headers, and any visible PHP error or truncated HTML point (e.g., cutting off after `</header>`).
   - If SSH / host CLI / log access is available, inspect the last 50 lines of `wp-content/debug.log` / PHP error log, and run `php -l` on recently modified child-theme files.
2. **Report Clearly & Restore:** State the exact HTTP status, failing URL, exact error message/file/line (if observable), the last file/element changed, and the exact rollback target in `wp-content/backups/` or `snapshots/`.

---

## 4. Context, Pagination & Honest Reporting Rules
1. **Publish Elementor components:** After editing `e-component` via MCP, always run `elementor-manage-component` with `action: "publish"`.
2. **Pagination & bandwidth discipline:** Always pass small `per_page` (`5` or `10`) and minimal fields (`id`, `title`, `status`) on MCP/REST queries. Prefer `curl`/REST/DOM text inspection over full-page screenshots.
3. **Honest reporting:** A `200 OK` API response is not proof of visual correctness. Verify the live rendered output before reporting a task complete.
