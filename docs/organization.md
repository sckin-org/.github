# How SCKIN's GitHub is organized

This document is the canonical reference for how the `sckin-org` GitHub organization is structured and governed. Future contributors should be able to read this cold and understand the team layout, repository conventions, access model, and workflow norms.

Last updated: 2026-05-11.

## Team structure

The org has five teams, all with privacy `closed` (visible to org members).

| Team | Description | Members | Repos and permissions |
|---|---|---|---|
| `core` | Owners and maintainers. | 1 | Admin on every repo. |
| `engineering` | Code, eval, publications. | 1 | Write on `sicklecellpedia-kb-template`, `sckin-llm-evaluation`, `sckin-website`, `sckin-news-pipeline`, `sicklecellpedia-pro`. |
| `operations` | Governance, finance, policy. | 1 | Write on `sckin-governance`. |
| `clinical-advisory` | Clinical content reviewers. | 1 | Write on `sicklecellpedia-kb-template`. |
| `kb-v1-access` | Read access to the v1 SickleCellPedia knowledge base. | 0 | Read on `sicklecellpedia-kb-v1`. |

For the current member list of any team, see `github.com/orgs/sckin-org/teams/<team-slug>`. Membership counts above are accurate as of the timestamp at the top of this file and will drift.

Each frozen KB version gets its own access team — see "Access model" below.

## Repository conventions

### Naming new KB versions

KB version repos use sequential integers: `sicklecellpedia-kb-v1`, `sicklecellpedia-kb-v2`, and so on. The freeze date and embedding model live inside the repo's `README.md`, not in the repo name. Rationale: a date-in-name pattern forces a rename if the freeze slips and conflates two facts (sequence number and date) that should be separately addressable.

### When to create a new KB repo vs. a new tag

- **New repo** — any time the corpus changes (additions, removals, or edits to source articles). Once a KB version is frozen, the next version goes into a new repo so that evaluation results referencing `kb-vN` stay reproducible against a known baseline.
- **New tag** — for marking releases or evaluation snapshots within a single KB version, e.g., `v1.0.0` on `sicklecellpedia-kb-v1`. Tags do not add new content to a frozen corpus.
- **Hotfix to a frozen KB** — discouraged. If unavoidable (e.g., legal takedown, factual error caught post-freeze), open a PR, bump the patch version in `changelog.md`, and tag the new state. Document the reason clearly.

### One-off scripts vs. a new repo

- Repo-specific tooling (e.g., a manifest validator for KB repos) lives in `scripts/` or `tools/` inside the relevant repo.
- Cross-repo or standalone tooling gets its own repo under `sckin-org`.
- Experimental and personal scripts stay on personal accounts or local notebooks. Don't commit single-use code to org repos.

### Visibility defaults

New repos are **private by default**. Making a repo public is an explicit decision and should be recorded in the repo's `README.md` or `changelog.md` along with the rationale (e.g., "made public on 2026-XX-XX to accompany EHA 2026 abstract publication"). Currently public: `.github`, `sckin-website`.

## Access model

- **Base org permission is `none`.** Org members get no access to any repo by default. Confirm with `gh api orgs/sckin-org --jq .default_repository_permission`.
- **All access is granted via teams.** Individual user-collaborator entries on repos are avoided so that access can be reasoned about per-team rather than per-user.
- **One read-only team per KB version (`kb-vN-access`).** This lets corpus access be revoked per version without affecting other repos. Members of `kb-v1-access` see only `sicklecellpedia-kb-v1`.
- **Only `core` can modify a frozen corpus.** KB version repos grant `core` admin and `kb-vN-access` read only. Engineering and clinical-advisory have write on the *template* (where the scaffold and contribution rules live) but not on frozen version repos.
- **CODEOWNERS requires `core` review on protected branches.** Every code repo has `.github/CODEOWNERS` with `* @sckin-org/core`. Enforcement depends on branch protection's "require review from code owners" setting — see Workflows.
- **2FA is required** for all org members.

## Workflows

### Branch protection

`main` on every repo is expected to require:
- 1 PR review approval
- No force-push
- No deletion

This is currently applied on `sckin-website` only. The other public repo (`.github`) has the same expectation but hasn't been protected yet. The six private repos (`sicklecellpedia-kb-template`, `sicklecellpedia-kb-v1`, `sckin-llm-evaluation`, `sckin-news-pipeline`, `sckin-governance`, `sicklecellpedia-pro`) have the same intent recorded via CODEOWNERS but lack enforcement until the org's GitHub for Nonprofits application is approved and the Team plan activates (branch protection on private repos is plan-gated).

Until enforcement is in place, the norm is to follow the workflow voluntarily: branch → PR → merge, with at least one reviewer for non-trivial changes. `core` retains admin bypass for housekeeping work.

### Git LFS

KB version repos use Git LFS for binary source documents. The scaffold's `.gitattributes` tracks `*.pdf`, `*.docx`, and `*.epub`. To add a new binary format, extend `.gitattributes` with `git lfs track "*.ext"` in the same PR that introduces the file. Run `git lfs install` once in any fresh working copy before pushing binaries.

### Commit attribution

Local work in `~/Code/sckin/` is automatically attributed to the contributor's `@sckin.org` identity rather than their personal email. This is configured via `git`'s `includeIf` rule in `~/.gitconfig`:

```
[includeIf "gitdir:/Users/<your-username>/Code/sckin/"]
    path = /Users/<your-username>/.gitconfig-sckin
```

Where `~/.gitconfig-sckin` sets `user.email` and `user.name` to the contributor's SCKIN identity. Some commits — repositories created via GitHub's "use this template" flow, or PRs merged server-side — are authored by GitHub on the org member's primary GitHub email; this is a known and accepted exception.
