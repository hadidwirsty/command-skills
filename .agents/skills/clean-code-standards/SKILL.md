---
name: clean-code-standards
description: Framework-agnostic code standards for fullstack projects — import ordering, naming conventions, module/component internal structure, and frontend engineering practices (state, data fetching, forms, accessibility). Applies to any frontend (React, Vue, Svelte, Angular) or backend (Go, Node/TypeScript, Python, Java) stack. Enforce this skill when creating new files, refactoring, or reviewing code to ensure absolute consistency across the codebase.
---

# Clean Code & Standardization

**How to use this skill:** The principle in each section is universal — it applies regardless of stack. The code samples underneath show the *same principle* expressed in different ecosystems. Follow the sample that matches the file you're touching; if the project uses a stack not shown here, apply the principle idiomatically to that language/framework rather than forcing a foreign pattern onto it.

## Panduan Baca Referensi
Semua file referensi ada di folder `references/` yang berada di samping file `SKILL.md` ini (relatif terhadap lokasi file ini, bukan terhadap workspace). Sebelum menulis atau mengubah kode, baca file yang cocok dengan baris di bawah. Jangan menulis kode untuk kategori di bawah sebelum membaca file referensinya. Contoh kode per ekosistem hanya ada di sana; jangan menebak pola dari memori.

| Kondisi tugas | Baca file referensi |
|---|---|
| Menyentuh impor di `.tsx`/`.jsx`/React/Next | `references/imports-typescript-react.md` |
| Menyentuh impor di `.vue`/Nuxt | `references/imports-vue.md` |
| Menyentuh impor di `.py` | `references/imports-python.md` |
| Menyentuh impor di `.go` | `references/imports-go.md` |
| Menyusun komponen React (`.tsx`/`.jsx`/Next) | `references/structure-react.md` |
| Menyusun komponen Vue (`.vue`/Nuxt) | `references/structure-vue.md` |
| Menyusun handler/route/controller/service backend | `references/structure-backend-handler.md` |
| Menangani state/data fetching/form/a11y/UI frontend (Section 5) | `references/frontend-practices.md` |
| Mengoptimasi responsivitas/INP/long tasks frontend | `references/identify-inp-causes.md`, `references/break-up-long-tasks.md` |
| Menangani pengumuman error aksesibel (live region/form a11y) | `references/accessible-error-announcement.md` |
| Membangun atau memperbaiki layout responsif/mobile (breakpoint, overflow, tap target, navigasi mobile) | `references/mobile-layout.md` |
| Memeriksa kontras, keyboard/focus, zoom 200%, atau semantik kontrol UI | `references/a11y-antislop.md` |
| Menulis, meninjau, atau membersihkan komentar kode | `references/comment-hygiene.md` |

## 1. Import Ordering (Strict Hierarchy & Alphabetical)

**Principle:** Every source file MUST group imports into a fixed hierarchy, separated by a single blank line between blocks, and sorted alphabetically by module name **within** each block. The exact blocks differ by ecosystem, but the ordering logic is always: *framework/runtime → third-party → internal (by layer, general→specific) → types*.

**Universal rules:**
- No unused imports — remove them, don't comment them out.
- Alphabetical sort within each block, enforced by linter/formatter (`eslint-plugin-import`, `isort`, `goimports`) wherever the language tooling supports it — don't rely on manual discipline alone.
- Cross-module imports only through a package/module's public surface (index/barrel file, `__init__.py` exports, exported Go identifiers) — never reach into another feature's internals.

## 2. Module / Component Internal Structure (Strict Layout)

**Principle:** Code inside a unit (component, handler, service function) should read top-to-bottom in a predictable order: context/inputs first, derived/computed state next, side effects and actions after, output/response last. This applies to UI components AND backend request handlers.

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

## 6. Verification Protocol

Before finalizing any code modification, verify against the sections above:
- [ ] Import ordering matches the hierarchy for this file's ecosystem, sorted alphabetically within blocks.
- [ ] Internal structure (Section 2) follows the top-to-bottom flow appropriate to this file's role (component vs handler/service).
- [ ] Naming follows the convention for this file's language (Section 4) — not a convention borrowed from a different ecosystem.
- [ ] TypeScript files: all type-only imports use `import type`.
- [ ] If this is a frontend feature file: state, data fetching, forms, accessibility, and loading/error/empty states are explicitly handled (Section 5).
- [ ] File naming and structure are ≥80% consistent with the rest of the codebase — when this document and the existing codebase disagree, flag it rather than silently picking one.
