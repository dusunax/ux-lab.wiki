# Stella's Archive - Development Log (from `1bbcfe4` to `HEAD`)

**Project:** Stella's Archive\
**Date**: 2026-03-16 ~ 2026-03-18\
**Version**: `0.1.1`  

https://github.com/user-attachments/assets/b1b2d2f7-516d-4f57-8804-6cff110d57d8

------------------------------------------------------------------------

## 0) Summary

The updates after `Creature Metric Display UI Improvement` are centered on:

- game UI improvement
- text readability enhancement
- 3D observatory dependency and light rendering refinement

The main goal was to prioritize key game information in a clearer flow (observe → interact → status) while improving display stability and i18n consistency.

- This scope is primarily a **UI/UX cleanup + display reliability + 3D rendering stabilization** cycle, not a major feature expansion.
- No game state schema changes were introduced; focus remained on interaction clarity and rendering quality.

### Included Commits

- `1bbcfe4` `feat: 생명체 metric 출력 UI 개선`
- `ec04c46` `feat: tailwind color extends`
- `3345489` `refactor: color variables를 tailwind.config 기반으로 변경`
- `e24f4cf` `feat(game-stellas-archive): 3D visualization, Three & R3F 의존성 추가`
- `fca11f2` `feat(game-stellas-archive): 3D 관측실 CSS 개선`

------------------------------------------------------------------------

## 1) 3D Dependency Introduction and Lighting/Rendering Refinement

- Introduced a Three.js + React Three Fiber observatory rendering pipeline.
- 3D Objects based on current Lumina's color
  - core sphere
  - rings/shell
  - ambient glow
  - pixelate & size transform animation
- Tuned lighting, emissive, shadow, and alpha values to prioritize readability over excessive glow.
- Add use interactions (Drag and drop, Spring transition, move back to center, rotate on mouse drag)

### development: this way to Refinement =>
<img width="240" src="https://github.com/user-attachments/assets/79986964-62fa-4483-b1a9-1f8d3d30598f" >
<img width="240" src="https://github.com/user-attachments/assets/6f811a4e-41ad-47a3-ace6-5ced86c71bf3" >
<img width="240" src="https://github.com/user-attachments/assets/32d42def-75ba-40eb-acd9-2f19d5664f1a" >
<img width="240" src="https://github.com/user-attachments/assets/91ddf75d-b25f-4d94-94c0-ce58471060f4" >


------------------------------------------------------------------------

## 2) Observer Creature Label Visual Upgrade

- Changed the lower creature status label in `ObserverPanel` from plain text to a compact research-panel style component.
- Applied `inset glow` to improve contrast against the 3D background.
- Moved the label downward and separated it from action elements to reduce visual overlap.
- Prepared stable locale-based rendering by keeping label text in centralized localization keys

------------------------------------------------------------------------

## 3) Style and Theme Consolidation

- Expanded Tailwind color configuration and migrated shared colors into `tailwind.config`-based tokens.
- Reduced hard-coded color dependencies and aligned major UI modules to shared theme semantics.


