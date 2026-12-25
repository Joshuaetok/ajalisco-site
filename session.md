# Session Log — `restructure`

- **Last Updated:** 2026-12-04
- **GitHub Repository:** `Joshuaetok/ajalisco-site` (public, `main`)
- **Summary:** Ajalisco Production Industries website & GitHub Pages deployment + WordPress careers/shop redesign

<!-- codespaces:start -->
## Where To Run (Codespaces)
- **Run, build, test, serve, render or convert this project in the `Joshuaetok/dev-env` GitHub Codespace, not in Termux.** Termux is only for editing, git and running `claude` / `agy`.
- **Codespace path:** `/workspaces/ajalisco-site` (git: commit + push in Termux, then `cs go .` pulls it there)
- **From this directory in Termux:** `cs up` → `cs go .` → `cs run . "<command>"`
- **Full rules:** `~/dev-env/CODESPACES.md` (also in the `Joshuaetok/dev-env` repo). Added 2026-12-25.
<!-- codespaces:end -->

## What Has Been Done
Ajalisco Production Industries website (`ajalisco-site` on GitHub Pages) + Elementor `home.json`, `shop-banner.txt`, `wordpress-plugin/ajalisco-careers` updates.

### Recent Git Commits
```
50e8700 Fix blog archive/single not being full width: Astra's .ast-container was clipping both
314c43c Fix blog archive/single Elementor templates: wrong Posts widget control keys, broken dynamic tags
4cd0c1d Careers slider: fix nav arrow sizing, add scrollbar hide option
f674719 Add Blog archive and single-post pages
6350028 Careers shortcode: grid mode by default, slider only as an explicit teaser
7445d28 Add a Careers Page selector to the plugin settings
d51344e Elementor export: rebuild Partnership/About/Contact/Careers on native widgets
585f050 Add optional resume/CV upload to careers application form
e1312f8 Add Careers page with role detail/apply modal
b3b2e57 Elementor export: rebuild Partnership, About, Contact on Containers
```

## Session Timeline Summary (Sanitized for Public Repo)
- **Claude Session** (2026-10-18 17:03): Claude Session `5b6217f5-0470-4ceb-85f0-a48096e61662` — GitHub font and button style alignment
- **Claude Session** (2026-11-01 05:54): Claude Session `d0818e23-1cbc-4970-8b34-0491e8a5ca24` — WordPress JSON file upload page
- **Claude Session** (2026-12-03 14:18): Find your loaf on ajaliscogroup.com
- **Agent Session** (2026-10-09 05:23): Check and tell me where you stop
- **Agent Session** (2026-10-16 03:40): Transparent Hero Image Review
- **Agent Session** (2026-11-01 05:48): Website Screenshot Automation Script

## Where Work Stopped & What To Do Next
1. Review `elementor/home.json`, `shop-banner.txt`, and `ajalisco-careers` plugin zip on live `ajaliscogroup.com`.
2. Keep the 3 `assets/*.webp` images intact so `index.html` and GitHub Pages render cleanly.

## Sync & Cleanup Log (2026-12-04)
- Added/updated `session.md` on GitHub so project status, history, and next steps stay tracked directly in the repository.
- Verified public-safe repository contents before pushing.
