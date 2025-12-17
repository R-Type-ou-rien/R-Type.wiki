# CI/CD Pipeline Documentation

This document describes the Continuous Integration and Continuous Deployment pipeline for the R-Type project.

---

## Overview

The project uses **GitHub Actions** for automated checks on every push and pull request. The pipeline ensures code quality, enforces commit conventions, and mirrors the repository.

```
┌─────────────────────────────────────────────────────────────┐
│                      PUSH / PULL REQUEST                     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              1. CHECK BRANCH POLICY                          │
│                                                              │
│  • Block direct pushes to main and dev                      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              2. COMMIT & STYLE CHECKS                        │
│                                                              │
│  • Validate commit message format                           │
│  • Check C++ code style (clang-format)                      │
│  • Run linter (cpplint)                                     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              3. MIRROR TO REPOSITORY                         │
│                                                              │
│  • Push to mirror repository (if checks pass)               │
└─────────────────────────────────────────────────────────────┘
```

---

## Workflow Triggers

| Event | Branches | Description |
| --- | --- | --- |
| `push` | All branches (`**`) | Triggered on every push |
| `pull_request` | `main`, `dev` | Triggered on PR to protected branches |

---

## Pipeline Jobs

### Job 1: Check Branch Policy

**Name:** `check-branch-policy`

**Purpose:** Prevents direct pushes to protected branches.

| Check | Description |
| --- | --- |
| Block `main` push | Direct push to `main` is forbidden |
| Block `dev` push | Direct push to `dev` is forbidden |

**Behavior:**

* If pushing directly to `main` or `dev`, the job fails
* All other branches are allowed

**Why:** Forces all changes to go through Pull Requests for code review.

---

### Job 2: Commit Message & Code Style

**Name:** `commit-and-style`

**Depends on:** `check-branch-policy`

**Purpose:** Ensures code quality and commit conventions.

#### 2.1. Commit Message Validation

All commit messages must follow the format:

```
<type>: <description>
```

**Allowed types:**

| Type | Description |
| --- | --- |
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |

**Allowed patterns:**

* `feat: <description>`
* `fix: <description>`
* `docs: <description>`
* `Merge ...` (automatic merge commits)

**Examples of valid commits:**

```
feat: add multiplayer lobby system
fix: resolve collision detection bug
docs: update README with build instructions
Merge branch 'feature/lobby' into dev
```

**Examples of invalid commits:**

```
added new feature          ❌ (missing type)
feature: add lobby         ❌ (wrong type, should be "feat")
fix - resolve bug          ❌ (wrong separator, should be ":")
WIP                        ❌ (not descriptive)
```

#### 2.2. C++ Code Style Check

**Tool:** clang-format

**Enforced rules:**

* Code must conform to the project's `.clang-format` configuration
* All `.cpp` and `.hpp` files are checked
* Excludes `build/` and `cmake-build-*/` directories

**Checked directories:**

* `src/`
* `tests/`
* `Network/`

#### 2.3. Tools Installed

| Tool | Purpose |
| --- | --- |
| `clang-format` | C++ code formatting |
| `cpplint` | C++ linting |

---

### Job 3: Mirror to Repository

**Name:** `push_to_mirror`

**Depends on:** `commit-and-style`

**Condition:** Only runs if:

* Event is a `push`
* Previous jobs succeeded

**Purpose:** Mirrors the repository to an external Git repository.

**Configuration:**

| Parameter | Value |
| --- | --- |
| Target repository | Configured via workflow |
| Authentication | SSH private key (secret) |

---

## Secrets Required

| Secret Name | Description |
| --- | --- |
| `GIT_SSH_PRIVATE_KEY` | SSH key for mirror repository access |

---

## Permissions

| Permission | Level | Purpose |
| --- | --- | --- |
| `contents` | write | Push to mirror repository |
| `pull-requests` | read | Read PR information |

---

## Job Dependencies

```
┌─────────────────────┐
│ check-branch-policy │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  commit-and-style   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   push_to_mirror    │
└─────────────────────┘
```

All jobs run sequentially. If any job fails, subsequent jobs are skipped.

---

## Adding New CI Jobs

When adding new jobs to the pipeline:

1. **Define the job** in the workflow YAML file
2. **Set dependencies** using `needs:` if required
3. **Add conditions** using `if:` for conditional execution
4. **Document** the job in this file

### Job Template

```yaml
new-job-name:
  name: Human Readable Name
  runs-on: ubuntu-latest
  needs: [previous-job]  # Optional
  if: condition          # Optional
  steps:
    - name: Step description
      run: |
        # Commands here
```

---

## Related Documentation

| Document | Description |
| --- | --- |
| [How-to-contribute](How-to-contribute) | Contribution guidelines and code style |
| [Home](Home) | Project overview and architecture |