# WP Agent Skills Suite (`wp-agent-skills`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![WordPress: 6.0+](https://img.shields.io/badge/WordPress-6.0%2B-21759B.svg)](https://wordpress.org/)
[![Elementor: 4.x / 3.x](https://img.shields.io/badge/Elementor-4.x%20%7C%203.x-92003B.svg)](https://elementor.com/)
[![WooCommerce: HPOS](https://img.shields.io/badge/WooCommerce-HPOS%20Ready-96588A.svg)](https://woocommerce.com/)
[![RTL & LTR Support](https://img.shields.io/badge/Layout-RTL%20%26%20LTR-success.svg)](#)

English | [فارسی](README_FA.md)

A modular, production-hardened suite of **AI Agent Skills** and **mandatory engineering rules** for **WordPress**, **Elementor (V4 Atomic & 3.x)**, **WooCommerce (HPOS)**, and **Novamira** operations. Built for AI coding assistants and autonomous agents (Google Antigravity, Claude Code, Cursor, Codex, and Windsurf).

---

## Mandatory Core Rule: Child-Theme-First (`RULES.md`)

Every project using this suite enforces [`RULES.md`](RULES.md) and [`wp-child-theme-architecture`](skills/wp-child-theme-architecture):
- **ALL custom CSS, JS, HTML templates, and PHP MUST live inside the active Child Theme** (`inc/*.php`, `assets/css/`, `assets/js/`, `template-parts/`).
- **NEVER** put custom CSS on Elementor pages/widgets or inside `html` widgets.
- **NEVER** leave persistent production code inside `wp-content/novamira-sandbox/`.
- **Pre-Flight Dry-Run & Audits:** Always back up (`ZipArchive` to `wp-content/backups/`), lint (`php -l`), check for symbol collisions, run `--dry-run` on DB changes, and run a `curl` HTTP `200` smoke test after deploying.
- **Fatal / MCP-Disconnect Fallback:** If a change triggers `500`/`503` or cuts off MCP/REST access, immediately inspect the site manually via `curl` (`/` & `/?nowprocket` & `/wp-json/`) and logs to report the exact error and rollback path.

---

## Skills Matrix

| Skill | Primary Focus | Runtime / Scope | RTL / Persian |
| :--- | :--- | :--- | :---: |
| [`wp-child-theme-architecture`](skills/wp-child-theme-architecture) | **Mandatory** Child-Theme-First structure, `filemtime()` enqueuing & safe snippet migration | All WordPress Projects | Native |
| [`elementor-v4-atomic`](skills/elementor-v4-atomic) | Elementor V4 Atomic Elements, `e-component` publishing, `e-collection-loop` `$wpdb` queries & `Atomic_Styles_Manager` fixes | Elementor V4+ | Native |
| [`novamira-wp-ops`](skills/novamira-wp-ops) | Safe live-site ops via Novamira (`ZipArchive` backups, `php -l` + `base64`/ZIP deploy, zero persistent sandbox code) | Novamira CLI / MCP | Native |
| [`wp-woocommerce-rtl-perf`](skills/wp-woocommerce-rtl-perf) | WooCommerce HPOS, `IRT`/`IRR` currency checks, RTL logical CSS, idempotent `MutationObserver` & real webserver cache detection | WooCommerce / Perf / RTL | Native |
| [`elementor-template-architect`](skills/elementor-template-architect) | Clean, importable Elementor v4+ JSON template generator | Offline / Standalone | Native |
| [`elementor-mcp`](skills/elementor-mcp) | Live WordPress page building and styling via EMCP Tools v3+ | Live via MCP | Native |
| [`elementor-premium-addons`](skills/elementor-premium-addons) | Pre-built section insertion, advanced widgets & popups via Premium Addons MCP | Live via MCP | Native |
| [`elementor-ops`](skills/elementor-ops) | `_elementor_data` search-replace, cache flushes & accessibility-first QA | WP-CLI + Browser | Native |

---

## Installation & Usage

### For Google Antigravity
```bash
# Workspace-level installation (recommended per project)
mkdir -p .gemini/skills .gemini/rules
cp -r skills/* .gemini/skills/
cp RULES.md .gemini/rules/wp-child-theme-rules.md
```

### For Claude Code
```bash
mkdir -p .claude/skills
cp -r skills/* .claude/skills/
cp RULES.md AGENTS.md
```

### For Cursor, Windsurf, or Custom Agent Frameworks
Reference `RULES.md` and the relevant `skills/*/SKILL.md` files directly in your project's agent instructions.

---

## License

This project is licensed under the [MIT License](LICENSE).
