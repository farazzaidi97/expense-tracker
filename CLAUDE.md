# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server at http://localhost:5173
npm run build    # Production build
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

## Architecture

React 19 + Vite app with no backend, routing, or persistence — state resets on page refresh.

**Component tree:**
- `App` — holds the `transactions` array in state; passes it down and handles `onAdd`
  - `Summary` — receives `transactions`, computes `totalIncome`, `totalExpenses`, and `balance` internally
  - `TransactionForm` — owns its own form state (`description`, `amount`, `type`, `category`); calls `onAdd(transaction)` on submit
  - `TransactionList` — receives `transactions`, owns filter state (`filterType`, `filterCategory`) internally

**Transaction shape:**
- `{ id, description, amount, type, category, date }`
- `amount`: number
- `type`: `"income"` | `"expense"`
- `category`: one of `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`

The `categories` array is duplicated in `TransactionForm` and `TransactionList` — not yet extracted to a shared constant.
