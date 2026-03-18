# Stella's Archive - Development Log (from `1bbcfe4` to `HEAD`)

**Date**: 2026-03-18  
**Version**: `0.1.1`  
**Previous Version**: `0.1.0`  
**Base Commit**: `1bbcfe4` (`feat: Creature Metric Display UI Improvement`)  
**Range**: `1bbcfe4` → `fca11f2` (current)

## 0) Summary

The updates after `Creature Metric Display UI Improvement` are centered on:

- game UI improvement
- text readability enhancement
- 3D observatory dependency and light rendering refinement

The main goal was to prioritize key game information in a clearer flow (observe → interact → status) while improving display stability and i18n consistency.

### Included Commits

- `1bbcfe4` `feat: 생명체 metric 출력 UI 개선`
- `ec04c46` `feat: tailwind color extends`
- `3345489` `refactor: color variables를 tailwind.config 기반으로 변경`
- `e24f4cf` `feat(game-stellas-archive): 3D visualization, Three & R3F 의존성 추가`
- `fca11f2` `feat(game-stellas-archive): 3D 관측실 CSS 개선`

## 1) Game UI Improvement

- Reordered the priority of the observatory/action/status areas so the primary game flow is faster to read.
- Adjusted observer target wording to match user intent:
  - `관측 대상` → `고정 관측 대상` (KO)
  - `Observer Target` → `Fixed Observer Target` (EN)
- Aligned header and observer status text for clearer scanning.
- Tuned panel spacing and layout roles so the scene remains primary while controls stay discoverable.

### 4) 3D Dependency Introduction and Lighting/Rendering Refinement

- Introduced a Three.js + React Three Fiber observatory rendering pipeline.
- Rebuilt scene composition for core objects (core sphere, rings/shell, ambient glow).
- Tuned lighting, shadow, and alpha values to prioritize readability over excessive glow.
- Reduced reliance on purely CSS-only rendering for layered effects and aligned 3D elements with theme token-based coloring.


### 2) Observer Creature Label Visual Upgrade

- Changed the lower creature status label in `ObserverPanel` from plain text to a compact research-panel style component.
- Applied `border + inset glow + shadow` to improve contrast against the 3D background.
- Moved the label downward and separated it from action elements to reduce visual overlap.
- Prepared stable locale-based rendering by keeping label text in centralized localization keys

### 5) Style and Theme Consolidation

- Expanded Tailwind color configuration and migrated shared colors into `tailwind.config`-based tokens.
- Reduced hard-coded color dependencies and aligned major UI modules to shared theme semantics.

## Notes

- This scope is primarily a **UI/UX cleanup + display reliability + 3D rendering stabilization** cycle, not a major feature expansion.
- No game state schema changes were introduced; focus remained on interaction clarity and rendering quality.
