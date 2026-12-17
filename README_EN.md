<div align="center">

# DOTA 2 Midway of Madness · Hero Pool & Build Guide

[![简体中文](https://img.shields.io/badge/语言-简体中文-253345?style=for-the-badge)](./README.md)
[![English](https://img.shields.io/badge/Language-English-d8b26a?style=for-the-badge)](./README_EN.md)

<br/>

### 👉 Zero Install · Zero Setup · Open Directly in Your Browser 👈

[![🚀 Open Online Now](https://img.shields.io/badge/%F0%9F%9A%80%20Open%20Online%20Now-Ready%20to%20Use-39d387?style=for-the-badge&logo=dota2&logoColor=white)](https://johnnyclaudech.github.io/dota2-midway-antiques/)

**Live URL:** https://johnnyclaudech.github.io/dota2-midway-antiques/

> **Just open the link and play!** Works on desktop and mobile browsers. Your owned/N5/collection marks, pins, souvenir picks, filters, and presets are **auto-saved locally in your own browser** (or synced to `state.json` when running the local `server.py`), so refreshing never loses progress.

</div>

---

## 📖 Overview

An interactive companion guide for the **DOTA 2 Dark Carnival · Midway of Madness** co-op PvE mode:

- **31 Heroes**, each with an independent antique pool and souvenir main/extra pool
- **25 pool antiques + 6 low-tier antiques** with full multi-level recipes, scroll costs, stats, and effects
- **186 souvenirs (184 obtainable)** with effects, stats, and tier-coloured augment affixes
- **Difficulty 5+ recommendations** aggregated from **1,753 public D5+ winning builds**

> Base data version **7026 (2026-12-10)**; high-difficulty aggregates snapshot as of **2026-12-17**. Unofficial fan-made tool.

---

## 🎮 Features

### Top · Collection Bar
- **Heroes Owned X / 31** (free heroes are owned by default; paid heroes can be marked Owned / Locked)
- **Heroes Cleared N5 X / 31**
- **Antiques Crafted X / 22** (achievement rule)
- **Souvenirs Collected X / 184**

### Left · Hero List
- Search (Chinese/English names, antiques, souvenirs), attribute filter, sorting, **only show not-yet-cleared N5**
- Each entry shows only “souvenirs uncollected N”; cleared heroes show an `N5` badge
- Search, filters, and sort state are saved automatically

### Right · Recommendations (high-difficulty aggregates)
- **Build recommendation**: 10-item priority list aggregated from D5+ public winning builds — **top 6 core + next 4 alternates**, with rounded pick rates; tie-broken by large-sample clear performance
- **Filter by souvenir (multi-select)**: top 10 souvenirs by D5+ pick rate; select multiple souvenirs to aggregate builds containing all selected souvenirs with at least 3 samples; low-sample combos fall back to the hero’s general build with a notice; **Default** clears all selections
- **Current souvenir recommended combo**: shown above Core Augments (community tier-list pair / 3M T0·T1 pair / D5+ co-occurrence partner)
- **Core Augments**: top 8 by D5+ winning-build pick rate with percentages
- **Souvenir Combos**: 3M-match T0/T1 double-souvenir combos for 20 heroes; fallback aggregated D5+ combos for the rest
- Wide screens (≥1400px): 4-column build grid on the left + souvenir combos on the right; desktop minimum 1024×640; single-column mobile layout

### Right · Obtainable Pools (hero-specific)
- **Antique pool**: click for full recipe/effects; `✓` crafted mark; `📌` pin (independent per hero, gold highlight)
- **Souvenir pool**: Main / Extra tabs; collected and pinned marks (independent per hero); tier table button (T0 / T1 / T2 / T3 / Trap) next to the tabs
- Optional low-tier antique toggle; click any souvenir for full effects, augments, and tier badge

### Auto-Save & Presets
- All selections auto-save: selected hero, ownership, N5 clears, crafted/pinned antiques, collected/pinned souvenirs, souvenir multi-select, filters/sort, tabs, low-tier toggle, etc.
- Top-right **Config & Save**: multiple named presets, copy/paste JSON backup/restore, two-step progress reset

---

## 💾 Offline Single File (Optional)

- Download [`index.html`](./index.html) from the repo root (~**2.6 MB**, with all CSS/JS/data, **424 local icons**, and the star-guide image embedded)
- **Double-click to open** in any browser — works 100% offline

Local source mode (optional, enables `state.json` mirroring):

```powershell
python server.py
# Open http://127.0.0.1:8765/
```

---

## 📌 Notes

- Recommendations are off-line aggregates of public community data (Midway of Madness public build library, Onyu1551, JOA0O, lightyoruichi, daggeapo, smilewithakash) for reference only.
- Base antique/souvenir/hero data and icons come from miluantujian.com.
- No server-side collection: personal progress stays in your own browser by default.
