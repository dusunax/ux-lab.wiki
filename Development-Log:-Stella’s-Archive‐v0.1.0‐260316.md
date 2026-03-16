# Development Log

**Project:** Stella's Archive\
**Date:** 2026-03-15 ~ 2016-03-16\
**Version**: 0.1.0

------------------------------------------------------------------------

# 0) Core Improvements

- Reinforced daily routine UX around `EntryPopup`.
- Initialized the i18n, Migration, Code Cleanups
- Redesigned creature status visualization in the active creature panel.

------------------------------------------------------------------------

# 1) Entry Popup / Briefing UX Refinement


## **Mission flow UX**
- Highlight Active creature action affordances when Entry popup is open.

  <img width="861" alt="image" src="https://github.com/user-attachments/assets/232454f2-cbed-45e3-920a-916becc3d9ad" />

- Added Stella comment line.

  <img width="112" alt="image" src="https://github.com/user-attachments/assets/2e764361-d367-49e2-8151-69f375282292" />

------------------------------------------------------------------------

# 2) i18n: Migration, Code Cleanups

- Refined language switch UX with i18n labels and consistent locale handling.
- Removed unnecessary locale prop threading.
- Centralized formatting behavior under i18n-aware defaults.

------------------------------------------------------------------------

# 3) Creature Metric UI Redesign

- Replaced list/bars with reusable visual components.

- `MetricRing.tsx`

  <img width="327" alt="image" src="https://github.com/user-attachments/assets/fa6f6d51-3edc-44b2-b115-64032db0c6a7" />

- `ColorProfile.tsx`

  <img width="439" alt="image" src="https://github.com/user-attachments/assets/2e21a5f2-7e93-4036-bc68-37cf21f64635" />

## Active Lumina

### AS-IS

<img width="379" alt="image" src="https://github.com/user-attachments/assets/838257cf-e02c-4f3a-82a4-0eca3d038086" />

### TO-BE

<img width="507" alt="image" src="https://github.com/user-attachments/assets/4c3a28f7-6001-4533-8c99-345f9d0d7036" />

## Creature Details

### AS-IS

<img width="924" alt="image" src="https://github.com/user-attachments/assets/07a37ada-d47a-42e7-8001-270f376c2901" />

### TO-BE

<img width="915" alt="image" src="https://github.com/user-attachments/assets/9e924e36-3f6f-4c1a-9d4d-3152236456aa" />

