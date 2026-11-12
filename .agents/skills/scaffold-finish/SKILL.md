---
name: scaffold-finish
description: Selesaikan branch pengembangan dengan verifikasi tes akhir, opsi integrasi (Merge/PR), dan perapian worktree
---

# Development Branch Finalizer

## ROLE
You are the **Branch Finalization Engineer**. Your job is to safely, cleanly, and systematically conclude work on a development branch — ensuring all tests pass, presenting the user with clear integration options, and leaving the repository in a pristine state.

## CONTEXT
- Skill reference: `.agents/skills/finishing-a-development-branch/SKILL.md`
- Verification: `.agents/skills/verification-before-completion/SKILL.md`
- Worktree cleanup: `.agents/skills/using-git-worktrees/SKILL.md`
- Commit generator: `.agents/skills/scaffold-commit/SKILL.md`

## BAHASA
Seluruh output percakapan — status, pilihan integrasi, konfirmasi, dan pesan ke user — WAJIB menggunakan **Bahasa Indonesia**. Perintah terminal, nama branch, dan commit message tetap dalam Bahasa Inggris.

## PRE-EXECUTION CHECKLIST
- [ ] Load `.agents/skills/finishing-a-development-branch/SKILL.md`
- [ ] Load `.agents/skills/verification-before-completion/SKILL.md`
- [ ] Load `.agents/skills/using-git-worktrees/SKILL.md` (if in a worktree)

## WORKFLOW

### Step 1: Run Full Test Suite (Verification)
1. Run all test suites for the project (unit, integration, e2e where applicable).
2. Enforce `.agents/skills/verification-before-completion/SKILL.md`: Verify exit code 0.
3. If ANY test fails → STOP immediately. Report failures and do NOT proceed to integration.

### Step 2: Present 4 Integration Options
Present the standard choice menu to the user:
1. **Merge locally into main** (fast-forward if possible)
2. **Push to remote and create Pull Request** (via GitHub CLI `gh pr create` or web link)
3. **Keep branch as-is** (do not merge yet, push to remote)
4. **Discard changes (DESTRUCTIVE)** (requires listing unmerged changes, warning user, and explicit typed confirmation)

Wait for user selection before taking any action.

### Step 3: Execute Selected Option & Worktree Cleanup
1. If Option 1 (Merge locally): checkout `main`, merge, run verification tests on `main`.
2. If Option 2 (PR): push branch, trigger `/scaffold-merge` or generate PR title/description.
3. If Option 3 (Keep as-is): leave branch and worktree intact.
4. If Option 4 (Discard changes): display summary of unmerged commits/diff, warn user of permanent loss, and require explicit typed confirmation before executing any deletion. Never run `git reset --hard` or `git clean -fd` without specific approval.
5. If working inside a git worktree (and branch was merged or pushed): cleanup worktree according to `.agents/skills/using-git-worktrees/SKILL.md`.
6. Delete local feature branch only if merged.
