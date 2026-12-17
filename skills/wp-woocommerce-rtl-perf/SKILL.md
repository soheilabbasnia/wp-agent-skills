---
name: wp-woocommerce-rtl-perf
description: >-
  Field-tested standards for Persian/RTL WordPress, WooCommerce (HPOS, IRT/IRR currency),
  idempotent JavaScript (MutationObserver), CSS logical properties, and real webserver cache
  detection (Apache+Nginx vs LiteSpeed, WP Rocket, advanced-cache.php). Use when building or
  debugging WooCommerce, RTL/Persian UI, frontend JS/CSS, or WordPress caching/performance.
---

# WordPress, WooCommerce, RTL & Performance Standards

Production-tested patterns for **WordPress + WooCommerce + Persian/RTL + Caching** — all implemented cleanly inside the **Child Theme** (`inc/woocommerce.php`, `inc/perf.php`, `assets/css/`, `assets/js/`).

---

## 1. WooCommerce & Persian Store Standards

1. **Check Currency (`IRT` vs `IRR`) Before Price Logic:**
   Always call `get_woocommerce_currency()` before writing free-shipping thresholds, discount rules, or price formatters so amounts are never off by 10x.
2. **HPOS Compatibility (High-Performance Order Storage):**
   Write all order metaboxes and order meta reads/writes using HPOS-safe APIs:
   - Screen ID: `wc_get_page_screen_id( 'shop-order' )` (and `shop_order` post type).
   - Meta access: `$order->get_meta( '_key', true )` and `$order->update_meta_data( '_key', $val ); $order->save();` — never `get_post_meta()` / `update_post_meta()` on orders.
3. **Useful Persian WooCommerce Filters:**
   - Prevent single search result redirect:
     `add_filter( 'woocommerce_redirect_single_search_result', '__return_false' );`
   - Disable order email verification gate when using phone/SMS auth:
     `add_filter( 'woocommerce_order_email_verification_required', '__return_false' );`
4. **EasyLogin (`bigerauth`) `[biger_auth_sms]` Shortcode Trap:**
   - If `[biger_auth_sms]` renders empty, check option `bs_bsAuth_setting['select_style_temp_woo']` — it must not be `'nothing'` (set a valid style like `'temp_zarinpal'`).
   - `do_form_auth_sms()` echoes output instead of returning it; wrap it in `ob_start()` / `ob_get_clean()`.

---

## 2. Persian / RTL CSS & UI Standards

1. **Use CSS Logical Properties:**
   Use `margin-inline-start`, `padding-inline-end`, `inset-inline-start` instead of `margin-left` / `padding-right` / `left`. Avoid nested `padding-inline` on wrappers.
2. **Safe Element Hiding in RTL:**
   **NEVER** use `left: -99999px` (causes horizontal overflow and layout bugs in RTL). Use `display: none !important` (or `clip-path` / `sr-only` without negative `left`).
3. **Horizontal Scroll Hover Clipping (`overflow-x: auto`):**
   Setting `overflow-x: auto` forces browsers to clip `overflow-y`. If cards/buttons inside a horizontal scroll row use negative `translateY`, `scale`, or `box-shadow` on hover, add `padding-top: 12px; padding-bottom: 12px;` to the scroll container so hover states are not clipped.
4. **WooCommerce Pseudo-Element Grid Fix:**
   `.woocommerce-info::before/after` and `.woocommerce-Addresses::before/after` break CSS Grid and Flexbox alignment. Reset them with `content: none; display: none;`.
5. **Numbers, Jalali Dates & LTR Tokens:**
   - Normalize Persian (`۰-۹`) and Arabic (`٠-٩`) digits to ASCII `0-9` **before** running `replace(/\D/g, '')`.
   - Format Jalali dates with `IntlDateFormatter('fa_IR@calendar=persian', ...)` in PHP and `Intl.DateTimeFormat('fa-IR-u-ca-persian', ...)` in JS.
   - Wrap IDs, tracking codes, order numbers, and emails in `dir="ltr"`.

---

## 3. Idempotent JavaScript & `MutationObserver`

1. **Wrap DOM Moves in `DOMContentLoaded`:** Never mutate unmounted DOM nodes at script evaluation time.
2. **Idempotent `MutationObserver` Callbacks:**
   A `MutationObserver` (especially on `document.body`) that unconditionally calls `replaceChild`, `innerHTML`, or `appendChild` triggers an **infinite DOM loop** and freezes the browser.
   - Only process newly added nodes that have not been bound yet (e.g., `node.querySelectorAll('.card:not([data-bound])')`).
   - Mark processed elements with a `data-bound="1"` attribute *before* mutating, and skip if the state has not changed.
3. **Single Unified Card/Grid Logic:** Keep Elementor grids and shortcode archive grids on one shared CSS/JS system rather than duplicating scripts.

---

## 4. Webserver Detection & Full Cache Chain

1. **Never Assume LiteSpeed:**
   Verify the actual webserver stack first (`SERVER_SOFTWARE` / HTTP response headers). On **Apache + Nginx** hosts, LiteSpeed page cache will not activate — use the actual active cache layer (e.g., WP Rocket `rocket_clean_domain()`, `advanced-cache.php`, and `.htaccess` static cache headers).
2. **Purge the Complete Cache Chain:**
   After shipping/discount/style/template changes, clear all relevant layers:
   - Elementor CSS cache (`elementor/clear-cache` or `wp elementor flush-css`)
   - WooCommerce transients (`wc_delete_product_transients()` / `wp wc tool run clear_transients`)
   - Page cache (`rocket_clean_domain()`, `advanced-cache.php`, or host cache)
3. **Automatic Browser Cache Busting:**
   Always pass `filemtime( $path )` as the `$ver` argument to `wp_enqueue_style()` and `wp_enqueue_script()`.
