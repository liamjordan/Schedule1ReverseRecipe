# CLAUDE.md

## Project Overview

Schedule 1 Reverse Recipe Tool is a React/TypeScript web application that simulates ingredient mixing to achieve target effects. It is themed around the game "Schedule 1" and provides two modes:

- **Reverse Solver** (`/`): Uses a BFS algorithm to find which ingredients (and in what order) produce a desired set of effects from a chosen base drug.
- **Mix Preview** (`/preview`): Lets users manually pick ingredients in order and see the resulting effects.

Deployed to GitHub Pages at: https://liamjordan.github.io/Schedule1ReverseRecipe/

## Tech Stack

- **Language**: TypeScript (strict mode)
- **Framework**: React 19 (Create React App)
- **Routing**: react-router-dom v7 with HashRouter
- **Testing**: Jest + React Testing Library
- **Deployment**: gh-pages to GitHub Pages
- **Package manager**: npm

## Commands

```bash
npm start          # Dev server on localhost:3000
npm run build      # Production build to /build
npm test           # Run tests (Jest, interactive watch mode)
npm run deploy     # Build + deploy to GitHub Pages
```

To run tests non-interactively: `CI=true npm test`

## Project Structure

```
src/
├── index.tsx              # Entry point, renders <App />
├── App.tsx                # HashRouter with two routes: / and /preview
├── App.css                # Global component styles
├── index.css              # Base styles (fonts, body)
├── App.test.tsx            # Placeholder test from CRA
├── setupTests.ts          # Jest DOM matcher imports
├── reportWebVitals.ts     # Performance metrics
├── react-app-env.d.ts     # CRA type declarations
├── models/
│   ├── Effect.ts           # Simple effect with name
│   ├── ConditionalEffect.ts # Effect triggered by conditions (trigger, result, optional secondary)
│   ├── Ingredient.ts       # Ingredient with base effects and conditional effects
│   ├── IngredientRepository.ts # Static factory: all 16 ingredients with hardcoded effect data
│   ├── MixStep.ts          # Records ingredient added + effects contributed at that step
│   └── MixResult.ts        # Container for final effects, ingredients used, and steps
├── services/
│   └── MixingService.ts    # BFS solver: finds ingredient combos to reach target effects
└── pages/
    ├── MainPage.tsx        # Reverse solver UI (select effects, run BFS, view result)
    └── MixPreviewPage.tsx  # Manual mix preview UI (pick ingredients, see effects)
public/
├── index.html             # HTML template with root div
├── manifest.json          # PWA manifest
└── ...                    # Favicon, logos, robots.txt
```

## Architecture

### Layer separation

- **Models** (`src/models/`): Plain TypeScript classes representing domain objects. No React dependencies.
- **Services** (`src/services/`): Business logic (BFS algorithm). No React dependencies.
- **Pages** (`src/pages/`): React components for each route. Use hooks for state management.

### Core algorithm (MixingService)

The `solveUsingBFS` method performs breadth-first search over the ingredient space:

1. Starts with the base drug's inherent effect (if any)
2. At each level, tries adding each of the 16 ingredients
3. For each ingredient, applies conditional effect replacements first, then adds base effects (max 8 total effects)
4. Tracks visited states to avoid redundant exploration
5. Returns the first path that includes all target effects, or "Impossible recipe"
6. Search depth is configurable (1-10, default 6)

### Ingredient effect system

Each ingredient has:
- **Base effects**: Always added when the ingredient is mixed in (if under the 8-effect cap)
- **Conditional effects**: Replace an existing effect with a new one when conditions are met
  - `triggerEffect`: The existing effect that gets replaced
  - `resultingEffect`: The new effect that replaces it
  - `secondaryCondition` (optional): Another effect that must exist or not exist
  - `secondaryMustExist` (optional): Whether the secondary condition must be present (`true`) or absent (`false`)

### Base drugs

| Drug | Starting Effect |
|---|---|
| OG Kush | Calming |
| Sour Diesel | Refreshing |
| Green Crack | Energizing |
| Granddaddy Purple | Sedating |
| Cocaine | (none) |
| Meth | (none) |
| Mushrooms | (none) |

Note: The `BaseDrugs` record is defined in both `MixingService.ts` and `MixPreviewPage.tsx`.

## Code Conventions

- **Naming**: PascalCase for classes/components, camelCase for functions/variables
- **Formatting**: 2-space indentation, semicolons used
- **State management**: React `useState`/`useEffect` hooks (no external state library)
- **Styling**: Plain CSS (no CSS framework or CSS-in-JS)
- **Linting**: CRA default ESLint config (`react-app`, `react-app/jest`)
- **TypeScript**: Strict mode enabled, target ES2015

## Key Data

All ingredient data is hardcoded in `IngredientRepository.ts`. There are 16 ingredients and 30+ possible effects. When updating game data, modify only `IngredientRepository.ts`.

## Things to Know

- The app uses `HashRouter` (not `BrowserRouter`) because it's deployed to GitHub Pages which doesn't support client-side routing with regular paths.
- The BFS can be computationally expensive at high depths. The max depth is capped at 10.
- The `MixPreviewPage` duplicates the mixing logic from `MixingService` inline (without the 8-effect cap). This is a known divergence.
- The existing test (`App.test.tsx`) is the default CRA placeholder and doesn't test application-specific functionality.
