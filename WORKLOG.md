# Worklog

This file is the concise cross-device handoff record for humans and AI agents. Read `AGENTS.md` and `AI_README.md` before acting.

## Current state

- Last synchronized: 2026-12-17 (Asia/Shanghai)
- Repository: `endoce/Fav-Cloud`
- Branch: `master`
- Published sites: https://endoce.github.io/Fav-Cloud/, https://fav-cloud.pages.dev/, and https://fav.ydht.net/
- Last functional baseline commit: `99766a0955c03b3de7daab1035e343b8a8188b90`
- Status: `master` is the deployment source for GitHub Pages and Cloudflare Pages
- Handoff authority: `endoce/Fav-Cloud` is independent from `personal-infra-ops`; use this repository's `AGENTS.md`, `AI_README.md`, and `WORKLOG.md` for Fav Cloud work.
- Active work: none
- Blockers: none
- Latest live validation: user reported the online check passed on 2026-10-08; not independently repeated by the agent.

## Current behavior

- Pure static GitHub Pages site with no build step or runtime dependency
- Approved bright four-column desktop card layout, two-column tablet and single-column mobile
- Local name/category/URL search, local brand icons with initial fallbacks
- 45 bookmarks; counts use anchors
- Light theme by default; saved dark preference respected; first-click theme bug fixed
- Eight bookmark categories: WEB 9, AI 5, PROJECTS 6, CLOUD 5, HOSTING 3, MEDIA 5, RESOURCES 5, OTHERS 7 (counts remain automatic in the page)
- GitHub, DMIT, and Tailscale are listed in `HOSTING` (托管与网络)
- iCloud (China) is listed in `CLOUD`
- Eastmoney watchlist is listed in `WEB`
- Resend is listed in `CLOUD`
- RFCHOST and the other four existing `OTHERS` bookmarks retain their markup and order; Thingiverse and MakerWorld are appended
- `OTHERS` changes require explicit user instructions; the maker category and OctoPrint Pi shortcut are removed
- Uptime Kuma is listed in `PROJECTS`
- HomeLab Homepage is listed in `PROJECTS` for use on the family LAN, using the approved B dashboard icon
- CF Chat uses https://chat.ydht.net/ in `PROJECTS`
- CF Notebook uses https://notebook.ydht.net/ in `PROJECTS`
- OpenCode Web UI uses https://code.ydht.net/ in `PROJECTS`
- 信号译码 opens the local bilingual `./text-visualizer.html`; text remains in memory, with only the shared theme preference persisted
- The homepage no longer performs network exit detection.

## External resources

- GitHub Pages: https://endoce.github.io/Fav-Cloud/
- Cloudflare Pages: https://fav-cloud.pages.dev/ (project `fav-cloud`, source `master`, no build command, output directory `/`)
- Cloudflare Pages custom domain: https://fav.ydht.net/ (CNAME `fav` → `fav-cloud.pages.dev`, proxied)
- Resend: https://resend.com/emails
- Uptime Kuma: https://up.ydht.net/
- HomeLab Homepage (family LAN): http://192.168.13.220:3001/
- Former international IP endpoint: https://google-ip.crownpartnersgroup.com/
- Cloudflare Worker: `fav-cloud-ip-check`
- Legacy, currently unused page endpoint: `cn-ip.crownpartnersgroup.com`

Do not delete or reconfigure external resources without explicit user authorization. Do not record credentials or complete personal IP addresses here.

## Known considerations

- The legacy `cn-ip` custom domain may still be bound in Cloudflare even though the page no longer calls it.
- The project intentionally favors speed and simplicity over dashboard-style integrations.
- Direct edits to `master` from multiple devices can conflict. Fetch the latest version before every write.

## Next candidates

The approved redesign and category reorganization are on `master`. The user reported the online check passed on 2026-10-08. The agent did not independently repeat that check. Click analytics are not included.

Future unapproved possibilities:
- selective service-status indicators

Treat these as ideas, not authorized work.

## Handoff protocol

At the start of a new task:

1. Fetch the latest `master`.
2. Read `AGENTS.md`, `AI_README.md`, and this current-state section.
3. Review recent commits relevant to the request.
4. Confirm there is no newer overlapping change.

At the end of a material task:

1. Update the current state above.
2. Add one concise entry under Recent changes.
3. Include the date, outcome, important decision, verification, and commit reference when available.
4. Keep entries factual and omit private chain-of-thought or credentials.

## Recent changes

### 2026-12-17

- Updated the X (Twitter) bookmark to `https://x.com/` and verified the committed HTML. Page commit: `99766a0955c03b3de7daab1035e343b8a8188b90`.

### 2026-11-18 — Remove Linkding bookmark

- Removed Linkding from PROJECTS. Verified that all other links are unchanged; 45 bookmarks remain.
- Page change commit: `39fe2d9c35ea839699bab2a9340ff3c5d08c5bb1`.

### 2026-11-18 — Remove network exit checker

- Removed the homepage panel, styles and request code. Cloudflare and DNS resources were not changed.
- Verified unchanged bookmark markup and valid JavaScript syntax. Page commit: `baf5de1a99e86f155d2d848a98966e6188ec913e`.

### OpenCode bookmark icon

- Replaced the generic server icon with the [official OpenCode Web UI favicon](https://github.com/anomalyco/opencode/blob/dev/packages/app/public/favicon.svg), stored locally as `assets/icons/opencode.svg`.
- Page change commit: `24fd95a7281e3cc02eaeb9a3f4a21aed826720c3`.

### 2026-11-09 — OpenCode Web UI bookmark

- Added OpenCode Web UI (https://code.ydht.net/) to PROJECTS using the existing local server icon.
- Verified one new anchor, 7 PROJECTS links and 46 links across 8 categories. Live deployment and service access were not checked.
- Page change commit: `3c6fd564439d8e498ddeb7921826e917c99a10aa`.

### 2026-10-19 — Remove Wasteland bookmark and add tool icon

- Removed only the 废土终端 bookmark from PROJECTS; the Codex-Web repository is unchanged.
- Added original `assets/icons/text-visualizer.svg`: navy rounded tile with A/a/0/# in the visualizer’s four category colors, matching the existing HomeLab icon style. Updated only the 信号译码 bookmark icon reference.
- Verified 8 categories and 45 anchors, with 6 PROJECTS links; all remaining bookmark markup/order and OTHERS entries are preserved. SVG rendered and inspected locally; live deployment not checked.
- Page change commit: `2aefbc4931e86f905f31180955fdca552c5da0d5`.

### 2026-10-19 — Local bilingual text visualizer

- Added `text-visualizer.html` using the approved bilingual light-card design, dark theme, live character classification, render/clear controls, whitespace markers and a relative home link.
- Adapted the existing Codex-Web tool; normalized CRLF/lone CR newlines and removed remote fonts and the large source favicon dependency. Source repository is unchanged.
- Changed exactly one homepage URL to `./text-visualizer.html`; all other homepage markup, category order, OTHERS entries and 46 anchors are unchanged.
- Passed inline JavaScript syntax and DOM-stub interaction checks: Unicode classification, CRLF/CR/LF, HTML-as-text, live/render/clear/focus, theme persistence and blocked storage. Static checks confirm no upload APIs or remote dependencies.
- Browser visual/mobile checks could not run: Chromium is absent and its download failed in this environment. Live deployment and visual checks remain pending.
- Functional baseline commit: `fc6de50973f4cf42ac62fb64c22189d1312c1f0f`.

### 2026-10-19 — Category position swap

- Swapped PROJECTS (个人项目) and MEDIA (影音媒体): PROJECTS is third and MEDIA sixth in page order.
- Verified every category block and its internal bookmark order are byte-for-byte preserved; 8 categories and 46 links remain. CSS and JavaScript are unchanged. Live deployment was not checked.
- Page change commit: `3bf16079f4da0eedf6e1e0a99b6769a815e84823`.

### 2026-10-19 — Short project labels

- Renamed the two PROJECTS labels to CF Chat and CF Notebook as requested.
- Verified exactly two label changes; URLs, icons, all other markup, 8 categories and 46 links are preserved. Other long names were listed for review only. Live deployment was not checked.
- Page change commit: `370b828a9792c599de9a3554837076623d86303d`.

### 2026-10-10 — Project custom domains

- Updated the Notebook bookmark to https://notebook.ydht.net/ and Azure Chat to https://chat.ydht.net/ as requested.
- Verified exactly two URL substitutions; names, icons, categories, all other page markup and the 46-link total are preserved. Live deployment was not checked for this change.
- Page change commit: `fca89edef9b63d1adf4c0cb126ac1b23871c31a4`.

### 2026-10-10

- Added Cloudflare Quick Notebook to PROJECTS at https://cloudflare-quick-notebook.jinmin-chang.workers.dev/ using the existing local publication icon.
- Verified a single new bookmark, 8 categories and 46 links; all existing markup and OTHERS entries are unchanged. Live deployment was not checked for this addition.
- Page change commit: `f1106aeebe2573311de89ad0de6e7f356084d10b`.

### 2026-10-08 — Category reorganization

- Split CLOUD into 云服务 (Cloudflare, Resend, Oracle Cloud, Azure, iCloud) and 托管与网络 (GitHub, DMIT, Tailscale).
- Removed the maker category and OctoPrint Pi bookmark as requested; appended Thingiverse and MakerWorld to OTHERS without changing its original five entries.
- Recorded the explicit-instruction requirement for future OTHERS changes.
- Verified 8 categories and 45 anchors; all remaining bookmark markup, original OTHERS entries, inline CSS and JavaScript are preserved. The user subsequently reported the online check passed on 2026-10-08; the agent did not independently repeat it.
- Page change commit: `f7311249cf653cc9db75131b344c51062dca7050`.

### 2026-10-08

- Added the Eastmoney self-selected quotes page to `WEB` using the existing local publication icon.
- Page change commit: `954ad481b113309412bd9466958a810c3d558e45`.

### 2026-10-08

- Added iCloud China to `CLOUD` with the local generic cloud-service icon.
- Page change commit: `31288e1ab987c91ae893f00ed97c564b9b61aec1`.

### 2026-10-01 — HomeLab Homepage icon

- Applied the user's selected B dashboard design as the local `assets/icons/homelab-homepage.svg`; no external icon requests or dependencies added.
- Preserved the bookmark port 3001, layout, other icons, and all bookmark URLs.
- Verified the committed SVG and page reference match the approved design; light/dark 25 px previews were reviewed during selection. Live deployment was not checked.
- Page change commit: `dd1d49e5ea2cfe5e3826fe344c9e9413b71cd2af`.

### 2026-10-01

- Updated HomeLab Homepage's family-LAN bookmark port from 3000 to 3001; no server configuration was changed.
- Preserved the existing icon pending the user's choice among three preview designs.
- Verified the page URL change is limited to this bookmark; category order, counts and static architecture are unchanged. LAN service reachability was not tested.
- Page change commit: `e32c02536e2c0f61451e9da46e3eb9affe538221`.

### 2026-09-29

- Added Cloudflare Azure Chat to `PROJECTS`, linking to its Cloudflare Workers deployment.
- Page change commit: `bd14bbed76ef31003df6b43e11705ef0c6515dcc`.

### 2026-09-28

- Replaced the UHDNOW PNG icon reference with a local SVG tile after the existing image failed to display.
- Page change commit: `ad01e79f6703d416f5ed575d05ee233f8d1eebfa`.

### 2026-09-28

- Replaced the generic cloud symbols for Resend, Oracle Cloud, and Azure with distinct local brand icons.
- Added the icon source and license notice; Resend stays legible in dark theme.
- Page change commit: `475bedbe5f8098eb7044648bb49abb4a74c2608f`.

### 2026-09-28

- Added Resend's email service dashboard to `CLOUD`.
- Used the direct Emails dashboard link and the existing cloud service icon; category counts remain automatic.
- Page change commit: `829a7c5bdc18e3605637607d623a8f787f61433d`.

### 2026-09-15

- Added HomeLab Homepage at http://192.168.13.220:3000/ to `PROJECTS` as a family-LAN-only shortcut.
- Used the existing local server icon and preserved automatic link counts.
- Page change commit: `7894d1bdf156350c79ffddb5695d953dece0bf1f`.


### 2026-09-01

- Added the self-hosted Uptime Kuma shortcut https://up.ydht.net/ to `PROJECTS`.
- Verified the HTTPS URL and preserved the automatic category count.
- Page change commit: `183d4a7533d106ef464c1c6636bbf6aa6354c3ed`.


### 2026-09-01

- Established `endoce/Fav-Cloud` as the sole source and cross-device handoff authority for Fav Cloud.
- Retired the former Fav Cloud workspace and target from `personal-infra-ops`; its retained file there is a migration marker only.
- No deployment, Cloudflare resource, DNS, or Worker configuration was changed.
- Documentation commit: `ca3dd66f9fe4cbc242860d12e86ecb0510053b8a`.


### 2026-08-27

- Created Cloudflare Pages project `fav-cloud` from `endoce/Fav-Cloud` branch `master`.
- Deployed the dependency-free static site with no build command and output directory `/`.
- Verified that the page and mainland exit check load successfully at https://fav-cloud.pages.dev/.
- Updated Worker `fav-cloud-ip-check` to allow both `https://endoce.github.io` and `https://fav-cloud.pages.dev`, with `Vary: Origin`.
- Verified both deployments return mainland and Google/international exit data and report split routing as normal.
- Preserved the existing GitHub Pages deployment.
- Replaced the prior `fav.ydht.net` A record (`1.2.4.8`) with Cloudflare Pages' proxied CNAME to `fav-cloud.pages.dev`.
- Extended Worker CORS to permit `https://fav.ydht.net`; verified its dual-exit check also reports split routing as normal.

### 2026-08-26

- Added the cross-device AI handoff system: `AGENTS.md`, `AI_README.md`, and `WORKLOG.md`.
- Moved RFCHOST from `CLOUD` to `OTHERS`.
- Added Tailscale to `CLOUD`, linking to the Machines admin console.
- Functional change commit: `3d4ddfa0ad267d53af14eb9f6fa08b07f5e7084f`.

### 2026-08-04

- Switched mainland-route detection from the Cloudflare Worker hostname to PConline's mainland-hosted JSONP endpoint.
- Retained the Cloudflare Worker for the Google/international route.
- Added explicit reporting for identical versus different exit addresses.
- Documented the updated route-detection architecture.
- Relevant commits: `d323667e76858cf9cb7cdb2ddea8c95c625a23fd`, `f2454f2ff07b9eeb7983b0a8813e5d895c5ad0fe`.

### 2026-08-03

- Added simultaneous mainland and Google/international exit display.
- Created and deployed Cloudflare Worker `fav-cloud-ip-check`.
- Bound `cn-ip.crownpartnersgroup.com` and `google-ip.crownpartnersgroup.com`.
- Relevant commit: `69b839031350aae7ee66bc3656d83b6a54899710`.

### 2026-07-29 to 2026-08-01

- Reorganized all bookmarks into no more than eight categories while preserving `OTHERS`.
- Reworked the page into a modern background-free design with dark mode as the default.
- Fixed HTTPS and language details and added the public README.
- Added Linkding and corrected its displayed name.
- Added the opt-in network status panel.

## 2026-09-08 — Bright navigation redesign

- Implemented the approved mockup within the dependency-free static page. Added responsive cards, Chinese category labels, local search, local SVG icons and text fallbacks, and a collapsed network panel.
- Preserved all links, opt-in endpoint behavior, and masked IP defaults. Changed split-route wording to observed different exits and latency label to query duration.
- Verified original URL order, 8 categories, ID/selector consistency, local icon files, inline JavaScript syntax, and opt-in network invocation. No build step required.
- Delivered as an independent branch/PR; production deployment awaits merge.
