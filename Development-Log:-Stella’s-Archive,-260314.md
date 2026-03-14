# Development Log

**Project:** Stella's Archive\
**Date:** 2024-03-14

------------------------------------------------------------------------

# 1) Initial Setup and Base Structure

- **Application environment configuration**
    - Organized `app/layout.tsx` and `app/globals.css`
- **Dependency / build / testing infrastructure**
    - Configured:
        - `package.json`
        - `tsconfig.json`
        - `tailwind.config.js`
        - `postcss.config.js`
        - `vitest.config.ts`
        - `vitest.setup.ts`
- **Game state model foundation**
    - Established types, constants, and state creation/load/save logic in `features/game/engine.ts`
    - Current state handling:
        - Local storage snapshot
        - Next-day state update logic
    - Planned change:
        - Database and API integration

------------------------------------------------------------------------

# 2) Game Engine and State Logic

- **Core game type definitions**
    - Defined types for:
        - Creature
        - Emotion
        - RGB
        - Mission
        - Signal
        - Archive
        - Day State
        - Game State
- **Signal / mission generation and state updates**
    - Daily signal generation
    - Daily mission initialization
    - Reward and progression update logic
- **Save / restore resilience**
    - `loadState`
    - `saveState`
    - Invalid payload fallback handling
- **Text / action / emotion labels**
    - Organized:
        - `INTERFACE_TEXT`
        - `ACTION_TEXT`
        - `MISSION_TEXT`
        - `EMOTION_TEXT`
    - Current approach:
        - Multilingual text managed as constants
    - Planned change:
        - Migration to an `i18n` library

------------------------------------------------------------------------

# 3) UI Skeleton and Main Page Integration

- **Core component separation**

```
features/ui/GameHeader.tsx
features/ui/ModalShell.tsx
features/ui/EntryPopup.tsx
features/game/GameHud.tsx
```

- **Page state integration**
    - Unified state management, action handlers, popup routing, panel routing, and data passing in `app/page.tsx`

------------------------------------------------------------------------

# 4) Feature Modules

## 4.1 Missions

- `features/missions/MissionsModal.tsx`
- Test:
    - `features/missions/__tests__/missionsModal.test.tsx`
- Implemented:
    - Daily mission completion conditions
    - Reward button behavior
    - Status text updates

------------------------------------------------------------------------

## 4.2 Observation

- `features/observer/ObserverPanel.tsx`
- `features/observer/ObserverTargetModal.tsx`

------------------------------------------------------------------------

## 4.3 Research Target Details

- `features/roster/ActiveCreaturePanel.tsx`
- `features/roster/CreatureDetailsModal.tsx`
- `features/roster/RosterPanel.tsx`
- `features/roster/RosterModal.tsx`

------------------------------------------------------------------------

## 4.4 Archive

- `features/archive/ArchivePanel.tsx`
- `features/archive/ArchiveModal.tsx`

------------------------------------------------------------------------

## 4.5 Research Log

- `features/research/ResearchLogPanel.tsx`

------------------------------------------------------------------------

# 5) Game HUD / Popup UX Refinement

- **Entry popup**
    - Displays a game state briefing
- **Mission / signal state UI**
    - Status badges
    - Completion indicators
    - Button enable / disable states
- **Accessibility improvements**
    - Button labels
    - `aria-label` usage
    - Status text refinements

------------------------------------------------------------------------

# 6) Documentation and Resource Organization

- Development documents and images organized under the `development`
    directory
- Added to `.gitignore`

------------------------------------------------------------------------

# 7) Unit Testing

- Engine tests
- `GameHud` tests
- UI component tests

------------------------------------------------------------------------

# 8) Tech Stack (Current)

- **Framework / Runtime**
    - Next.js 15.3.8 (React-based app router structure)
    - React 19.1.0 / React DOM 19.1.0
    - TypeScript (via `tsconfig.json`)
- **Styling**
    - Tailwind CSS 3.4.x
    - PostCSS 8.x
- **State and persistence**
    - LocalStorage (client-side state persistence)
    - game engine logic in `features/game/engine.ts`
- **Testing**
    - Vitest 3.2.3
    - @testing-library/react 16.3.0
    - jsdom 22.1.0
    - Node-based browser simulation in Vitest (`environment: "jsdom"`)
- **Tooling**
    - Vite plugin for React (`@vitejs/plugin-react`)
    - Next.js CLI scripts (`dev`, `build`, `start`)
