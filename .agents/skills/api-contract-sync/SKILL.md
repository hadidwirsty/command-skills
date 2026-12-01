---
name: api-contract-sync
description: Keeps frontend and backend API types in sync via contract-first development (OpenAPI/JSON Schema) or type-sharing (tRPC/GraphQL codegen). Use when designing a new endpoint, changing a request/response shape, or when frontend and backend types have drifted apart.
---

# API Contract Sync

## The Problem This Solves

The most common fullstack bug class is silent drift: the backend changes a response shape, the frontend's hand-written type doesn't get updated, and the mismatch is only caught at runtime (or not at all, if the field is optional). This skill defines how to prevent that structurally rather than by discipline alone.

## 1. Choosing a Strategy

| Situation | Strategy |
|---|---|
| Frontend and backend are separate repos, separate teams, or backend serves multiple non-TS clients (mobile, third parties) | **Contract-first (OpenAPI/JSON Schema)** |
| Same monorepo, both sides TypeScript, single team | **Type-sharing (tRPC, or a shared Zod schema package)** |
| GraphQL backend | **Schema-first with codegen** |

Match whatever the project has already chosen — do not introduce a second strategy alongside an existing one without an explicit migration decision.

## 2. Contract-First Workflow (OpenAPI)

1. **The spec is the source of truth**, not the code. Update `openapi.yaml` (or equivalent) first when a request/response shape changes.
2. **Generate, don't hand-write:**
   - Client SDK + TypeScript types for the frontend (`openapi-typescript`, `orval`, or the ecosystem's equivalent)
   - Server-side request/response validators and route stubs (`openapi-backend`, framework-specific generators) for the backend
3. **Never hand-edit generated files.** If a generated type is wrong, the spec is wrong — fix the spec and regenerate. Generated files should be in `.gitignore` or clearly marked `// AUTO-GENERATED — DO NOT EDIT` at the top.
4. **Version the spec alongside the API version.** A `v1`/`v2` split in the URL (per the API Design Principles in `technical-constitution/references/api-design.md`) should correspond to a versioned spec file, not a single spec silently mutating underneath existing consumers.
5. **Regenerate as part of the build/CI**, not as a manual step someone forgets — wire codegen into the same pipeline step that runs tests, so a spec change without a regenerate produces a visible diff or CI failure.

## 3. Type-Sharing Workflow (TypeScript Monorepo)

1. Put request/response validation schemas (Zod, io-ts, or similar) in a **shared package** (`packages/contracts` or similar) that both the frontend and backend import.
2. The backend handler's input type comes from `z.infer<typeof schema>` on the same schema used to validate the incoming request — not a hand-written interface that happens to look similar.
3. The frontend's API client return type comes from the same shared schema — not a duplicate interface maintained separately.
4. If using **tRPC**: the router's procedure signatures ARE the contract; the frontend imports the router's type directly. There should be zero hand-written duplicate types for anything that goes through tRPC.
5. **A schema change is a single-PR change** across the shared package + both consumers — if a PR changes a shared schema without touching every place that imports it, that's a signal the change wasn't propagated, not that those places didn't need updating.

## 4. Breaking Change Protocol

- **Additive changes are safe within a version:** adding a new optional field, adding a new endpoint.
- **These are breaking and require a new API version (not a silent change):** removing a field, renaming a field, changing a field's type, changing a field from optional to required, changing an endpoint's URL or HTTP method, changing error response shape.
- **Deprecation window:** when a field/endpoint must be removed, mark it deprecated (in the spec description, or an `@deprecated` doc comment) for at least one release before actually removing it, and communicate the removal date if there are external consumers.
- **Never widen a required field to accept more types "just in case."** Loosening validation is also a contract change — it changes what the other side can rely on.

## 5. Drift Detection

- If contract-first: add a CI step that regenerates from the spec and fails the build if the generated output differs from what's committed (catches "spec updated but codegen not re-run" and vice versa).
- If type-sharing: rely on the TypeScript compiler across the monorepo boundary — a schema change that breaks a consumer should fail `tsc`, not just fail silently at runtime. Make sure the frontend build actually type-checks against the shared package's current version (not a stale published version) in CI.
- Periodically (or via a scheduled task): hit each documented endpoint and diff the actual response shape against the spec/schema — genuine drift-detection tests catch cases where someone changed the handler's actual behavior without touching the schema at all.

## 6. Checklist

Before merging any change to a request/response shape:
- [ ] The contract (spec file or shared schema) was updated first, not the implementation alone
- [ ] Types/clients were regenerated, not hand-edited
- [ ] The change is additive, or it's versioned/deprecated per the Breaking Change Protocol
- [ ] Both frontend and backend consumers were updated in the same change
- [ ] CI would fail if someone changed one side without the other
