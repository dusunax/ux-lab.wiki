# Development Log

**Project:** Stella's Archive\
**Date:** 2024-03-14

<img width="1040" alt="image" src="https://github.com/user-attachments/assets/e7584493-87d6-4680-a6bf-7f7f8f0f482b" />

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

  <img width="800" alt="image" src="https://github.com/user-attachments/assets/5210b540-34da-4ed3-9133-86e60438807e" />

- Implemented:
    - Daily mission completion conditions
    - Reward button behavior
    - Status text updates

------------------------------------------------------------------------

## 4.2 Observation

- `features/observer/ObserverPanel.tsx`  

  <img width="675" height="886" alt="image" src="https://github.com/user-attachments/assets/710897f6-c92d-4cdb-8aa5-5989d57b13aa" />

- `features/observer/ObserverTargetModal.tsx`  
  
  <img width="927" height="370" alt="image" src="https://github.com/user-attachments/assets/5215d783-b349-4364-9f70-d8a734e0bc42" />


------------------------------------------------------------------------

## 4.3 Research Target Details

- `features/roster/ActiveCreaturePanel.tsx`

  <img width="504" height="438" alt="image" src="https://github.com/user-attachments/assets/77a30e1d-d7b0-43b3-99cd-de8f1545aef7" />

- `features/roster/CreatureDetailsModal.tsx`

  <img width="938" height="763" alt="image" src="https://github.com/user-attachments/assets/d25a65ee-3a57-4ba2-ac04-ea458a42573d" />

- `features/roster/RosterPanel.tsx`
- `features/roster/RosterModal.tsx`

  <img width="922" height="587" alt="image" src="https://github.com/user-attachments/assets/961b4eb8-aaaa-41cb-b533-936ea2fda98a" />



------------------------------------------------------------------------

## 4.4 Archive()

- `features/archive/ArchivePanel.tsx`

  <img width="506" height="225" alt="image" src="https://github.com/user-attachments/assets/517a1b7f-b73d-4925-8b83-4c16f0689dba" />

- `features/archive/ArchiveModal.tsx`

  <img width="920" height="275" alt="image" src="https://github.com/user-attachments/assets/6e950502-f6c5-4724-8f6e-a3c576980366" />

------------------------------------------------------------------------

## 4.5 Research Log

- `features/research/ResearchLogPanel.tsx`

  <img width="503" height="341" alt="image" src="https://github.com/user-attachments/assets/585c9b97-fe4a-41e5-ad5f-34036480a98d" />

------------------------------------------------------------------------

# 5) Game HUD / Popup UX Refinement

- **Entry popup**: Mission / signal state UI
    - Status badges
    - Completion indicators
    - Button enable / disable states

    <img width="384" height="627" alt="image" src="https://github.com/user-attachments/assets/8f924f34-a409-4f00-a67e-0228b6d67650" />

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

<img width="1020" height="328" alt="image" src="https://github.com/user-attachments/assets/ecca4e10-6394-4257-880e-29b6f353e55e" />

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
