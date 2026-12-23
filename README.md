# 2048

English | [Chinese](README.zh-CN.md)

A tactile 2048 sliding puzzle plugin for Mira, designed for quick breaks while waiting on agent turns. Runs inside Mira's sandboxed app frame with **zero permissions** and **no network access**.

## Highlights

- **Classic & Daily Challenge**: Play endless Classic 4x4 runs or switch to Daily Challenge, where everyone gets the same deterministic board seed and tile stream for the calendar day, complete with streak tracking.
- **Auto-save & 5-step undo**: Every move persists automatically through `space.storage` (user scope), so closing the tab or restarting Mira brings back your exact board, score, and undo history.
- **Right-bar live status**: Pin 2048 to Mira's right bar (`apps[].status: true`) to glance at your active or best score without switching panes.
- **Native Light & Dark themes**: Follows Mira's live theme switches (`space.ui.onTheme`), pauses background animations when hidden (`space.ui.onVisible`), and scales cleanly from a `340 px` side pane beside a session to a full workbench tab.
- **Keyboard, pointer & sound**: Supports Arrow keys, `WASD`, `HJKL`, click-drag / touch swipe, `Z` / `Cmd+Z` undo, `R` restart, and optional procedural Web Audio marimba sound effects (zero external assets).

## Install in Mira

1. Install **2048** from **Settings -> Plugins -> Mira Plugins**, or add directly via **Add your own -> Add from Git** (`dijkstraplus-ux/tile-2048`).
2. Open **2048** from **Command Palette (`Cmd+K`)**, **Right Bar -> Apps -> Plugin pages**, or pin it to the right bar.

## Local development

```sh
mirasim-publish plugin check .
mirasim-publish plugin dev .
# Unmount when done:
mirasim-publish plugin dev --off
```
