# CI/CD Pipeline Documentation

## Overview

The R-Type project implements automated quality checks through **GitHub Actions**, running on every push and pull request. The pipeline validates code quality, enforces commit conventions, and mirrors the repository.

---

## Workflow Triggers

The CI/CD system activates on:

| Event | Condition |
|-------|-----------|
| **Push** | All branches |
| **Pull Request** | Targeting `main` or `dev` branches |

---

## Pipeline Architecture

The CI/CD process follows three sequential jobs:

```
┌─────────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  Branch Policy      │ ──► │  Code Quality        │ ──► │  Repository     │
│  Enforcement        │     │  Validation          │     │  Mirroring      │
└─────────────────────┘     └──────────────────────┘     └─────────────────┘
```

---

## Job 1: Branch Policy Enforcement

This job **prevents direct pushes to protected branches** (`main` and `dev`), forcing all changes through pull requests for mandatory code review.

### Purpose
- Ensure code review before merging
- Maintain branch integrity
- Enforce team collaboration workflow

### Behavior
- If a direct push to `main` or `dev` is detected, the job **fails**
- All changes must go through a Pull Request

---

## Job 2: Commit & Code Quality Validation

This job performs **three automated checks**:

### 2.1 Commit Message Format

Messages must follow the pattern:
```
<type>: <description>
```

#### Valid Types

| Type | Description |
|------|-------------|
| `feat` | New features |
| `fix` | Bug fixes |
| `docs` | Documentation changes |
| `refactor` | Code refactoring |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks |

#### Examples

```bash
# Valid
feat: add multiplayer lobby system
fix: resolve collision detection bug
docs: update README with build instructions
refactor: update global debug system variable to function

# Invalid
Added new feature          # Missing type prefix
feat - new lobby           # Wrong separator (use colon)
FEAT: uppercase type       # Types must be lowercase
```

### 2.2 C++ Code Styling (clang-format)

The pipeline enforces code style conformance using **clang-format** with the project's configuration.

#### Checked Directories
- `src/`
- `tests/`
- `Network/`

#### Excluded
- `build*/` directories
- `vcpkg*/` directories

#### Running Locally

```bash
# Check formatting
find src tests -name "*.cpp" -o -name "*.hpp" | xargs clang-format --dry-run -Werror

# Auto-fix formatting
find src tests -name "*.cpp" -o -name "*.hpp" | xargs clang-format -i
```

### 2.3 C++ Linting (cpplint)

The **cpplint** tool validates C++ code against Google's C++ style guide with project-specific adjustments.

#### Running Locally

```bash
cpplint --recursive src/ tests/
```

---

## Job 3: Repository Mirroring

Upon successful completion of previous checks, this job **mirrors the repository** to an external Git repository.

### Purpose
- Backup to secondary location
- Epitech repository synchronization
- External stakeholder access

### Requirements
- SSH key configured as `GIT_SSH_PRIVATE_KEY` secret
- Write access to the mirror repository

---

## Job Dependencies

Jobs execute **sequentially** - failure at any stage halts subsequent execution:

```
Branch Policy ───► Code Validation ───► Mirroring
     │                   │                  │
     ▼                   ▼                  ▼
   FAIL?              FAIL?              COMPLETE
     │                   │
     ▼                   ▼
   STOP                STOP
```

---

## Configuration Requirements

### GitHub Secrets

| Secret | Purpose |
|--------|---------|
| `GIT_SSH_PRIVATE_KEY` | SSH key for mirror repository access |

### Permissions

The workflow requires:
- **Write** access to repository contents
- **Read** access to pull requests

---

## Workflow File Location

```
.github/workflows/ci.yml
```

---

## Troubleshooting

### Commit Message Rejected

```bash
# View recent commit messages
git log --oneline -5

# Amend last commit message
git commit --amend -m "feat: proper commit message"

# For older commits, use interactive rebase
git rebase -i HEAD~3
```

### Formatting Issues

```bash
# Install clang-format
sudo apt install clang-format  # Ubuntu/Debian
sudo dnf install clang-tools-extra  # Fedora

# Auto-format all files
find src tests -name "*.cpp" -o -name "*.hpp" | xargs clang-format -i

# Commit the formatting fixes
git add .
git commit -m "fix: apply clang-format styling"
```

### Branch Policy Violation

If you accidentally pushed to `main` or `dev`:

1. Create a new branch from your changes
2. Reset the protected branch to its previous state
3. Create a Pull Request from your new branch
