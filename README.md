# ShedFlow Inventory (React Native)

> Industrial multi-shed warehouse inventory, inter-shed stock transfer, outbound dispatch, and predictive replenishment application built with React Native, Zustand, and offline AsyncStorage persistence.

[![React Native](https://img.shields.io/badge/React%20Native-0.76.5-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Zustand](https://img.shields.io/badge/Zustand-5.0.1-443e38?style=for-the-badge)](https://github.com/pmndrs/zustand)
[![AsyncStorage](https://img.shields.io/badge/Offline-AsyncStorage%202.1.0-38bdf8?style=for-the-badge)](https://react-native-async-storage.github.io/async-storage/)

---

## Table of Contents

1. [Project Overview (Non-Technical)](#1-project-overview-non-technical)
2. [Tech Stack & Dependencies](#2-tech-stack--dependencies)
3. [System Architecture & Data Flow](#3-system-architecture--data-flow)
4. [Complete Codebase Map (File-by-File Reference)](#4-complete-codebase-map-file-by-file-reference)
5. [Getting Started](#5-getting-started)
6. [Testing & Linting](#6-testing--linting)
7. [Developer Editing Guide](#7-developer-editing-guide)

---

## 1. Project Overview (Non-Technical)

### What Problem Does It Solve?
In manufacturing plants and industrial estates, inventory does not sit in a single room. Materials move through distinct physical **sheds** as they are received, fabricated, and shipped:

- **Shed A (Raw Materials):** Receiving and staging area for incoming raw stock (for example, Industrial Steel Girders, Aluminum Alloy Sheets, and Copper Coils 10mm).
- **Shed B (In-Process):** Work-in-progress (WIP) assembly and fabrication floor.
- **Shed C (Finished Goods):** Completed inventory staged and ready for customer fulfillment.
- **Outbound Dispatches:** Client shipments leaving **Shed C**, tracked with buyer name, SKU, quantity, vehicle registration number, and date.

Paper logs and spreadsheets break down on the factory floor—especially in areas with poor cellular or Wi-Fi coverage. **ShedFlow Inventory** gives warehouse operators a dark-themed, offline-capable mobile app to track stock across all sheds, move batches between sheds, record client dispatches, and act on automated stockout warnings.

### Key Features & User Workflows

1. **Shed Matrix (`Overview` / `DashboardScreen`)**
   - Displays a card for each shed (**Shed A**, **Shed B**, **Shed C**) with total unit counts and a per-product quantity breakdown.
   - Shows the **Latest Dispatch Activity** (the 3 most recent client dispatches with buyer, date, vehicle number, and deducted quantity).
   - Automatically loads saved inventory and dispatch data from local device storage when the app opens.

2. **Predictive Shed Optimizer (`Optimizer` / `AIOptimizerScreen`)**
   - Analyzes each SKU's dispatch rate (**Burn Velocity**), **Stockout In** runway (days remaining before hitting a 20-unit safety buffer), **Urgency** badge (`CRITICAL`, `WARNING`, or `HEALTHY`), and **Optimal EOQ** (Economic Order Quantity).
   - Generates prescriptive recommendations when a SKU is running low in Shed C or overstocked in Shed A/C, including one-tap **Auto-Execute Rebalancing Transfer** buttons that move stock immediately.

3. **SKU Registry (`Products` / `InventoryListScreen`)**
   - Lists every tracked product with its SKU badge, full name, and side-by-side stock counts across **Shed A**, **Shed B**, and **Shed C**.

4. **Inter-Shed Stock Transfer (`Transfer` / `TransferScreen`)**
   - Operators pick a product, a **Source Shed (FROM)**, a **Destination Shed (TO)**, and a quantity.
   - Validates that quantity is positive, source and destination sheds are different, and enough stock exists in the source shed before updating balances and saving offline.

5. **Outbound Dispatch Slip (`Dispatches` / `DispatchScreen`)**
   - Operators enter the **Buyer / Client Organization**, pick a finished-goods **SKU** (from Shed C), enter the **Dispatch Quantity**, and enter the **Logistics Vehicle Registration**.
   - Validates that buyer is non-empty, quantity is positive, and **Shed C (Finished Goods)** has enough stock. Deducts the quantity from Shed C, prepends a new dispatch record (`D-XXXX`), and persists the update offline.

---

## 2. Tech Stack & Dependencies

All dependencies below are taken directly from [`package.json`](package.json) (`name: "shed_flow_inventory"`, `version: "1.0.0"`, `private: true`):

| Package | Version | Role in Project |
| :--- | :--- | :--- |
| `react` | `18.3.1` | Core React UI runtime |
| `react-native` | `0.76.5` | Native mobile UI framework (`View`, `Text`, `ScrollView`, `FlatList`, `TextInput`, `TouchableOpacity`, `Alert`, `StatusBar`, `StyleSheet`) |
| `@react-navigation/native` | `^6.1.18` | `NavigationContainer` root navigation context |
| `@react-navigation/bottom-tabs` | `^6.6.1` | `createBottomTabNavigator` powering the 5-tab bottom bar |
| `@react-navigation/stack` | `^6.4.1` | Installed in `package.json` (not currently imported in `App.js` or `src/`) |
| `@react-native-async-storage/async-storage` | `^2.1.0` | Local key-value offline persistence (`@shed_flow_inventory_v1`) |
| `react-native-safe-area-context` | `^4.14.0` | `SafeAreaProvider` wrapper for device safe areas / notches |
| `react-native-screens` | `^3.34.0` | Native screen container peer dependency for React Navigation |
| `zustand` | `^5.0.1` | Lightweight global state store (`create` in `useInventoryStore`) |

> **Note:** No `devDependencies` are declared in [`package.json`](package.json).

---

## 3. System Architecture & Data Flow

ShedFlow Inventory follows a unidirectional client-side architecture with zero backend dependencies:

1. **Navigation Shell (`App.js`)**: Wraps the app in `SafeAreaProvider` and `NavigationContainer`, rendering a dark-themed 5-tab `Tab.Navigator`.
2. **Global State Store (`src/store/inventoryStore.js`)**: `useInventoryStore` (created with Zustand's `create`) holds `sheds`, `products`, and `dispatches`, along with mutation actions (`transferStock`, `logDispatch`) and persistence actions (`save`, `load`).
3. **Offline Persistence (`AsyncStorage`)**:
   - On initial mount of `DashboardScreen`, `load()` reads key `@shed_flow_inventory_v1` from `AsyncStorage` and hydrates `products` and `dispatches` if previously saved data exists.
   - Every `transferStock` or successful `logDispatch` call updates Zustand state and immediately calls `get().save()`, serializing `{ products, dispatches }` back to `AsyncStorage`.
4. **Predictive Optimization (`src/ai/OptimizationAI.js`)**: `InventoryOptimizationAI` is a stateless utility class with static methods that read `products` and `dispatches` from the store, compute depletion forecasts and EOQ, and return actionable `recommendedTransfer` objects that `AIOptimizerScreen` can execute via `transferStock`.

```mermaid
flowchart TD
    App["App.js (SafeAreaProvider + Tab.Navigator)"] --> Dash["DashboardScreen (Overview / Shed Matrix)"]
    App --> Opt["AIOptimizerScreen (Optimizer / AI Optimizer)"]
    App --> Inv["InventoryListScreen (Products / Inventory)"]
    App --> Trans["TransferScreen (Transfer)"]
    App --> Disp["DispatchScreen (Dispatches / Dispatch)"]

    Dash -- "useEffect: load()" --> Store["useInventoryStore (Zustand: src/store/inventoryStore.js)"]
    Inv -- "reads products" --> Store
    Trans -- "transferStock(productId, fromShed, toShed, qty)" --> Store
    Disp -- "logDispatch(buyer, sku, qty, vehicle)" --> Store

    Opt -- "reads products & dispatches" --> Store
    Opt -- "passes products & dispatches" --> AI["InventoryOptimizationAI (src/ai/OptimizationAI.js)"]
    AI -- "returns forecast, EOQ, recommendedTransfer" --> Opt
    Opt -- "auto-execute: transferStock(...)" --> Store

    Store <-- "AsyncStorage key: '@shed_flow_inventory_v1'" --> Storage[("Device Local Storage (AsyncStorage)")]
```

---

## 4. Complete Codebase Map (File-by-File Reference)

### Directory Tree

```text
shed_flow_inventory/
├── App.js                              # Root component, SafeAreaProvider, StatusBar, 5-tab BottomTabNavigator
├── package.json                        # App metadata, npm scripts, and runtime dependencies
├── README.md                           # Project documentation (this file)
└── src/
    ├── ai/
    │   └── OptimizationAI.js           # InventoryOptimizationAI static class (velocity, depletion, EOQ, rebalancing)
    ├── screens/
    │   ├── AIOptimizerScreen.js        # Predictive Shed Optimizer UI + one-tap transfer execution
    │   ├── DashboardScreen.js          # Shed Operations Dashboard + initial AsyncStorage load()
    │   ├── DispatchScreen.js           # Outbound Dispatch Slip form (deducts from Shed C)
    │   ├── InventoryListScreen.js      # Comprehensive SKU Registry FlatList
    │   └── TransferScreen.js           # Inter-Shed Stock Transfer form
    └── store/
        └── inventoryStore.js           # Zustand store (useInventoryStore) + AsyncStorage persistence
```

---

### Root Files

#### [`package.json`](package.json)
- Defines project `"name": "shed_flow_inventory"`, `"version": "1.0.0"`, `"private": true`.
- Scripts: `start`, `android`, `ios`, `test`, `lint`.
- Dependencies: `react`, `react-native`, `@react-navigation/native`, `@react-navigation/bottom-tabs`, `@react-navigation/stack`, `@react-native-async-storage/async-storage`, `react-native-safe-area-context`, `react-native-screens`, `zustand`.

#### [`App.js`](App.js)
- Default-exports `App()`.
- Renders `<SafeAreaProvider>` → `<NavigationContainer>` → `<StatusBar barStyle="light-content" backgroundColor="#0f172a" />` → `<Tab.Navigator>`.
- Configures dark-mode header and tab bar styles (`#0f172a` background, `#1e293b` borders, `#38bdf8` active/header tint, `#64748b` inactive tint, `height: 60`).
- Registers 5 tabs:
  - `Overview` → `DashboardScreen` (`tabBarLabel: 'Shed Matrix'`)
  - `Optimizer` → `AIOptimizerScreen` (`tabBarLabel: 'AI Optimizer'`)
  - `Products` → `InventoryListScreen` (`tabBarLabel: 'Inventory'`)
  - `Transfer` → `TransferScreen` (`tabBarLabel: 'Transfer'`)
  - `Dispatches` → `DispatchScreen` (`tabBarLabel: 'Dispatch'`)

---

### State & Persistence (`src/store/`)

#### [`src/store/inventoryStore.js`](src/store/inventoryStore.js)
Exports `useInventoryStore` (Zustand store) using `STORAGE_KEY = '@shed_flow_inventory_v1'`.

**State Fields & Data Schemas:**
- `sheds: string[]` — Initialized to:
  1. `'Shed A (Raw Materials)'`
  2. `'Shed B (In-Process)'`
  3. `'Shed C (Finished Goods)'`
- `products: Product[]` — Seeded with 3 industrial SKUs:
  ```js
  {
    id: '1',
    sku: 'ST-501',
    name: 'Industrial Steel Girders',
    unit: 'Units',
    shedStock: {
      'Shed A (Raw Materials)': 450,
      'Shed B (In-Process)': 120,
      'Shed C (Finished Goods)': 310,
    },
  }
  ```
  (Also seeded: `'2'` / `'AL-204'` / `'Aluminum Alloy Sheets'` / `'Sheets'`, and `'3'` / `'COP-10'` / `'Copper Coils 10mm'` / `'Rolls'`.)
- `dispatches: Dispatch[]` — Seeded with 2 records (`D-101`, `D-102`):
  ```js
  {
    id: 'D-101',          // Generated on new dispatches as `D-${Date.now().toString().slice(-4)}`
    date: '2026-11-20',   // Generated on new dispatches via new Date().toISOString().slice(0, 10)
    buyer: 'Metro Infra Ltd',
    sku: 'ST-501',
    qty: 50,
    vehicle: 'MH-04-AB-1234',
  }
  ```

**Store Actions:**
- `transferStock(productId, fromShed, toShed, qty)`: Finds matching `productId`; if `(p.shedStock[fromShed] || 0) >= qty`, subtracts `qty` from `fromShed` and adds `qty` to `toShed`, updates `products`, and calls `get().save()`.
- `logDispatch(buyer, sku, qty, vehicle)`: Finds product by `sku` and checks `Shed C (Finished Goods)` stock (`currentFinished >= qty`). If insufficient or SKU not found, returns `false`. Otherwise deducts `qty` from `'Shed C (Finished Goods)'`, prepends a new dispatch object to `dispatches`, calls `get().save()`, and returns `true`.
- `save()`: Async; writes `JSON.stringify({ products: state.products, dispatches: state.dispatches })` to `AsyncStorage` under `STORAGE_KEY`. Logs `console.warn('Failed to save inventory', e)` on error.
- `load()`: Async; reads `STORAGE_KEY` from `AsyncStorage`, parses JSON, and sets `products` and `dispatches` if present. Logs `console.warn('Failed to load inventory', e)` on error.

---

### AI & Optimization Engine (`src/ai/`)

#### [`src/ai/OptimizationAI.js`](src/ai/OptimizationAI.js)
Exports class `InventoryOptimizationAI` with four static methods:

1. `calculateDailyVelocity(dispatches, sku, windowDays = 14)`
   - Filters `dispatches` by `d.sku === sku`.
   - Returns `2.5` (baseline prior) if no matching dispatches exist.
   - Otherwise sums `d.qty` and returns `Math.max(1, totalQty / windowDays)`.
2. `forecastDepletion(currentStock, dailyVelocity, safetyStockBuffer = 20)`
   - Computes `usableStock = Math.max(0, currentStock - safetyStockBuffer)` and `daysRemaining = usableStock / dailyVelocity`.
   - Adds `Math.round(daysRemaining)` days to `new Date()` to produce `estimatedDepletionDate` (`YYYY-MM-DD`).
   - Returns `{ daysRemaining, estimatedDepletionDate, isCriticalStock, urgencyScore }`, where `daysRemaining` is rounded to 1 decimal place, `isCriticalStock` is `daysRemaining <= 3`, and `urgencyScore` is `'CRITICAL'` (`<= 3`), `'WARNING'` (`<= 7`), or `'HEALTHY'` (`> 7`).
3. `calculateEOQ(annualDemand, setupCost = 500, holdingCostPerUnit = 25)`
   - Returns `50` if `annualDemand <= 0`.
   - Otherwise computes `Math.round(Math.sqrt((2 * annualDemand * setupCost) / holdingCostPerUnit))`.
4. `generateOptimizationRecommendations(products, dispatches)`
   - Iterates over `products`, computing `dailyVelocity` and `finishedForecast` for `'Shed C (Finished Goods)'`.
   - **Rule 1 (`isCriticalStock`):**
     - If `'Shed B (In-Process)' >= 50`: emits `HIGH` priority `BOTTLENECK_PREVENTION` recommendation (`REC-${p.sku}-WIP-TO-FG`) to transfer `Math.min(wipStock, 75)` from Shed B to Shed C.
     - Else if `'Shed A (Raw Materials)' >= 100`: emits `HIGH` priority `PRODUCTION_SHORTAGE` recommendation (`REC-${p.sku}-RAW-TO-WIP`) to transfer `100` from Shed A to Shed B.
   - **Rule 2 (`finishedStock > dailyVelocity * 45 && rawStock > 500`):**
     - Emits `LOW` priority `CAPITAL_OPTIMIZATION` recommendation (`REC-${p.sku}-OVERSTOCK`) with `recommendedTransfer: null` advising to throttle raw material orders.

---

### Screens (`src/screens/`)

#### [`src/screens/DashboardScreen.js`](src/screens/DashboardScreen.js)
- Reads `{ sheds, products, dispatches, load }` from `useInventoryStore()`.
- Calls `load()` inside `useEffect(..., [])` on mount.
- Renders a `ScrollView` with:
  - One card per shed in `sheds` (icons `🏭`, `⚙️`, `📦` by index), showing `totalUnitsInShed` and each product's stock in that shed.
  - A **Latest Dispatch Activity** card showing `dispatches.slice(0, 3)` (`buyer`, `date`, `vehicle`, `-qty sku`).

#### [`src/screens/AIOptimizerScreen.js`](src/screens/AIOptimizerScreen.js)
- Reads `{ products, dispatches, transferStock }` from `useInventoryStore()`.
- Computes `recommendations = InventoryOptimizationAI.generateOptimizationRecommendations(products, dispatches)`.
- Renders **SKU Runway & Depletion Forecasts** cards for each product (`velocity`, `forecast.daysRemaining`, `eoq = calculateEOQ(velocity * 365)`, and `urgencyScore` badge).
- Renders **Prescriptive Bottleneck Interventions** cards (or a balanced status box if `recommendations.length === 0`).
- `handleApply(rec)` calls `transferStock(productId, fromShed, toShed, qty)` when `rec.recommendedTransfer` is present and displays an `Alert`.

#### [`src/screens/InventoryListScreen.js`](src/screens/InventoryListScreen.js)
- Reads `{ products }` from `useInventoryStore()`.
- Renders a `FlatList` (`keyExtractor={(item) => item.id}`) displaying each product's `sku`, `name`, and `Object.entries(item.shedStock)` grid (shortening shed labels via `shed.split(' ')[0] + ' ' + shed.split(' ')[1]`, e.g., `Shed A`, `Shed B`, `Shed C`).

#### [`src/screens/TransferScreen.js`](src/screens/TransferScreen.js)
- Reads `{ products, sheds, transferStock }` from `useInventoryStore()`.
- Local state: `selectedProduct` (default `products[0]?.id || '1'`), `fromShed` (`sheds[0]`), `toShed` (`sheds[1]`), `quantity` (`'25'`).
- `handleTransfer()` validates `qty > 0`, `fromShed !== toShed`, and `available >= qty`, then calls `transferStock(selectedProduct, fromShed, toShed, qty)` and shows an `Alert`.

#### [`src/screens/DispatchScreen.js`](src/screens/DispatchScreen.js)
- Reads `{ products, logDispatch }` from `useInventoryStore()`.
- Local state: `buyer` (`''`), `selectedSku` (`products[0]?.sku || 'ST-501'`), `quantity` (`'50'`), `vehicle` (`'MH-04-TR-9901'`).
- `handleDispatch()` validates non-empty `buyer.trim()` and `qty > 0`, calls `logDispatch(buyer, selectedSku, qty, vehicle)`, resets `buyer` to `''` on success, or shows a `'Dispatch Blocked'` alert if Shed C stock is insufficient.

---

## 5. Getting Started

### Prerequisites
- **Node.js** (LTS recommended for React Native `0.76.5`) and **npm**
- **Android**: Android Studio, Android SDK, and an emulator or USB-debugging device
- **iOS** (macOS only): Xcode, CocoaPods, and iOS Simulator

### Environment Variables
None. The application runs completely offline with no API keys or `.env` configuration.

### Installation & Running

```bash
git clone https://github.com/DhruvSPatel6113/shed_flow_inventory.git
cd shed_flow_inventory
npm install
```

Available run/build scripts from [`package.json`](package.json):

| Command | Underlying Script | Purpose |
| :--- | :--- | :--- |
| `npm start` | `react-native start` | Start the Metro JavaScript bundler |
| `npm run android` | `react-native run-android` | Build and launch on Android emulator/device |
| `npm run ios` | `react-native run-ios` | Build and launch on iOS simulator/device (macOS) |

> **Important Repository Note:** This repository currently contains only the JavaScript source (`App.js`, `src/`), `package.json`, and `README.md`. Native host directories (`android/`, `ios/`) and React Native bootstrap files (`index.js`, `app.json`, `babel.config.js`, `metro.config.js`) are not committed here. To run the app natively on a device or emulator, initialize a React Native `0.76.5` project (or copy `App.js`, `src/`, and the dependencies from `package.json` into an existing React Native host shell) before running `npm run android` / `npm run ios`.

---

## 6. Testing & Linting

[`package.json`](package.json) defines the following scripts:

| Command | Underlying Script | Current Status in Repo |
| :--- | :--- | :--- |
| `npm test` | `jest` | Script defined; no test files (`*.test.js` / `__tests__/`) or Jest `devDependencies` / config are currently present in the repo |
| `npm run lint` | `eslint .` | Script defined; no ESLint `devDependencies` or `.eslintrc*` config are currently present in the repo |

To enable them, install `jest` and `eslint` (plus `@react-native/eslint-config` / `@react-native/babel-preset`) as `devDependencies` and add test files.

---

## 7. Developer Editing Guide

### Recipe 1: Add a New Product / SKU or Inventory Field
1. **Update Seed Data:** Edit `products` in [`src/store/inventoryStore.js`](src/store/inventoryStore.js) to add a new object (with unique `id`, `sku`, `name`, `unit`, and `shedStock` keys matching `sheds`) or a new field (e.g., `minSafetyStock` or `category`).
2. **Display the Field:**
   - Update the card layout in [`src/screens/InventoryListScreen.js`](src/screens/InventoryListScreen.js) (`renderItem`).
   - Optionally display it in [`src/screens/DashboardScreen.js`](src/screens/DashboardScreen.js) (`productRow`).
3. **Refresh Persisted Storage:** Because `load()` overwrites `products` with whatever is saved under `STORAGE_KEY = '@shed_flow_inventory_v1'`, either clear app storage on your device/emulator or bump `STORAGE_KEY` (e.g., to `'@shed_flow_inventory_v2'`) so the new seed data loads.

### Recipe 2: Add a New Shed or Rename Sheds
1. Update the `sheds` array and every product's `shedStock` keys in [`src/store/inventoryStore.js`](src/store/inventoryStore.js).
2. **Update Hardcoded Shed Strings:** Several places reference shed names literally rather than via `sheds[index]`:
   - `logDispatch` in [`src/store/inventoryStore.js`](src/store/inventoryStore.js) hardcodes `const finishedShed = 'Shed C (Finished Goods)';`.
   - `generateOptimizationRecommendations` in [`src/ai/OptimizationAI.js`](src/ai/OptimizationAI.js) hardcodes `'Shed A (Raw Materials)'`, `'Shed B (In-Process)'`, and `'Shed C (Finished Goods)'`.
   - `AIOptimizerScreen` in [`src/screens/AIOptimizerScreen.js`](src/screens/AIOptimizerScreen.js) hardcodes `p.shedStock['Shed C (Finished Goods)']`.
   - `DashboardScreen` in [`src/screens/DashboardScreen.js`](src/screens/DashboardScreen.js) assigns icons by array index (`idx === 0 ? '🏭' : idx === 1 ? '⚙️' : '📦'`).
   - `InventoryListScreen` in [`src/screens/InventoryListScreen.js`](src/screens/InventoryListScreen.js) formats labels with `shed.split(' ')[0] + ' ' + shed.split(' ')[1]`, which assumes each shed name starts with two space-separated words.

### Recipe 3: Tune AI Forecasting & Rebalancing Rules
1. Edit constants or thresholds in [`src/ai/OptimizationAI.js`](src/ai/OptimizationAI.js):
   - `calculateDailyVelocity`: change `windowDays` (default `14`), baseline prior (`2.5`), or minimum velocity clamp (`Math.max(1, ...)`).
   - `forecastDepletion`: change `safetyStockBuffer` (default `20`) or the `CRITICAL` (`<= 3` days) / `WARNING` (`<= 7` days) thresholds.
   - `calculateEOQ`: change default `setupCost` (`500`) or `holdingCostPerUnit` (`25`).
   - `generateOptimizationRecommendations`: adjust WIP/Raw transfer batch sizes (`Math.min(wipStock, 75)` and `100`) or overstock thresholds (`dailyVelocity * 45` and `rawStock > 500`).
2. Update badge styling in [`src/screens/AIOptimizerScreen.js`](src/screens/AIOptimizerScreen.js) if needed (currently `urgencyBadge` only distinguishes `'CRITICAL'` (`#991b1b`) vs non-critical (`#065f46`), so `'WARNING'` renders green unless you add an amber branch).

### Recipe 4: Add a New Screen or Report Tab (e.g., Full Dispatch History)
1. Create a new screen component under `src/screens/` (e.g., `src/screens/ReportsScreen.js`) that reads `products` and `dispatches` from `useInventoryStore` (`../store/inventoryStore`).
2. Import it in [`App.js`](App.js) and add a `<Tab.Screen name="..." component={...} options={{ tabBarLabel: '...' }} />` inside `<Tab.Navigator>`.
3. If you want drill-down navigation inside a tab, `@react-navigation/stack` is already listed in [`package.json`](package.json) and ready to import.

### Gotchas & Known Behaviors
- **Initial `load()` Location:** `load()` is only called in [`src/screens/DashboardScreen.js`](src/screens/DashboardScreen.js) (`useEffect`). If you change the default/initial tab in [`App.js`](App.js) away from `Overview`, move the `load()` `useEffect` into `App.js` so persisted data always loads at startup.
- **Velocity Calculation Scope:** `InventoryOptimizationAI.calculateDailyVelocity` sums all dispatches for a SKU and divides by `windowDays` (`14`) without filtering out dispatches older than 14 days.
- **Persistence Scope:** `save()` persists `{ products, dispatches }` only; `sheds` is static in [`src/store/inventoryStore.js`](src/store/inventoryStore.js).
- **Theme Consistency:** All screens use the same dark palette (`#090d16` screen background, `#131b2e` card/input surface, `#1e293b` border, `#38bdf8` cyan accent, `#0284c7` primary button).
