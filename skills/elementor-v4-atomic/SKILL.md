---
name: elementor-v4-atomic
description: >-
  Production guide for Elementor V4 (Atomic Elements), e-component publishing, e-collection-loop
  custom queries, Atomic_Styles_Manager dynamic CSS recompilation, Design System ordering, and
  revision snapshots. Use when building or debugging Elementor V4 sites, components, collection
  loops, or custom Elementor query hooks.
---

# Elementor V4 (Atomic Elements) — Production Patterns & Traps

Field-tested rules and root-cause fixes for **Elementor V4 Atomic Elements** (`e-component`, `e-collection-loop`, `Atomic_Styles_Manager`, Global Variables, Default Styles, and Global Classes).

> **Mandatory Rule:** Custom CSS, JS, and PHP hooks belong in the **Child Theme** (`inc/elementor.php`, `assets/css/`, `assets/js/`), NEVER in page/widget Custom CSS or `novamira-sandbox/`. See [`wp-child-theme-architecture`](../wp-child-theme-architecture/SKILL.md).

---

## 1. Design System Build Order (Mandatory)

Never start by building pages directly. Follow this exact order:
1. **Global Variables** (colors, typography, spacing, border radii)
2. **Default Styles** (base `body`, `h1`–`h6`, `p`, `a` tags)
3. **Global Classes** (reusable containers, buttons, section headers, cards)
4. **Components (`e-component`)** (header, footer, product card, popups)
5. **Pages** (assemble pages from components and global classes)

- **No Duplicate Inline Styles:** Any style used more than once must become a Global Class or Variable.
- **Font Family at Kit Level:** Define Persian/primary fonts (e.g., `Vazirmatn`, `IRANYekan`) in Kit / Default Styles, not per widget.
- **Default `<a>` Tag Mobile Trap:** Changing `a` tag font-size or display in Default Styles can break header menus, badges, and card links on mobile. Always verify Desktop, Tablet, and Mobile immediately after editing Default Styles.

---

## 2. Snapshot & Rollback Discipline

Before any major change to Global Variables, Default Styles, Global Classes, Header/Footer, Components, or the Homepage:
- Save a lightweight numbered JSON snapshot or revision log in `snapshots/` (e.g., `snapshots/01-after-global-variables.json`, `snapshots/revisions.json` with `undo_revision_id` and notes).
- This guarantees instant rollback if a layout or style change breaks the page.

---

## 3. Critical Elementor V4 Bugs & Exact Fixes

### 3.1. `503 Service Unavailable` / Crash After `</header>` in `e-collection-loop`
- **Root Cause:** In `e-collection-loop`, `elementor/query/{$query_id}` runs **inside `pre_get_posts`**. Calling `get_posts()` or `new WP_Query()` inside that callback re-triggers `pre_get_posts`, causing **infinite recursion** until `lsphp` crashes with `503`.
- **Fix (in Child Theme `inc/elementor.php`):**
  1. **NEVER** call `get_posts()` or `WP_Query` inside `elementor/query/{$query_id}`. Query `$wpdb` directly.
  2. Always guard with a `static $running = false;` flag:
     ```php
     add_action( 'elementor/query/my_custom_query', function ( $query ) {
         static $running = false;
         if ( $running ) {
             return;
         }
         $running = true;
         try {
             global $wpdb;
             // Direct $wpdb query to resolve post IDs, then $query->set( 'post__in', $ids );
         } finally {
             $running = false;
         }
     } );
     ```

### 3.2. Missing Atomic CSS (`local-{id}-frontend-desktop.css`) After `elementor/clear-cache`
- **Root Cause:** When rendering an Elementor V4 Atomic template dynamically (e.g., a product card template via `get_builder_content_for_display()` inside `elementor/frontend/after_render` or a shortcode), `elementor/clear-cache` deletes `local-{id}-frontend-desktop.css`. Calling `Post::create($id)->enqueue()` alone does **not** recompile V4 local atomic CSS.
- **Fix (in Child Theme `inc/elementor.php`):**
  Hook `elementor/frontend/after_enqueue_post_styles` at priority **`5`** (before `Atomic_Styles_Manager::enqueue_styles()` at priority `10`) and trigger `do_action( 'elementor/post/render', $tpl_id );`:
  ```php
  add_action( 'elementor/frontend/after_enqueue_post_styles', function () {
      $tpl_id = 20049; // Dynamic V4 Atomic template ID
      do_action( 'elementor/post/render', $tpl_id );
  }, 5 );
  ```

### 3.3. `e-component` Edits Not Appearing on Live Site
- **Root Cause:** `elementor-manage-elements` saves `e-component` changes as **Draft** only.
- **Fix:**
  - After every `e-component` edit, immediately call `elementor-manage-component` with `action: "publish"`.
  - For regular pages/templates, call `elementor-publish-document`, then `elementor-clear-cache`.

### 3.4. `e-collection-loop-item` Wrapper Mismatch & Double Card Box
- **Root Cause:**
  1. Wrapping a dynamically rendered Elementor card template inside an extra `<div>` (`data-elementor-id="..."`) shifts hierarchical JS/CSS selectors (e.g., `:scope > div > div:last-child p`) by one level, causing duplicate prices or broken hover/wishlist bindings.
  2. Wrapping an Elementor card (which already has its own background, border, padding, and shadow) inside `<article class="ss-prod-card">` on archive pages renders two nested white boxes.
- **Fix:**
  - Unwrap the outer `data-elementor-id="..."` wrapper in the PHP render helper so the card's root element is a direct child of `e-collection-loop-item`.
  - Use a modifier class (e.g., `.prod-card--el`) in the Child Theme CSS to neutralize duplicate box styles on archive grids.

### 3.5. Elementor Pro `Product_Terms` Fatal `WP_Error`
- **Error:** `preg_replace(): Argument #3 ($subject) must be of type array|string, WP_Error given` in `elementor-pro/modules/woocommerce/tags/product-terms.php:77`.
- **Root Cause:** A deleted attribute/taxonomy (e.g., demo `pa_رنگ`) is still referenced by a `woocommerce-product-terms-tag` Dynamic Tag, causing `get_the_term_list()` to return `WP_Error`.
- **Fix:** Either re-register the missing taxonomy temporarily to restore site health, or update the Dynamic Tag in the Elementor template to a valid taxonomy (e.g., `pa_color`).

---

## 4. MCP Tooling Efficiency

- **Check Schemas First:** Call `get-widget-schema` / `elementor-get-widget-schemas` before guessing keys (`flex_gap` not `gap`, `padding` not `_padding`).
- **Batch Compositions:** Use `elementor-build-composition` for multi-layer structures instead of one-by-one element calls.
- **Inspect Textually:** Prefer `elementor-get-page-structure`, `curl`, and REST output over heavy full-page screenshots.
