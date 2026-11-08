---
name: ship-simplify
description: GitLab-wired loop — pick a backlog issue (bug or feature), implement it through the simplify lens, ship it via MR with a net-negative bias
compatibility: opencode
---

Pick the highest-priority ready issue from the GitLab backlog — bug or feature — implement it on a branch while applying the `/simplify` lens, ship it behind an MR, and loop. The implementation is the goal; subtraction is the discipline. Every change must justify any line it adds, and the deletion sweep is non-optional.

This is the **GitLab-wired sibling** of `/simplify`, scoped to ticket-driven work. Use this when you want autonomous, tracked, loopable issue execution that resists feature-bloat by default. Use `/simplify` instead for targeted, local, uncommitted work on a specific file. Use `/ship-next` when you want generic ship behavior without the simplify discipline; use `/ship-refactor` when there's no underlying ticket and the goal is structural cleanup itself.

> [!NOTE]
> **When NOT to use:** Don't use for refactoring with no underlying issue — use `/ship-refactor`. Don't use when the issue's acceptance criteria explicitly require new public API or new configurability and there is no room for negotiation — the simplify lens cannot honestly be applied. Don't mix simplification of unrelated code into the same MR; file a follow-up.

> [!TIP]
> **Effort:** Standard tier for most bug fixes and small features. Deeper tier when the ticket touches core domain logic, when "simplify while implementing" implies redesign, or when removing surface area requires reasoning about distant callers.

---

## Canonical workflow scoped labels

Uses the same scoped labels as `/ship-next`. See `/ship-next` for full definitions. Forward flow: `backlog → up-next → in-progress → in-review → done`. `on-hold` is a side-track reachable from any non-terminal state.

## Status-transition helper

Every workflow flip goes through the shared helper. See **`shared/status-transition.md`** for the code, required variables, and the scoped-label invariant. Never inline raw label mutations.

---

## Pre-flight

- `glab auth status` — authenticated
- `glab repo view` — current directory is a GitLab project

**Enable `remove_source_branch_after_merge`:**

```bash
CURRENT=$(glab api "projects/:id" | jq -r '.remove_source_branch_after_merge')
if [ "$CURRENT" != "true" ]; then
  glab api "projects/:id" --method PUT -f remove_source_branch_after_merge=true > /dev/null
fi
```

### Project discovery

Run the shell block from **`shared/project-discovery.md`**. It sets `PROJECT_PATH`, `BOARD_ENABLED`, and the `WORKFLOW_*` scoped-label names.

### Drift self-heal (run every cycle, before Selection)

Same checks as `/ship-refactor`:

1. Prune stale local branches (`git fetch --prune`; delete `: gone]` branches).
2. Flip `workflow::in-progress` on closed issues to `workflow::done` via the helper.
3. Flip open issues in `workflow::in-review` whose MR has merged or closed to `workflow::done` via the helper.

Report any drift repaired in a single line. If none, say nothing.

---

## Protocol

### 1. Selection

Pick one issue. Prefer in this order:

1. `workflow::up-next` issues with no open blockers, ordered by `priority::*` then by age.
2. `workflow::backlog` issues marked ready (acceptance criteria present, no `workflow::needs-design`, no open `Blocked by:` references).
3. Ignore `workflow::on-hold`, `workflow::in-progress` (already owned), `workflow::in-review` (already shipped).

```bash
glab issue list --label "workflow::up-next" --per-page 50 -F json \
  | jq -r '.[] | select(.labels | index("workflow::on-hold") | not) | "\(.iid)\t\(.title)"'
```

State the choice before any code:

> **Picked:** #IID — title
> **Type:** bug / feature
> **Acceptance criteria:** condensed list
> **Simplify angle:** what existing code this ticket lets you also subtract, or why it forces an addition you cannot avoid
> **Net-line target:** expected delta (negative preferred; positive must be justified by the AC)
> **Passed over:** the next 1–2 candidates and why they ranked lower

**Stopping condition** — when running in a loop, stop scheduling further invocations when no eligible issue remains: `workflow::up-next` is empty and `workflow::backlog` contains nothing ready. An empty queue is the signal.

Emit this exact phrase so a loop runner recognizes it:

> **Loop exit:** No ready issues remain in the queue. Stopping.

### 2. Branch and announce

```bash
BRANCH=ship/${ISSUE_IID}-<kebab-description>
WORKTREE=../worktrees/$BRANCH
git worktree add "$WORKTREE" -b "$BRANCH"
cd "$WORKTREE"
```

All edits, test runs, and commits happen inside `$WORKTREE`. The main checkout stays on the default branch.

**Mark in-progress immediately — before writing any code:**

```bash
# 1. Post start comment
glab issue note "$ISSUE_IID" --message "🚧 Work started — branch \`$BRANCH\`."

# 2. Flip workflow → in-progress via the helper (skip if BOARD_ENABLED=false)
TARGET_WORKFLOW="$WORKFLOW_IN_PROGRESS"
TARGET_NAME="In Progress"
ISSUE_NUMBER="$ISSUE_IID"
# Invoke flip_status helper — see shared/status-transition.md
```

### 3. Implement through the simplify lens

Apply the full `/simplify` checklist while writing the change. The ticket says _what_ must be true when you're done; the simplify lens governs _how_ you get there.

Concrete rules for ship-simplify:

- **Prefer the smallest diff that satisfies the AC.** If two implementations both meet the AC and one is shorter, the shorter one wins unless it is materially less readable.
- **Subtract while you're in there.** Files you touched are now in cache — look for adjacent dead code, single-caller indirection, unused parameters, defensive code with no real caller. Remove them in the same MR if they are clearly related; otherwise file a follow-up.
- **Resist new surface area.** A new flag, parameter, or exported symbol must have a present-tense caller — not a hypothetical future one. "Configurable for later" is not configurability.
- **Resist new abstractions.** First implementation: inline. Second: copy-paste is fine. Third: extract. The rule of three applies inside this MR.
- **Bug fixes are deletion opportunities.** A bug often means a defensive layer was wrong, an option was misused, or a code path shouldn't have existed. Look for the path to delete before adding a guard.

**Deletion sweep** — before committing, ask: did this change make any existing code redundant? Sweep again.

**Self-review** — run the `/review-mr` protocol on your own diff. Then re-read it through the `/simplify` lens specifically.

**Test:** run the test suite. If tests break:
- If the test asserted behavior the AC now changes — update it.
- If the test asserted implementation details — delete it.
- If the test is correct and the code is wrong — fix the code.

**Commit** using `/commit` — atomic Conventional Commits.

### 4. Ship

```bash
git push -u origin "$BRANCH"
glab mr create \
  --source-branch "$BRANCH" \
  --remove-source-branch \
  --title "<type>: <description>" \
  --description "$(cat <<EOF
## Summary

- <bullet describing the change>

Closes #${ISSUE_IID}.

## Simplify lens

- <what was subtracted while implementing this>
- <what was resisted: e.g. proposed new flag, declined>

## Net change

<+X / -Y lines across Z files>

## Breaking change?
- [ ] Yes — see migration notes below
- [x] No

## Test plan

- [ ] AC satisfied
- [ ] Test suite green locally
- [ ] Self-reviewed via /review-mr
- [ ] Self-reviewed via /simplify
EOF
)"
```

**Immediately flip workflow → `in-review`** (skip if `BOARD_ENABLED=false`):

```bash
TARGET_WORKFLOW="$WORKFLOW_IN_REVIEW"
TARGET_NAME="In Review"
# Invoke flip_status helper
```

**Merge** when green:

```bash
glab mr merge <MR_IID> --squash --remove-source-branch --when-pipeline-succeeds --yes
```

Never skip hooks.

**Close-out checklist — run every step in order:**

```bash
# a. Refresh MR state
glab mr view <MR_IID> -F json | jq '{state, merged_at}'

# b. Verify the issue auto-closed
STATE=$(glab issue view "$ISSUE_IID" -F json | jq -r '.state')
if [ "$STATE" != "closed" ]; then
  echo "FATAL: MR merged but #$ISSUE_IID is still $STATE — Closes keyword missing?" >&2
  exit 1
fi

# c. Flip workflow → done (skip if BOARD_ENABLED=false)
TARGET_WORKFLOW="$WORKFLOW_DONE"
TARGET_NAME="Done"
ISSUE_NUMBER="$ISSUE_IID"
# Invoke flip_status helper

# d. Remove the worktree and delete the local branch
cd - || cd ~
git worktree remove "$WORKTREE" --force
git worktree prune
git branch -D "$BRANCH"

# e. Prune stale remote tracking refs
git fetch --prune
```

### 5. Tracker maintenance

After the merge, before ending the session:

1. **Find dependents** blocked by the just-closed issue:
   ```bash
   glab issue list --search "\"Blocked by: #$ISSUE_IID\"" -F json | jq -r '.[].iid'
   ```
2. **For each dependent** with no remaining open blockers: flip workflow `on-hold → up-next` via the helper, and post a comment (`unblocked by closing #<N>`).
3. **Stale-state hygiene:** fix any other issue that has drifted.

### 6. Report

**What was done** — one paragraph: the ticket, the implementation, what was subtracted along the way, and what was deliberately resisted. Link the merged MR and the closed issue.

**Net change:** `+X / -Y lines across Z files`

**Workflow changes:**
- Flipped: #N in-progress → in-review → done
- Unblocked (on-hold → up-next): #X, #Y (if any)

**Queue** — next 3 ready issues:

| # | IID | Type | Title | Why this ranking |
|---|-----|------|-------|------------------|

Invoke `/ship-simplify` again to execute the next item.

---

## Cadence

One invocation = one issue **merged to the default branch and closed**. Not a sprint plan in one shot — one ticket, shipped, reported, then loop.

**"Done" means merged to the default branch.** Implementation complete ≠ done. MR open ≠ done. Done is: MR merged, issue auto-closed by `Closes #N`, branch deleted, workflow flipped to `done`.

If a ticket is too large for one session, complete one coherent slice that satisfies a real subset of the AC, ship it, and file a follow-up issue for the remainder.

---

## Guardrails

- **Stay inside the AC.** The simplify lens governs _how_ you implement; it does not authorize unrelated subtraction in the same MR. Adjacent cleanup must be clearly related to the touched code; everything else is a follow-up.
- **No silent behavior changes.** If simplification removes a code path that turns out to be load-bearing, stop, restore the path, and file a bug.
- **Net-positive diffs require a one-line justification** in the MR description (e.g., "AC required new endpoint; no existing surface to absorb it").
- **Never merge without green pipelines.**
- **Never skip hooks.**
- **Never delete a GitLab issue.** Close it with a reason if it's invalid.
- **If the AC turns out to be wrong** mid-implementation: stop, comment on the issue with the new understanding, flip back to `workflow::needs-design`, and loop to the next candidate.
- **If stuck > 30 minutes** on an implementation decision: file a `workflow::needs-design` issue, draft an ADR, and move on.
- **Invoking `/ship-simplify` is the explicit, standing grant to branch, commit, push, open an MR, and merge.**
