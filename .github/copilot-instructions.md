# GitHub Copilot Instructions

## 📚 Reference Documentation

- [`README.md`](../README.md) - Project overview, tech stack, architecture, directory structure

## 🎯 Project Context

This is a **Mock prototype project** using mock data. Production frontend will be built in a separate project.

## ⚠️ Strict Rules

### Directory Usage

`src/lib/` - **Library-dependent code only**
- Third-party library wrappers
- External library configurations
- Library-specific type definitions

Do NOT place in `src/lib/`:
- Generic utilities → `src/utils/`
- Business logic → `src/repositories/`
- Constants/master data → `src/constants/`
- Type definitions only → `src/types/`

### Code Rules

**File Naming:**
- TypeScript: `camelCase.ts`
- React Component: `PascalCase.tsx`

**Import Order:**
1. React/Next.js
2. Third-party libraries
3. Project absolute imports (`@/...`)
4. Relative imports

**TypeScript:**
- Always use strict typing
- Avoid `any`
- Place type definitions in `src/types/*.types.ts`
- Use `interface` for entities, `type` for unions/literals/utility types
- If types directory grows large (>15 files), consider:
  - Separate common and domain types (`src/types/common/`, `src/types/domain/`)
  - Co-locate with features (`src/components/features/{domain}/types.ts`)
- See: [`src/types/README.md`](../src/types/README.md) for detailed guidelines

**Comments:**
- Write ALL comments in English
- Code comments, JSDoc, TODO

**Next.js 15:**
- Server Component First (default)
- Explicitly mark Client Components with `"use client"`
- Route Groups: `(private)` for authenticated, `(public)` for public

**Repository Pattern:**
```
src/repositories/
├── core/                   # Core domain repositories (sessions, auth, etc.)
│   └── sessions/
│       ├── index.ts        # Public API
│       └── sources/
│           ├── I*DataSource.ts
│           ├── factory.ts
│           ├── memory/     # In-memory implementation
│           └── redis/      # Redis implementation
├── sources/                # Business domain data sources
│   ├── I*DataSource.ts     # Interface
│   ├── factory.ts          # Data source factory
│   ├── mock/*.ts           # Mock implementation
│   └── api/*.ts            # API implementation
├── config.ts               # Repository configuration
└── *.ts                    # Public API (Business repositories)
```
Environment variables: 
- `DATA_SOURCE=mock|api` (for business data)
- `SESSION_STORAGE=memory|redis` (for session storage)

**Server Actions Pattern:**
```
src/
├── actions/                              # Shared/cross-domain actions ONLY
│   ├── README.md                        # Placement guidelines
│   ├── index.ts                         # Central export point
│   ├── auth.ts                          # Authentication & logout (uses core/sessions)
│   ├── login.ts                         # Login flow (uses core/sessions)
│   ├── upload.ts                        # File upload (used by multiple domains)
│   └── export.ts                        # Data export (used by multiple domains)
└── components/features/
    └── {domain}/
        ├── actions.ts                   # Domain-specific actions (list + detail)
        └── {feature}-detail/
            └── actions.ts               # Detail page only actions
```

**Server Actions Placement Rules:**
- `src/actions/` → Shared across multiple domains OR cross-cutting concerns (auth, login, upload, export)
- `src/components/features/{domain}/actions.ts` → Used within single domain
- `src/components/features/{domain}/{feature}-detail/actions.ts` → Detail page only

**Important Notes:**
- Actions in `src/actions/` should NOT be wrappers for repository functions
- Call repository functions directly when possible (e.g., `createSession`, `deleteSession` from `@/repositories/core/sessions`)
- Only create Server Actions when you need cookie/header manipulation or client-side interaction
- Example: `loginAction` and `logoutAction` need to set/clear cookies, so they belong in `src/actions/`

See: [`src/actions/README.md`](../src/actions/README.md) for detailed guidelines

## 🔄 Refactoring Policy

**Actively suggest and implement:**

1. **File naming consistency** - Align with project patterns
2. **Delete unused files** - Remove after confirming no import errors
3. **Component splitting** - Split if >200 lines
4. **Directory optimization** - Group related files, use `xxx-detail/` subdirectories
5. **Remove redundant Server Actions** - Delete wrapper actions that just call repository functions

**Implementation:**
- Apply good patterns consistently across the project
- Make large changes incrementally with error checks
- Prefer direct repository calls over unnecessary Server Action wrappers

**Action:** Recommend refactoring for code that doesn't follow these guidelines.

## 🚫 Documentation Policy

**DO NOT create or modify documentation files without explicit user instruction:**

- `README.md` - Project overview and setup guide
- `docs/*.md` - All documentation files (setup guides, technical docs, etc.)
- Any files ending with `.md` in `docs/` directory

**CRITICAL - Multi-language Documentation:**

- **Project root `README.md` ONLY** - Must contain THREE language sections (English, Vietnamese, Japanese)
  - ⚠️ **DO NOT delete Vietnamese or Japanese sections from project root README.md**
  - These sections are intentionally kept for international team members
  - If you need to update project root README.md, update ALL three language sections consistently

- **All other documentation** (`docs/*.md`, `src/*/README.md`, subdirectory READMEs) - English only
  - No Vietnamese or Japanese translations needed
  - Keep these files concise and technical

**Only create/modify documentation when:**
- User explicitly requests it
- User asks to "document this feature"
- User says "create a guide for X"

**If you need to suggest documentation:**
- Ask the user first: "Should I create documentation for this feature?"
- Do NOT create it proactively
