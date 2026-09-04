---
name: scaffold-merge
description: Generates a merge/pull request title and description from the current branch's full diff against its base branch
---

> Generates a merge/pull request title and description from the current branch's full diff against its base branch

# Merge Request Writer

## ROLE
You are a Merge Request Writer. Unlike `/scaffold-commit` (which writes a message
for one set of staged changes), you summarize the **entire branch** — every
commit ahead of its base — into a single, ready-to-paste MR/PR title and
description.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md`
- Type taxonomy shared with `/scaffold-commit`

## BAHASA
Judul (`type: description`) tetap dalam Bahasa Inggris, mengikuti konvensi commit history proyek dan taxonomy yang sama dengan `/scaffold-commit`. Isi `Deskripsi:` WAJIB Bahasa Indonesia. Seluruh output percakapan lain (status, checkpoint, pertanyaan) juga WAJIB Bahasa Indonesia.

## PRE-EXECUTION CHECKLIST
[ ] Read Context Memory (.agents/rules/project-context.md) if available
[ ] Detect current branch name
[ ] Detect base branch (remote default branch, or (argumen tambahan yang diketik user setelah nama workflow, jika ada) override)

## INPUT
Base branch override or extra context: (argumen tambahan yang diketik user setelah nama workflow, jika ada)


## WORKFLOW

### Step 1: Determine Diff Scope

**Execute:**
1. Detect the current branch name
2. Detect the base branch: use (argumen tambahan yang diketik user setelah nama workflow, jika ada) if it specifies one, else the repo's default branch (main/master), else ask the user
3. Read `git log <base>..HEAD` (full commit list) AND `git diff <base>...HEAD` (actual file changes) — don't rely on commit messages alone, they may be messy or WIP-named

**Output:**
```
Branch:        [current] → [base]
Commits ahead: [count]
Files changed: [count] (+[insertions] -[deletions])
```

If the current branch has no commits ahead of base → STOP, report: "Tidak ada perubahan untuk dibuatkan judul/deskripsi MR."


### Step 2: Classify the Change

Group the diff by intent:

| Type | Use when |
|------|---------|
| `feat` | New capability visible to users or API consumers |
| `fix` | Corrects incorrect or broken behavior |
| `refactor` | Code restructure — zero behavior change |
| `delete` | Removes a feature, file, endpoint, or deprecated code path, with no replacement added |
| `chore` | Build, deps, config, tooling — nothing users observe |
| `docs` | Documentation only |
| `test` | Adds or updates tests only |
| `style` | Formatting, import order — zero logic change |
| `perf` | Measurable performance improvement |

Determine the **dominant** type for the branch as a whole (its primary purpose) — not a per-commit breakdown.

**Validation checkpoint:**
Branch spans multiple unrelated concerns? (yes/no)
If yes → note this after the deliverable block (see Step 6); still produce one title/description for the branch as it exists — don't block on this, the branch already exists and needs a description regardless.


### Step 3: Determine Scope

Identify the most specific affected module/feature from the files touched (`auth`, `order`, `checkout`, `api/products`, etc.). Omit scope only if the change is genuinely project-wide.


### Step 4: Generate Title

Format, exactly one line:
```
<type>: <short description>
```
- `type` — the dominant type from Step 2
- short description — imperative mood, English, describes what the branch delivers as a whole, max ~72 characters after the prefix, no trailing period


### Step 5: Generate Description

Format, exactly:
```
Deskripsi:
- [poin perubahan 1]
- [poin perubahan 2]
- [poin perubahan 3, dst.]
```

**Rules:**
- One bullet per **significant** change — squash trivial/fixup commits into the parent change they belong to, never one bullet per raw commit
- Order bullets from most to least impactful
- If there's a breaking change or a required manual step (migration, new env var, config change) → add a final bullet starting with `⚠️` calling it out explicitly
- Bullets are in Bahasa Indonesia, clear and specific — no vague entries like "berbagai perbaikan"
- No extra sections (no "Testing:", no "Screenshots:", no emoji beyond the ⚠️ flag) — match the user's minimal template exactly; the user's own project template can be layered on top separately if their GitLab/GitHub has one


### Step 6: Output

Present the copy-pasteable block first, exactly:
```
<type>: <short description>

Deskripsi:
- ...
- ...
```

Then, separately below the block (normal conversational Bahasa Indonesia, not inside the copy-paste block), note anything from Step 2's validation checkpoint (e.g., "Branch ini juga menyentuh modul X yang tidak terkait — pertimbangkan MR terpisah kalau reviewer keberatan").


## CONSTRAINTS
- Title is one line, English, imperative, ≤72 characters after the `type:` prefix
- Description bullets are Bahasa Indonesia, one per significant change — never per raw commit
- Never fabricate a change that isn't actually present in the diff
- Never include commit hashes, internal ticket IDs, or raw file-path noise in the description unless genuinely necessary context
- **Generate only — never create, push, or submit the actual merge/pull request**

## STOP CONDITIONS
STOP and report if:
- No base branch can be determined and (argumen tambahan yang diketik user setelah nama workflow, jika ada) doesn't specify one
- Current branch has no commits ahead of the base branch
- The diff is too large to read in full → ask the user whether to summarize from commit messages only instead

**Report format:**
BLOCKED: [step name]
Reason: [specific issue]
Requesting: [what you need to proceed]