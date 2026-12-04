# Forgejo Conventions

**What this is.** How work is tracked and reviewed on Forgejo: issues, pull
requests, and the process joining them. It covers only what is specific to
Forgejo.

**Why it exists.** The tracker is only useful if its state can be trusted: a
label means one thing, a milestone is always set, an issue's status matches
reality, and the issue itself tells the story of the work. Forgejo has no
sub-issues, no status field and no org-wide rules, so those are kept by this
convention rather than by the tool.

**How it fits.** Read this together with:

| Document | Covers |
| --- | --- |
| [repo](../repo/readme.md) | What a repo *contains*: structure, headers, naming, versioning |
| [git-conventions](git-conventions.md) | What a commit message looks like |
| **This document** | How work is tracked and reviewed on Forgejo |

Nothing in [git-conventions](git-conventions.md) is repeated here. The commit
format applies unchanged on Forgejo.

## Terminology

| Term | Meaning |
| --- | --- |
| **Issue** | The tracked item. A **parent** is the issue a PR closes; a **child** is a piece of a long change ([§2.1](#21-parent-and-children)). |
| **`#n`** | An issue's or PR's number, unique within one repo. |
| **PR** | Pull request. |

Four roles appear throughout:

| Role | Meaning |
| --- | --- |
| **Developer** | Writes the change; the PR's author. |
| **Reviewer** | Approves a PR into main; never its author. |
| **Owner** | A Forgejo org owner; may merge into main without an approval. |
| **Assistant** | Automation that drafts, files, commits or merges for the developer. It proposes; the developer confirms. |

## Mentions

An `@handle` notifies. Use it only where someone is asked to do something, once
per person in a text; everywhere else a plain first name. In an issue it appears
only in ACTIONS ([§2.3](#23-description)), in a PR only in OPEN
([§3.3](#33-description)). A quote keeps the mentions its author wrote.

## Contents

| Part | Covers |
| --- | --- |
| [1 Workflow](#1-workflow) | The path from a request to a merged change |
| [2 Issues](#2-issues) | Parent and children · title · description · record · labels · milestone · status · threads · notes |
| [3 Pull requests](#3-pull-requests) | Branch · title · description |
| [4 Review and merge](#4-review-and-merge) | Who merges, where, and how |
| [5 Repo setup](#5-repo-setup) | Settings, protection, labels and milestones a repo needs |
| [6 Quick reference](#6-quick-reference) | The rules in one table |

## 1 Workflow

The path a change takes on Forgejo, and who does what.

| # | Actor | Step |
| --- | --- | --- |
| 1 | developer | The need surfaces; capture its origin (a link, or the finding). |
| 2 | assistant | Read the repo's labels, milestones and members; propose the issue's title, description and fields, and children if the change is long. |
| 3 | developer | Confirm or correct. |
| 4 | assistant | File as confirmed, status `planning`; reply in the origin `Tracked at <URL>`. |
| 5 | owner | Where approval is needed, approve: `planning` → `todo`. |
| 6 | assistant | Create the branch off a fresh ship branch; the issue (and the child worked) → `in-progress`. |
| 7 | assistant | Commit, each ending with its issue's `#n`, and push; each on its own instruction. |
| 8 | assistant | Open the PR after the first pushed commit, with the real title; issues → `review`. |
| 9 | developer | Self-review, resolve every thread, remove the pending line from SUMMARY. |
| 10 | assistant / person | Merge: into dev, the assistant on the developer's explicit word; into main, a person. |
| 11 | assistant | Issues closed and at `done`, parent's list ticked, own ACTIONS ticked, branch and worktree removed. |

What makes the order matter:

- The issue comes first: its number names the branch.
- Forgejo cannot open a PR on an empty branch, so the PR opens with the first
  pushed commit.
- Nothing is filed, commented, relabelled or merged without the developer's
  confirmation; diagnosing a problem never permits fixing it.

## 2 Issues

### 2.1 Parent and children

- Every PR has one **parent** issue, and the PR closes it.
- **Small work: the parent alone.** It may carry several commits, all ending
  with the parent's `#n`.
- **A long change: child issues**, so pieces can be worked separately; never a
  checklist in the description. A child may carry several commits, all ending
  with the child's `#n`.
- The parent links each child twice: a `# SUB-ISSUES` list in its body, and a
  dependency on the child so the parent cannot close first.
- The parent's `# SUB-ISSUES` list names every child with its current status,
  kept up to date as each moves: `- [ ] #12 feat(x): add y · in-progress`;
  ticked when the child is done.
- Every child names its parent on its first line: `Parent: #<n>` (or
  `owner/repo#n` across repos).
- A parent alone (no children) shows only its own status; it has no
  `# SUB-ISSUES` list.
- A child found later is added before its first commit.
- File in the repo that owns the code. Work across repos: a parent (with
  children) in each repo, plus a top issue where the change starts that lists
  the others by full URL; it is closed by hand after the last merge.
- A wait on another issue is a Forgejo dependency, not a sentence.

### 2.2 Title

`<type>(<scope>): <lowercase imperative>`: the subject of the commit that will
land. No articles, no full stop. `[tbd] ` in front while the item is unsettled,
with `status/tbd`; both come off together. The type is never written as a word
(`Discussion: …`). The developer approves the wording. A child's title is the
subject of its main commit.

### 2.3 Description

What is known at filing, nothing more. Sections that do not apply are dropped.

```markdown
# ASK

Follow-up from [<repo>#<n> (comment)](<full url>).

The ask as a professional sentence in the passive voice. For a defect, what happens and what should happen instead.

---

# EVIDENCE

To reproduce: numbered steps someone else can follow.

Build, conditions, logs, screenshots.

# DECISIONS

A decision already taken, and who took it.

---

# ACTIONS

- [ ] **@person**: what is still missing, one action per box.
```

- ASK is not a quote of the request; the link keeps the original.
- A defect states what was seen and what should have happened, never a guessed
  cause.
- EVIDENCE leads with the steps to reproduce; if none were given, ACTIONS asks
  for them.
- DECISIONS is history, not a plan.
- ACTIONS is only what was missing at filing; work found later goes in the PR's
  OPEN. Never tick someone else's box.
- No scope, design or acceptance criteria guessed at filing.
- Another repo is always `owner/repo#n` or a full URL; a bare `#n` means this
  repo.

### 2.4 Record on the issue

Everything that happens to the work between filing and merge is recorded on its
issue, so the issue alone tells the story:

- a change of direction, scope or plan, a decision, a finding, a blocker, a call
  about it: a comment on the issue, dated, saying what changed and why; a
  decision taken is also added to DECISIONS;
- a PR opened, a review comment answered, a merge: a one-line comment with the
  link;
- work on a child is recorded on the child; the parent gets a one-line comment
  only when a child changes status or the plan changes.

Nothing about the work lives only in chat, a call or a local file.

### 2.5 Labels

One org-wide set, the same in every repo; no repo-level labels.

| Group | Labels | Rule |
| --- | --- | --- |
| type (exclusive) | feat · fix · refactor · perf · docs · build · test · chore | Exactly one, matching the title's type; set at filing; copied to the PR |
| status (exclusive, issues only) | tbd · planning · todo · in-progress · review · done | Exactly one; moved when the state changes ([§2.7](#27-status-and-assignee)) |
| tool | released | Set by the release tool on PRs in a main release; never by hand |

Never invent a label; a gap is raised with the owner. Renovate PRs get
`type/build` from Renovate's config. A production problem's severity is stated
in ASK.

### 2.6 Milestone

Exactly one per issue: the current quarter (`2026-Q4`) or `BACKLOG` for real but
unscheduled work. Milestones are per repo on Forgejo, so every repo carries the
same names, and a new quarter is added to all repos at once.

### 2.7 Status and assignee

| Status | Means | Set when |
| --- | --- | --- |
| tbd | Not yet defined | at filing, with `[tbd]` |
| planning | Filed, not started | at filing |
| todo | Approved, queued | the owner approves |
| in-progress | Being worked | the branch is created |
| review | PR open | the PR is opened |
| done | Merged | right after the merge, by hand: a merge closes the issue but leaves its label |

Status moves on the parent and on the child being worked; the parent's
`# SUB-ISSUES` line for that child moves with it. The assignee is set at filing
when the owner of the work is known.

### 2.8 Threads

- One topic per comment thread; reply inside it, not as a new comment.
- When a thread turns into work, file the issue in the owning repo and reply
  with one line: `Tracked at <URL>`.
- A thread is resolved when its question is answered, not when a reply is
  posted.
- After a merge, tick the developer's own ACTIONS boxes the merge finished, and
  say which were left.

### 2.9 Meeting and voice notes

- One note per issue or PR the call touched, posted where the topic lives.
- Only what was said: no diagnosis, no fixes, no next steps nobody agreed.
- Every line attributed `Name: …`; a line that can only be placed on a side is
  credited to the organisation's short name.
- Opening line:
  `**<Meeting|Voice> note, <YYYY-MM-DD> (<what it was>: @handles)**`, then bold
  headings with flat bullets.
- Proposed and confirmed before posting.

## 3 Pull requests

### 3.1 Branch

`<type>/<parent-n>-<slug>` (`feat/89-conform-issue-trailer`) off a freshly
fetched ship branch: `dev` in app, service and library repos; `main` in
tooling, docs, website and infrastructure repos. One branch per parent; a
separate worktree when the main checkout is busy.

### 3.2 Title and readiness

The parent's title, from the start; no `WIP:` prefix. While the PR is not ready,
SUMMARY's first line says what is pending, and nobody merges it until that line
is gone. If the scope grows past the title, split the work rather than rename.

### 3.3 Description

```markdown
Closes #<child>
Closes #<parent>

# SUMMARY
Plain bullets, readable without the diff: what changed, why it matters, where it was tested.

---

# WHY
The problem in the reviewer's terms; links to the issue and related PRs.

---

# WHAT
The change, grouped by concern.

---

# HOW
The reasoning the diff cannot show, and known shortcomings.

---

# TESTS

#### > TEST @ <WHERE>
What was run and what was seen, one subsection per place.

#### > BUILD CHECKS

#### > NOT COVERED

---

# OPEN

- [ ] **@person**: what is left, filed as an issue at merge.
```

- `Closes` lines first: the parent alone, or each child in list order and the
  parent last, since a parent with open children otherwise stays open silently.
  Only issues in this repo.
- Empty sections and subsections are dropped; a rule between every section.
- TESTS is evidence (what ran, what came out, which build), not intent.
- The parent's type label and milestone are copied to the PR; the PR carries no
  status label.
- The description is kept current as the PR changes.

## 4 Review and merge

Who may merge depends on the target branch; how it merges does not.

- **Into dev**: no approval required. The assistant merges only on the
  developer's explicit word for that PR, with CI green and every thread
  resolved.
- **Into main**: a person merges, with one approval from someone other than the
  author; org owners may merge without it.
- **Merge commit only**, stacked PRs included; no squash, no rebase, so each
  commit keeps its message and `#n`. The branch is deleted on merge.
- **After the merge**: issues closed and at `done`, the parent's list ticked,
  own ACTIONS ticked, OPEN items filed, branch and worktree removed, the clone
  back on the ship branch.
- While the assistant uses an owner's token, Forgejo would let it merge into
  main: this rule is written, not enforced, until the assistant has its own
  account.

## 5 Repo setup

What a Forgejo repo needs in place so the conventions above hold.

| Setting | Value |
| --- | --- |
| Merge styles | merge commit (default), fast-forward only (for dev → main releases); squash and rebase off |
| Delete branch after merge | on |
| Default branch | main |
| main protection | no direct push; 1 approval, owners exempt; required CI check (set in the CI work) |
| dev protection | no direct push; no approval |
| Labels | the org set only ([§2.5](#25-labels)) |
| Milestones | current quarter + BACKLOG |
| Issue and PR templates | none in the repo; the shapes are in this convention |

A new repo gets all of these before its first issue is filed.

## 6 Quick reference

| | Issue | PR |
| --- | --- | --- |
| Title | `type(scope): imperative`, `[tbd]` while unsettled | the parent's title; pending work in SUMMARY |
| Body | ASK · EVIDENCE · DECISIONS · ACTIONS; no guessed scope | Closes (children, then parent) · SUMMARY · WHY · WHAT · HOW · TESTS · OPEN |
| Labels | one type, one status | type copied; no status |
| Milestone | exactly one | copied |
| Status | planning → todo → in-progress → review → done | open → ready → merged |
| Order | before the branch | after the first pushed commit |
| Split | small: parent alone; long: children; any issue may hold several commits | one PR per parent |
| Merge | closed by the PR; `done` by hand | merge commit · dev: assistant on word · main: a person, with 1 approval or an owner |

Commit message rules are in [git-conventions
§6](git-conventions.md#6-quick-reference).
