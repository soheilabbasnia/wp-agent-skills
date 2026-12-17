---
name: novamira-wp-ops
description: >-
  Safe WordPress operations, child-theme deployment, backups, and diagnostics using Novamira
  (`novamira` CLI or MCP). Enforces Child-Theme-First deployment (never leaving persistent code in
  wp-content/novamira-sandbox/), ZipArchive backups, php -l linting, base64/ZIP safe transfer,
  snippet deduplication, and strict bandwidth/context discipline.
---

# Novamira WordPress Operations & Safe Deployment

Operational protocol for managing live WordPress sites via **Novamira** (`novamira` CLI / `novamira-*` MCP tools) without syntax corruption, `Cannot redeclare` fatal errors, or sandbox clutter.

> **Mandatory Rule:** `wp-content/novamira-sandbox/` is strictly for **temporary one-off diagnostics** and must be deleted after use. ALL persistent CSS, JS, HTML, and PHP MUST be deployed into the **active Child Theme** (`inc/`, `assets/`, `template-parts/`).

---

## 1. Golden Rules for Live PHP & Theme Edits

1. **Backup Before Every Theme/Code Change:**
   Always create a `ZipArchive` backup of the active child theme in `wp-content/backups/` via `novamira/execute-php` before modifying any theme file.
2. **Never Write Raw PHP Inline in Bash/JSON:**
   Passing PHP through bash strings or JSON payloads corrupts escape sequences (`\"`, `\$`) and causes `ParseError` on live sites.
   - **Step A:** Write the PHP file locally in a scratch/temp path.
   - **Step B:** Validate syntax locally with `php -l <file.php>`.
   - **Step C (Single File):** Transfer via `base64_decode` inside `novamira/execute-php` so not a single character is altered.
   - **Step D (Multi-File / Child Theme Modules):** Package `inc/*.php`, `assets/*`, and `template-parts/*` into a `.zip`, upload via `novamira/create-upload-link`, and extract into `get_stylesheet_directory()` using `ZipArchive`.
3. **Prevent `Cannot redeclare` Fatal Errors:**
   Before extracting `inc/*.php` modules into the child theme, **deactivate or delete** any older Code Snippets, Angie snippets, or `novamira-sandbox/*.php` files that define the same function or class names.
4. **No Persistent Sandbox Code:**
   Remember `novamira/write-file` restricts PHP writes to `wp-content/novamira-sandbox/`. Do **not** treat that restriction as an excuse to leave production features in `novamira-sandbox/`. Use the ZIP + `ZipArchive` or `base64_decode` child-theme deployment flow instead.

---

## 2. Angie / Code Snippets Discipline

- Before publishing any Angie snippet (`angie-publish-snippet`), always run `angie-validate-snippet`.
- Never leave `dev-mode` enabled after testing.
- Consolidate production snippets into the Child Theme's `inc/*.php` modules.

---

## 3. Bandwidth, Context & Inspection Discipline

1. **Strict Pagination:** Never fetch full lists of posts, products, orders, media, or terms. Set `per_page` to `5` or `10` and request only essential fields (`id`, `title`, `status`).
2. **Targeted File Reading:** Never dump large JSON files or logs into context. Use `grep`/`rg` or PHP filters to inspect only the exact lines needed.
3. **Textual Verification First:** Verify live changes via `curl`, REST responses, or DOM/CSS inspection before considering browser screenshots.
4. **Honest Verification:** A `200 OK` response from an API or `execute-php` call does not guarantee visual correctness. Check the rendered frontend output and purge the full cache chain (Elementor CSS + WooCommerce + Page Cache) before reporting done.
