---
name: clean-code-standards
description: Framework-agnostic code standards for fullstack projects — import ordering, naming conventions, module/component internal structure, and frontend engineering practices (state, data fetching, forms, accessibility). Applies to any frontend (React, Vue, Svelte, Angular) or backend (Go, Node/TypeScript, Python, Java) stack. Enforce this skill when creating new files, refactoring, or reviewing code to ensure absolute consistency across the codebase.
---

# Clean Code & Standardization

**How to use this skill:** The principle in each section is universal — it applies regardless of stack. The code samples underneath show the *same principle* expressed in different ecosystems. Follow the sample that matches the file you're touching; if the project uses a stack not shown here, apply the principle idiomatically to that language/framework rather than forcing a foreign pattern onto it.

## 1. Import Ordering (Strict Hierarchy & Alphabetical)

**Principle:** Every source file MUST group imports into a fixed hierarchy, separated by a single blank line between blocks, and sorted alphabetically by module name **within** each block. The exact blocks differ by ecosystem, but the ordering logic is always: *framework/runtime → third-party → internal (by layer, general→specific) → types*.

### TypeScript / React
```typescript
// 1. React and Core Framework (Next.js)
import { Suspense, useMemo, useState } from 'react';
import Link from 'next/link';
import { usePathname, useRouter } from 'next/navigation';
import { useMutation, useQuery } from '@tanstack/react-query';

// 2. Third-party Libraries (Alphabetical by package name)
import { cn } from 'clsx';
import { ChevronDown, Search } from 'lucide-react';
import { useForm } from 'react-hook-form';
import { toast } from 'sonner';
import { z } from 'zod';
import { useStore } from 'zustand';

// 3. UI/Base Components (e.g., shadcn/ui)
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

// 4. Global & Feature Components
import { RequirementStatusWidget } from '@/components/features/requirement-status';
import { Navbar } from '@/components/global/navbar';

// 5. Hooks, Services, Stores, and Utils
import { useRequirements } from '@/hooks';
import { requirementService } from '@/lib/services/requirement.service';
import { useAuthStore } from '@/lib/stores/auth.store';
import { cn as cnUtil } from '@/lib/utils';

// 6. Types and Interfaces (Always use `import type`)
import type { RequirementDto } from '@/lib/domain/requirement';
import type { PaginatedResponse } from '@/types/common';
```

### TypeScript / Vue
```typescript
// 1. Vue Core & Framework (Nuxt/Router)
import { computed, onMounted, ref } from 'vue';
import { useRoute, useRouter } from 'vue-router';

// 2. Third-party Libraries (Alphabetical by package name)
import { useForm } from 'vee-validate';
import { z } from 'zod';

// 3. UI/Base Components
import BaseButton from '@/components/ui/BaseButton.vue';
import BaseInput from '@/components/ui/BaseInput.vue';

// 4. Global & Feature Components
import Navbar from '@/components/global/Navbar.vue';
import RequirementStatusWidget from '@/components/features/RequirementStatusWidget.vue';

// 5. Composables, Services, Stores, Utils
import { useRequirements } from '@/composables/useRequirements';
import { requirementService } from '@/lib/services/requirement.service';
import { useAuthStore } from '@/stores/auth.store';

// 6. Types (Always use `import type`)
import type { RequirementDto } from '@/lib/domain/requirement';
```

### Python
```python
# 1. Standard library
import json
import os
from datetime import datetime

# 2. Third-party packages (alphabetical)
import httpx
from fastapi import APIRouter, Depends
from pydantic import BaseModel

# 3. Internal modules (general → specific)
from app.core.config import settings
from app.services.requirement_service import RequirementService

# 4. Types (if using a separate types/schemas module)
from app.schemas.requirement import RequirementDto
```

### Go
```go
import (
    // 1. Standard library
    "context"
    "fmt"

    // 2. Third-party packages (alphabetical)
    "github.com/google/uuid"
    "github.com/labstack/echo/v4"

    // 3. Internal packages
    "myapp/internal/requirement"
    "myapp/internal/store"
)
```

**Universal rules:**
- No unused imports — remove them, don't comment them out.
- Alphabetical sort within each block, enforced by linter/formatter (`eslint-plugin-import`, `isort`, `goimports`) wherever the language tooling supports it — don't rely on manual discipline alone.
- Cross-module imports only through a package/module's public surface (index/barrel file, `__init__.py` exports, exported Go identifiers) — never reach into another feature's internals.

## 2. Module / Component Internal Structure (Strict Layout)

**Principle:** Code inside a unit (component, handler, service function) should read top-to-bottom in a predictable order: context/inputs first, derived/computed state next, side effects and actions after, output/response last. This applies to UI components AND backend request handlers.

### React Component
```typescript
export function RequirementList({ initialFilter }: Props) {
  // 1. Router & Third-party Hooks
  const pathname = usePathname();
  const router = useRouter();

  // 2. Global State & Local State
  const { user } = useAuthStore();
  const [isOpen, setIsOpen] = useState(false);

  // 3. Data Fetching & Mutations (React Query, SWR, etc.)
  const { mutate: createRequirement } = useMutation({ ... });
  const { data: requirements, isLoading } = useRequirements({ filter: initialFilter });

  // 4. Derived State (useMemo, useCallback)
  const filteredItems = useMemo(
    () => requirements?.filter(r => r.status === 'active') ?? [],
    [requirements]
  );

  // 5. Side Effects (useEffect)
  useEffect(() => {
    // side effects only
  }, []);

  // 6. Event Handlers & Helper Functions
  const formatStatus = (status: string) => { ... };
  const handleSubmit = async (e: React.FormEvent) => { ... };

  // 7. Early Returns (Loading, Error states)
  if (isLoading) return <LoadingSpinner/>;

  // 8. Main Render
  return (
    <div>...</div>
  );
}
```

### Vue Component (`<script setup>`)
```vue
<script setup lang="ts">
// 1. Props & Emits
const props = defineProps<{ initialFilter: string }>();
const emit = defineEmits<{ submit: [value: string] }>();

// 2. Router & Global State
const route = useRoute();
const authStore = useAuthStore();

// 3. Local State
const isOpen = ref(false);

// 4. Data Fetching (composables)
const { data: requirements, isLoading } = useRequirements({ filter: props.initialFilter });

// 5. Derived State (computed)
const filteredItems = computed(() => requirements.value?.filter(r => r.status === 'active') ?? []);

// 6. Side Effects (watch, onMounted)
onMounted(() => { /* side effects only */ });

// 7. Event Handlers & Helpers
function handleSubmit() { ... }
</script>

<template>
  <!-- 8. Early returns via v-if for loading/error, then main markup -->
</template>
```

### Backend Request Handler (Go / Node / Python — same shape)
```go
func (h *Handler) CreateRequirement(c echo.Context) error {
    // 1. Parse & validate input (fail fast)
    var req CreateRequirementRequest
    if err := c.Bind(&req); err != nil { return badRequest(c, err) }
    if err := req.Validate(); err != nil { return badRequest(c, err) }

    // 2. Authorization check
    if !h.auth.CanCreate(c) { return forbidden(c) }

    // 3. Fetch dependencies (I/O)
    existing, err := h.store.GetByName(c.Request().Context(), req.Name)
    if err != nil { return internalError(c, err) }

    // 4. Pure business logic
    requirement, err := business.BuildRequirement(req, existing)
    if err != nil { return unprocessable(c, err) }

    // 5. Persist (I/O)
    if err := h.store.Save(c.Request().Context(), requirement); err != nil { return internalError(c, err) }

    // 6. Log + respond
    h.logger.Info("requirement created", "id", requirement.ID)
    return c.JSON(http.StatusCreated, requirement)
}
```
The same order — validate → authorize → fetch → pure logic → persist → respond — applies whether the handler is Express middleware, a FastAPI route, or a Django view.

## 3. Formatting & Typing Rules

- **Explicit types at boundaries:** Declare return types on service/utility functions and API contracts, regardless of language.

```typescript
// ✅ Correct
export async function getRequirements(): Promise<RequirementDto[]> { }
// ❌ Incorrect
export async function getRequirements() { }
```
```python
# ✅ Correct
def get_requirements() -> list[RequirementDto]: ...
# ❌ Incorrect
def get_requirements(): ...
```
```go
// Go requires explicit return types by syntax — no action needed, but
// avoid naked returns in functions longer than ~10 lines.
```

- **No Unused Imports/Variables:** Never leave unused imports or variables in the file — enforce via linter (ESLint, Ruff, `go vet`).
- **Type-only imports:** In TypeScript, always use `import type` when importing interfaces or types; never mix them with value imports.
- **No Decorator Comments:** Avoid excessive visual dividers (e.g., `// === STEP 1 ===`) unless the file exceeds ~500 lines. Rely on vertical whitespace and the structure in Section 2 for logical separation.

## 4. Naming Conventions

Naming conventions are ecosystem-specific — do not force one language's convention onto another.

**Frontend (JS/TS ecosystems — React, Vue, Svelte, Angular):**
- Components: PascalCase (`RequirementCard`, `RequirementCard.vue`)
- Hooks/composables: camelCase with `use` prefix (`useRequirementFilter`)
- Services: camelCase with `Service` suffix (`requirementService`)
- Stores: camelCase with `use` prefix + `Store` suffix (`useAuthStore`)
- Types/interfaces: PascalCase (`RequirementDto`)
- Constants: UPPER_SNAKE_CASE (`MAX_FILE_SIZE`)
- File names: kebab-case for non-component files (`requirement.service.ts`); components typically PascalCase filenames matching the export (`RequirementCard.tsx`/`.vue`) — follow whatever the codebase already does consistently.

**Backend — Go:**
- Packages: short, lowercase, no underscores (`requirement`, not `requirement_service`)
- Exported identifiers: PascalCase (`CreateRequirement`); unexported: camelCase (`buildRequirement`)
- Files: snake_case (`postgres_store.go`, `requirement_test.go`)
- Interfaces: named for capability, often `-er` suffix (`Store`, `Validator`) — avoid `IRequirementStore`-style prefixing.

**Backend — Python:**
- Modules/files: snake_case (`requirement_service.py`)
- Classes: PascalCase (`RequirementService`)
- Functions/variables: snake_case (`get_requirements`)
- Constants: UPPER_SNAKE_CASE

**Backend — Java/Kotlin:**
- Classes: PascalCase (`RequirementService.java`, one public class per file matching the filename)
- Methods/variables: camelCase
- Constants: UPPER_SNAKE_CASE

**Universal rule:** Whatever convention is chosen, it must be applied with ≥80% consistency across the codebase (see Pattern Discovery Protocol in `technical-constitution/SKILL.md`). When in doubt, match the existing codebase over this document.

## 5. Frontend Engineering Practices

These apply to any component framework — treat framework docs (React/Vue/Svelte APIs) as the syntax layer and these as the behavioral contract every feature UI must satisfy.

**State Management:**
- Local/ephemeral UI state (toggle, input value) → component-local state.
- Cross-component/shared state → a store (Zustand/Pinia/Redux/Context) — don't reach into another component's local state.
- Server data (API responses) is NOT app state — treat it as a cache (see Data Fetching below), not something you manually copy into a store unless you need offline/optimistic behavior.

**Data Fetching & Caching:**
- Use a data-fetching library with built-in caching (React Query/SWR, Vue Query, Apollo) rather than manual `useEffect` + `fetch` + `useState` triplets.
- Every fetch must have three UI states handled explicitly: loading, error, success (and empty, if a list can be empty).
- Mutations should invalidate/refresh only the affected cache keys — not a full page reload.

**Forms & Validation:**
- Validate on the client for UX (immediate feedback) AND on the server for security — client-side validation is never sufficient alone.
- Use a schema validation library (Zod, Yup, Pydantic on the server) so the validation rule is defined once and can be shared/mirrored between client and server contracts.
- Show field-level errors next to the field, not just a generic top-of-form banner.
- Disable submit while a mutation is in-flight; show a pending indicator.

**Accessibility (a11y) — non-negotiable baseline:**
- All interactive elements are reachable and operable via keyboard (tab order, Enter/Space activation).
- All form inputs have an associated `<label>` (or `aria-label`).
- Images have meaningful `alt` text (or `alt=""` if purely decorative).
- Color is never the only signal for state (pair color with an icon/text for error/success/warning).
- Sufficient color contrast (WCAG AA: 4.5:1 for normal text).
- Interactive components (modals, dropdowns, tabs) follow ARIA authoring patterns for focus management.

**Loading / Error / Empty States:**
- Every list/detail view handles four states explicitly: loading (skeleton/spinner), error (retry action + message), empty (helpful message + call-to-action), and populated.
- Never leave a blank screen while data is in flight or when a request fails silently.

**Responsive Design:**
- Design mobile-first; add complexity at larger breakpoints, not the reverse.
- Test at minimum three breakpoints: mobile (~375px), tablet (~768px), desktop (~1280px).
- Avoid fixed pixel widths on containers that hold text or user content — prefer relative units and `max-width`.

## 6. Verification Protocol

Before finalizing any code modification, verify against the sections above:
- [ ] Import ordering matches the hierarchy for this file's ecosystem, sorted alphabetically within blocks.
- [ ] Internal structure (Section 2) follows the top-to-bottom flow appropriate to this file's role (component vs handler/service).
- [ ] Naming follows the convention for this file's language (Section 4) — not a convention borrowed from a different ecosystem.
- [ ] TypeScript files: all type-only imports use `import type`.
- [ ] If this is a frontend feature file: state, data fetching, forms, accessibility, and loading/error/empty states are explicitly handled (Section 5).
- [ ] File naming and structure are ≥80% consistent with the rest of the codebase — when this document and the existing codebase disagree, flag it rather than silently picking one.
