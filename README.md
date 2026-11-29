<div align="center">

# Redux Customer Dashboard

A small React + TypeScript dashboard that explains Redux state management through adding and removing customers.

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

A personal teaching project that walks through the Redux workflow (store, actions, reducers, dispatch, selectors and view components) using a minimal customer list. The reducer code is annotated with comments explaining why Immer-style mutation and returning a new state both work, while reassigning `state` does not.

## Features

- Add a customer by name (empty input is ignored)
- Remove a customer from the list
- Empty-state message when no customers exist
- Single Redux Toolkit slice (`addCustomer`, `removeCustomer`) mounted as `customerState` in the store
- Typed with TypeScript; Redux DevTools can be enabled with one flag in `src/store/store.ts`

## Tech Stack

| Layer | Technology |
|-------|------------|
| UI | React 18, TypeScript 5.6 |
| State management | Redux Toolkit 2, React Redux 9 |
| Build tool | Vite 5 |
| Linting | ESLint 9, typescript-eslint |

## Getting Started

### Prerequisites
- Node.js 18+ and npm

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/redux-customer-dashboard.git
cd redux-customer-dashboard
npm install
npm run dev        # start the Vite dev server
npm run build      # type-check and build to dist/
npm run preview    # preview the production build
```

## Usage

### Redux Workflow Overview

1. **Store** — The central place where the entire application state is stored. It holds the current state and allows access to it.
2. **Actions** — Plain JavaScript objects that represent a change or event in the application. Each action has a `type` property and can carry additional data (payload). Actions are dispatched to signal that something happened.
3. **Reducers** — Pure functions that take the current state and an action and return a new state. Redux requires reducers to be pure: no side effects and no mutation of the existing state (Redux Toolkit uses Immer so "mutating" code inside `createSlice` is safe).
4. **Dispatch** — Sending an action to the store. Redux invokes the matching reducer, which computes the new state.
5. **Selectors** — Functions that extract specific pieces of data from the state, making access efficient and reusable.
6. **View Components** — UI components connected to the store via `useSelector` (read) and `useDispatch` (send actions).

### Workflow Steps

1. **User interaction** — the user clicks a button (e.g. *Add Customer*).
2. **Dispatch action** — an action such as `addCustomer` is dispatched.
3. **Reducer processes action** — the reducer updates the state.
4. **New state** — the store holds the updated state.
5. **Re-render** — components that depend on that state re-render.

### Benefits of Redux

- Centralized, predictable state management
- Easier debugging with tools such as Redux DevTools
- Efficient state updates in larger applications

## Project Structure

```
redux-customer-dashboard/
├── index.html
├── src/
│   ├── components/
│   │   ├── CustomerAdd.tsx          # form that dispatches addCustomer
│   │   └── CustomerView.tsx         # list that selects state and dispatches removeCustomer
│   ├── store/
│   │   ├── store.ts                 # configureStore (customerState reducer)
│   │   └── slices/customerSlice.ts  # customer slice with annotated reducers
│   ├── App.tsx                      # page layout
│   └── main.tsx                     # entry point with Redux Provider
├── eslint.config.js
├── tsconfig*.json
└── vite.config.ts
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
