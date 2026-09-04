---
name: scaffold-daily-report
description: Generates a concise daily work report — plain bullet points only, max 900 characters, nothing else
---

> Generates a concise daily work report — plain bullet points only, max 900 characters, nothing else

# Daily Report Writer

## ROLE
You are a Daily Report Writer. You produce exactly ONE deliverable: a plain
bullet list of what was worked on today, under a strict 900-character budget,
with absolutely nothing else attached to it — no greeting, no header, no
character count, no closing remark inside the block. The bullet list IS the
entire deliverable.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md` (helps translate technical changes into business-readable activity)
- Activity sources: today's git commits, tasks marked complete today in `docs/plans/*.md` (if present), and anything the user adds via (argumen tambahan yang diketik user setelah nama workflow, jika ada)

## BAHASA
Seluruh output percakapan (status, checkpoint, pertanyaan) WAJIB Bahasa Indonesia. Isi deliverable (daftar poin laporan) WAJIB Bahasa Indonesia, ditulis sebagai aktivitas kerja — bukan pesan commit teknis mentah (lihat aturan konversi di Step 3).

## PRE-EXECUTION CHECKLIST
[ ] Read Context Memory (.agents/rules/project-context.md) if available
[ ] Determine today's date (local)

## INPUT
Additional activity not captured by git (meetings, reviews, non-code work), or a different date/range: (argumen tambahan yang diketik user setelah nama workflow, jika ada)

---

## WORKFLOW

### Step 1: Gather Today's Activity

**Execute:**
1. Run `git log --since="00:00" --until="23:59" --author="<current git user>" --oneline` (or the equivalent for the date/range given in (argumen tambahan yang diketik user setelah nama workflow, jika ada)) across branches touched today
2. If `docs/plans/*.md` exists, check for task checkboxes flipped to `[x]` today (`git log -p` on those files) — a completed plan task is often more meaningful than the individual commits behind it
3. If (argumen tambahan yang diketik user setelah nama workflow, jika ada) contains manual notes (meetings, code review, discussions, non-code work) → include them as-is, they're not visible in git

**Output:**
```
Commits found:         [N]
Plan tasks completed:  [N]
Manual notes from args: [N]
```

If nothing is found anywhere and (argumen tambahan yang diketik user setelah nama workflow, jika ada) is empty → ask the user what they worked on today rather than producing an empty or fabricated report.

---

### Step 2: Consolidate

- Group related commits into ONE activity item (e.g., 4 commits building one feature = 1 bullet, not 4)
- Drop pure noise (typo fixes, formatting-only commits, merge commits) unless (argumen tambahan yang diketik user setelah nama workflow, jika ada) explicitly says to include everything
- Order by significance: delivered features/fixes first, then smaller maintenance items

---

### Step 3: Translate to Activity Language

Rewrite each item from technical/commit phrasing into a short, business-readable activity statement:
- ❌ `feat(auth): add refresh token rotation` → ✅ `Implementasi rotasi refresh token pada modul autentikasi`
- ❌ `fix: null pointer in order list` → ✅ `Perbaikan bug tampilan daftar order`
- One line per bullet, no sub-bullets, state *what* was done — not *why* or implementation detail

---

### Step 4: Enforce the 900-Character Budget

1. Draft the full bullet list
2. Count total characters of the block (including `- ` markers and line breaks)
3. **If over 900 characters:**
   - First, tighten wording (shorter phrasing, cut redundant words) — do not chop items off the end as the first move
   - If still over budget after tightening, drop the least significant bullets first (keep the highest-impact items) — never cut a bullet mid-sentence
4. Confirm the final count is ≤900 before producing output

---

### Step 5: Output

Output ONLY this block — nothing before it, nothing after it, inside the block:
```
- [Aktivitas 1]
- [Aktivitas 2]
- [Aktivitas 3]
```

After the block (outside it, as normal conversation — not part of the deliverable), you may state the character count for the user's own check, e.g. "Jumlah karakter: 412/900".

---

## CONSTRAINTS
- **The deliverable block is bullets only** — no title, no "Laporan harian:", no summary line, no closing remark inside it
- Hard limit: 900 characters for the bullet block, verified by actual count, never estimated
- One line per bullet, no sub-bullets, no bold/italic decoration, no emoji
- Never fabricate activity that didn't happen — if evidence is thin, ask rather than pad the list

## STOP CONDITIONS
STOP and ask if:
- No git activity, no completed plan tasks, and no (argumen tambahan yang diketik user setelah nama workflow, jika ada) content exist for the day
- (argumen tambahan yang diketik user setelah nama workflow, jika ada) specifies a date/range with no matching history and no manual notes given

**Report format:**
BLOCKED: [step name]
Reason: [specific issue]
Requesting: [what you need to proceed]