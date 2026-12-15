# 🧩 Yüz Adım (10x10) — Grid Puzzle Mobile Game (Showcase)

**TR:** Yüz Adım (10x10), Expo ve React Native ile geliştirilmiş; 10x10 ızgara tabanlı stratejik bulmaca mekanikleri, dokunsal geri bildirim (haptics) ve yerel skor takibi sunan bir mobil bulmaca oyunudur.

**EN:** Yüz Adım (10x10) is a 10x10 grid-based puzzle/board mobile game built with Expo and React Native, featuring responsive board mechanics, tactile haptic feedback, and persistent local progress tracking.

> 🔒 **Private Source Code Notice:** Kaynak kodlar ticari/özel nedenlerle gizlidir; teknik mülakat aşamasında paylaşılabilir. / Source code is private and available for review upon request during technical interviews.

---

## ✨ Key Features

- **Interactive 10x10 Board & Cell Mechanics:** Responsive 10x10 puzzle grid with custom cell rendering and live HUD status (`Board`, `Cell`, `Hud`).
- **Custom Game-Logic Engine:** Centralized move validation, scoring rules, and turn progression encapsulated in `useGameLogic`.
- **Tactile Haptic Feedback:** Subtle vibration cues on cell interactions and game milestones powered by `Expo Haptics`.
- **Persistent Score & Game State:** Automatic local saving of scores, high-score records, and game state via `AsyncStorage`.
- **Tabbed Navigation:** Clean multi-screen layout built with `Expo Router` and `React Navigation` bottom tabs.
- **Local Engagement Notifications:** Configurable local reminder notifications managed via `useNotifications` and `Expo Notifications`.

---

## 🛠️ Tech Stack

- **Mobile Framework:** Expo (SDK 54), React Native
- **Navigation:** Expo Router, React Navigation (Bottom Tabs)
- **Languages:** JavaScript & TypeScript
- **Device & Storage APIs:** `Expo Haptics`, `Expo Notifications`, `AsyncStorage`

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    A["Tab Navigation & HUD"] --> B["useGameLogic Engine"]
    B --> C["Board & Cell UI"]
    B --> D["Expo Haptics (Tactile Feedback)"]
    B --> E["AsyncStorage (Score & Game State)"]
    B --> F["Expo Notifications (Engagement Reminders)"]
```

### 📁 Module Overview

- `app/(tabs)/` — Expo Router tabbed screens and navigation layout.
- `src/components/` — Core game interface components (`Board`, `Cell`, `Hud`).
- `src/hooks/` — Custom React hooks encapsulating game rules and notification scheduling (`useGameLogic`, `useNotifications`).
- `src/utils/` — Helper utilities and local storage abstraction (`storage`).
