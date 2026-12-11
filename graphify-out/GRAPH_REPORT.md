# Graph Report - qodesign-free  (2026-12-11)

## Corpus Check
- 104 files · ~64,269 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 10 file(s) not represented in the graph (top: (none) 8, .mdc 2)

## Summary
- 828 nodes · 1241 edges · 46 communities (36 shown, 10 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 12 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9d526b60`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- data.ts
- LedgerDashboard.tsx
- ToastStack.tsx
- package.json
- day-night-toggle/react/package.json
- pricing-switch/react/package.json
- toast-stack/react/package.json
- upload-dropzone/react/package.json
- ledger-trading/react/package.json
- orbit-observability/react/package.json
- qodesign-free
- UploadDropzone.tsx
- LedgerStore
- DayNightToggle.tsx
- PricingSwitch.tsx
- exports
- compilerOptions
- compilerOptions
- compilerOptions
- compilerOptions
- compilerOptions
- compilerOptions
- AGENTS.md: using qodesign-free
- compilerOptions
- Toast Stack
- Day / Night Toggle
- Pricing Switch
- Upload Dropzone
- Orbit: infrastructure observability dashboard
- AI agent prompts: Ledger
- AI agent prompts: Orbit
- AI agent prompts: Pricing Switch
- AI agent prompts: Toast Stack
- AI agent prompts: Upload Dropzone
- registry.json
- AI agent prompts: Day / Night Toggle
- TipApi
- postbuild.mjs

## God Nodes (most connected - your core abstractions)
1. `LedgerStore` - 20 edges
2. `compilerOptions` - 16 edges
3. `compilerOptions` - 16 edges
4. `compilerOptions` - 16 edges
5. `compilerOptions` - 16 edges
6. `compilerOptions` - 16 edges
7. `R` - 16 edges
8. `useInterval()` - 16 edges
9. `compilerOptions` - 16 edges
10. `fmt()` - 15 edges

## Surprising Connections (you probably didn't know these)
- `Use it` --references--> `LedgerStore`  [INFERRED]
  dashboards/ledger-trading/README.md → dashboards/ledger-trading/react/src/components/ledger/store.ts
- `Use it` --references--> `genLatency()`  [INFERRED]
  dashboards/orbit-observability/README.md → dashboards/orbit-observability/react/src/components/orbit/data.ts
- `Use it` --references--> `mkEvent()`  [INFERRED]
  dashboards/orbit-observability/README.md → dashboards/orbit-observability/react/src/components/orbit/data.ts
- `Use it` --references--> `seedEvents()`  [INFERRED]
  dashboards/orbit-observability/README.md → dashboards/orbit-observability/react/src/components/orbit/data.ts
- `Use it` --references--> `useInterval()`  [INFERRED]
  dashboards/orbit-observability/README.md → dashboards/orbit-observability/react/src/components/orbit/kit.tsx

## Import Cycles
- None detected.

## Communities (46 total, 10 thin omitted)

### Community 0 - "data.ts"
Cohesion: 0.07
Nodes (64): C, ColorKey, Day, Deploy, DEPLOYS, EDGES, EventRow, fmt() (+56 more)

### Community 1 - "LedgerDashboard.tsx"
Cohesion: 0.07
Nodes (36): App(), demo, ChartCard, ChartHandle, ma(), TFS, CountUp(), Desk() (+28 more)

### Community 2 - "ToastStack.tsx"
Cohesion: 0.06
Nodes (39): PricingSwitchProps, App(), AUTOPLAY, Dep, DEPLOYS0, I, Inv, INVOICES0 (+31 more)

### Community 3 - "package.json"
Cohesion: 0.06
Nodes (41): author, bugs, url, description, devDependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1 (+33 more)

### Community 4 - "day-night-toggle/react/package.json"
Cohesion: 0.08
Nodes (32): dependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.47, tailwindcss@^3.4.14 (+24 more)

### Community 5 - "pricing-switch/react/package.json"
Cohesion: 0.08
Nodes (32): dependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.47, tailwindcss@^3.4.14 (+24 more)

### Community 6 - "toast-stack/react/package.json"
Cohesion: 0.08
Nodes (32): dependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.47, tailwindcss@^3.4.14 (+24 more)

### Community 7 - "upload-dropzone/react/package.json"
Cohesion: 0.08
Nodes (32): dependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.47, tailwindcss@^3.4.14 (+24 more)

### Community 8 - "ledger-trading/react/package.json"
Cohesion: 0.08
Nodes (32): dependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.47, tailwindcss@^3.4.14 (+24 more)

### Community 9 - "orbit-observability/react/package.json"
Cohesion: 0.08
Nodes (32): dependencies, framer-motion@11.18.2, react@^18.3.1, react-dom@^18.3.1, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.47, tailwindcss@^3.4.14 (+24 more)

### Community 10 - "qodesign-free"
Cohesion: 0.07
Nodes (25): Before you open a PR, Contributing, Reporting a bug, Contributing, Install, Licence, More pieces, Notes (+17 more)

### Community 11 - "UploadDropzone.tsx"
Cohesion: 0.11
Nodes (19): App(), AUTOPLAY, DEMO_FILES, RM(), burst(), Doc(), extOf(), fmt() (+11 more)

### Community 12 - "LedgerStore"
Cohesion: 0.14
Nodes (12): genCandles(), LedgerStore, R, rand(), Accessibility, Install, Ledger: trading desk dashboard, Licence (+4 more)

### Community 13 - "DayNightToggle.tsx"
Cohesion: 0.09
Nodes (12): App(), demo, CLOUDS, CRATERS, CSS_EASE, DayNightToggle(), DayNightToggleProps, EASE_IN (+4 more)

### Community 14 - "PricingSwitch.tsx"
Cohesion: 0.16
Nodes (15): App(), AUTOPLAY, narrow(), PLANS, RM(), Arrow(), burst(), Check() (+7 more)

### Community 15 - "exports"
Cohesion: 0.10
Nodes (20): import, types, exports, ./day-night-toggle, ./ledger-dashboard, ./orbit-dashboard, ./package.json, ./pricing-switch (+12 more)

### Community 16 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+9 more)

### Community 17 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+9 more)

### Community 18 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+9 more)

### Community 19 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+9 more)

### Community 20 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+9 more)

### Community 21 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+9 more)

### Community 22 - "AGENTS.md: using qodesign-free"
Cohesion: 0.17
Nodes (11): 1. Install the package and its peer, 2. Import from the subpath, never from the root, 3. 'use client': where it goes and where it doesn't, 4. Mount the Toaster once, 5. Tailwind: add the @source line for the Day / Night Toggle, 6. Reduced motion: leave it on, 7. Don't prefetch routes that render a dashboard, 8. Accessible labels (+3 more)

### Community 23 - "compilerOptions"
Cohesion: 0.17
Nodes (11): compilerOptions, declaration, esModuleInterop, jsx, lib, module, moduleResolution, skipLibCheck (+3 more)

### Community 24 - "Toast Stack"
Cohesion: 0.18
Nodes (10): Accessibility, Customise, More like this, Next.js, Run the React demo, `toast` API, Toast Stack, `<Toaster />` props (+2 more)

### Community 25 - "Day / Night Toggle"
Cohesion: 0.20
Nodes (9): Accessibility, Day / Night Toggle, Install, Licence, Motion, if you restyle it, Next.js, Run the React demo, Use it (+1 more)

### Community 26 - "Pricing Switch"
Cohesion: 0.20
Nodes (9): Accessibility, Customise, More like this, Next.js, Pricing Switch, Props, Run the React demo, Use it (+1 more)

### Community 27 - "Upload Dropzone"
Cohesion: 0.20
Nodes (9): Accessibility, Customise, More like this, Next.js, Props, Run the React demo, Upload Dropzone, Use it (+1 more)

### Community 29 - "Orbit: infrastructure observability dashboard"
Cohesion: 0.25
Nodes (7): Accessibility, Install, Licence, Next.js, Orbit: infrastructure observability dashboard, Run the React demo, What's inside

### Community 31 - "AI agent prompts: Ledger"
Cohesion: 0.33
Nodes (5): AI agent prompts: Ledger, Prompt 1: add it to my project, Prompt 2: connect it to my data, Prompt 3: restyle it to my brand, Prompt 4: port it to another framework

### Community 32 - "AI agent prompts: Orbit"
Cohesion: 0.33
Nodes (5): AI agent prompts: Orbit, Prompt 1: add it to my project, Prompt 2: connect it to my data, Prompt 3: restyle it to my brand, Prompt 4: port it to another framework

### Community 33 - "AI agent prompts: Pricing Switch"
Cohesion: 0.40
Nodes (4): AI agent prompts: Pricing Switch, Prompt 1: add it to my pricing page, Prompt 2: restyle it to my brand, Prompt 3: port it to another framework

### Community 34 - "AI agent prompts: Toast Stack"
Cohesion: 0.40
Nodes (4): AI agent prompts: Toast Stack, Prompt 1: add it to my project, Prompt 2: restyle it to my brand, Prompt 3: port it to another framework

### Community 35 - "AI agent prompts: Upload Dropzone"
Cohesion: 0.40
Nodes (4): AI agent prompts: Upload Dropzone, Prompt 1: add it to my project with real uploads, Prompt 2: restyle it to my brand, Prompt 3: port it to another framework

### Community 36 - "registry.json"
Cohesion: 0.40
Nodes (4): homepage, items, name, $schema

### Community 37 - "AI agent prompts: Day / Night Toggle"
Cohesion: 0.50
Nodes (3): AI agent prompts: Day / Night Toggle, Prompt 1: add it to my project as my theme switch, Prompt 2: rebuild it in another framework

## Knowledge Gaps
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `LedgerStore` connect `LedgerStore` to `LedgerDashboard.tsx`, `ToastStack.tsx`?**
  _High betweenness centrality (0.019) - this node is a cross-community bridge._
- **Should `data.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.07199529826623567 - nodes in this community are weakly interconnected._
- **Why does `Use it` connect `data.ts` to `Orbit: infrastructure observability dashboard`?**
  _High betweenness centrality (0.007) - this node is a cross-community bridge._
- **Should `LedgerDashboard.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.07380520266182698 - nodes in this community are weakly interconnected._
- **Should `ToastStack.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.058001397624039136 - nodes in this community are weakly interconnected._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.05758582502768549 - nodes in this community are weakly interconnected._
- **Should `day-night-toggle/react/package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.08143939393939394 - nodes in this community are weakly interconnected._