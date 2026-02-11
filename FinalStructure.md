# Project Structure Overview

This document describes the recommended modular structure for the Next.js frontend of the Parnassus app.

```
src/
├── app/                     # Next.js routing (thin layer only)
│   ├── (library)/
│   │   ├── page.tsx
│   │   └── layout.tsx
│   └── reader/
│       ├── epub/[bookId]/page.tsx
│       └── pdf/[bookId]/page.tsx
│
├── features/
│   ├── library/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api.ts
│   │   ├── types.ts
│   │   └── index.ts
│   │
│   ├── shelves/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api.ts
│   │   └── types.ts
│   │
│   ├── upload/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── api.ts
│   │
│   ├── reader/
│   │   ├── epub/
│   │   │   ├── EpubViewer.tsx
│   │   │   ├── hooks/
│   │   │   └── lib/
│   │   │
│   │   ├── pdf/
│   │   │   ├── PdfViewer.tsx
│   │   │   ├── hooks/
│   │   │   └── lib/
│   │   │
│   │   ├── highlights/
│   │   ├── translation/
│   │   ├── dictionary/
│   │   ├── store.ts
│   │   └── types.ts
│   │
│   └── shared/              # Shared domain logic (rare)
│
├── components/
│   ├── ui/                  # shadcn components
│   ├── layout/              # Sidebar, MainLayout
│   └── shared/              # Truly reusable components
│
├── services/
│   └── api-client.ts        # axios instance + interceptors
│
├── store/                   # Global UI state (sidebar, theme)
│
├── hooks/                   # Truly global hooks
├── types/                   # Global types
```

---

## Structure Rationale

- **app/**: Thin routing layer only. All page logic and UI are separated into features.
- **features/**: Feature modules encapsulate domain logic, components, hooks, and their local types.
- **components/**: Shared presentational components, UI primitives, and layout blocks.
- **services/**: Central API client logic (`axios` instance, interceptors, etc).
- **store/**: Global UI state management (theme, sidebar, etc).
- **hooks/**: Application-wide custom hooks (not feature-specific).
- **types/**: Global TypeScript types (cross-feature/shared types).

---

## Usage Example

- To add a new feature, create a folder in `features/` with its own subfolders for components/hooks/api/types.
- Route files in `app/` merely delegate to appropriate feature components.
- Shared UI is placed in `components/ui/` for easy reuse.
