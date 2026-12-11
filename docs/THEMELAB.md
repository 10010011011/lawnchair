# ThemeLab (Lawnchair 16-dev fork)

A launcher that applies a whole look (wallpaper, widgets, icons, layout) in one tap, plus Dynamic Island, air gestures, timed tasks and an offline web space.

## Get a build

1. Releases -> `latest` (merged work) or `pr-N` (a branch under test) -> `ThemeLab-debug.apk`.
2. Install. All builds share one signing key, so updates install over the old one and keep your layout.
3. Press Home -> pick this launcher -> Always.

minSdk is 26 (Android 8). Until Stage 1 the app is still labelled "Lawnchair (Debug)".

## ADR-0001: base = Lawnchair 16-dev

Status: Accepted. Date: 2026-12-11. Decider: Arav.

Context: the from-scratch v1 felt like "an app", had no home-screen editing, no drawer options and no real widget hosting. Needs: real default launcher, drag-and-drop grid, real widget hosting, Material 3, active upstream.

| Option | License | Fit | Verdict |
|---|---|---|---|
| Lawnchair 16-dev (Launcher3 + Compose settings) | Apache-2.0 | Every launcher feature exists; daily upstream commits; minSdk 26 | Chosen |
| Kvaesitso | GPL-3.0 | Compose-native, search-first, not a classic free-form workspace (not evaluated in depth) | Not chosen |
| ColorBlendr | GPL-3.0 | Not a launcher; system palette tool built on Shizuku | Technique reference only (reimplement, copy no code) |
| From scratch (v1) | - | Rebuilds everything; failed | Rejected |

Consequences: customization, widgets, folders, drawer and backup come for free. Harder: large codebase (Launcher3 + Quickstep) and upstream merges, so our code lives in its own package and touches upstream files minimally.

## Stages (one PR each, CI green before merge)

| # | Stage | Notes |
|---|---|---|
| 0 | CI, stable signing key, docs | baseline = unmodified Lawnchair |
| 1 | Identity + first run | app name/id, "set as default home" prompt, permission wizard |
| 2 | Theme-pack engine + big clock | `assets/themes/<id>/theme.json`: wallpaper, colors, grid, dock, drawer style, default widgets; large clock at the top of home |
| 3 | Drawer styles | classic drawer / no drawer / side slide tray |
| 4 | Dynamic Island | overlay centered on the camera cutout; media, timer, charging (reference: hrxhit/Dynamic-Island, MIT) |
| 5 | Timed tasks + timer + 2-tab widget | day boundary 05:00, midnight split, week to year history |
| 6 | Air gestures | Jarvis-Air classifier + double volume-press trigger + 5 s camera window |
| 7 | Web space | zero-permission sandboxed WebView, offline CDN cache |
| 8 | Shizuku power mode (optional) | auto-grant a secure setting so accessibility enables itself; system palette overlays |

Shizuku is optional and last. The core never depends on it.

## Rules (humans and AI agents)

1. One stage = one branch `themelab/<stage>` + a PR into `16-dev`. Merge only when the PR build is green (bot comment or check run).
2. New code goes in `lawnchair/src/app/lawnchair/themelab/` (package `app.lawnchair.themelab`), resources prefixed `themelab_`. Edit upstream files only for small hooks and list each hook below.
3. Never edit the `platform_frameworks_libs_systemui` submodule.
4. Pure logic (time boundaries, gesture classifier) gets JVM unit tests.
5. Sync upstream with GitHub "Sync fork" on `16-dev`; resolve conflicts in hook files only.
6. `ci/themelab.p12.b64` is a public debug key, not a secret. Use a private key for any store release.

## Upstream hooks

(none yet)
