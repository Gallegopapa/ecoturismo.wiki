# Branching and Workflow

* Update main branch
* Create a new branch from main or develop
* Develop the feature
* Make commits following the established format
* Push changes to the repository
* Create a Pull Request
* Review code
* Merge into develop or main
* Report issues

---

# Contribution Guide

Thank you for considering contributing to this project!

---

## Requirements

Before contributing, make sure you have:

- Git installed
- Node.js (v18+) and npm
- PHP (8.2+) and Composer
- Project cloned and running locally

---

## Branching Strategy

We follow a simplified Git workflow:

- `main` → Production-ready code
- `develop` → Integration branch
- `feature/*` → New features
- `fix/*` → Bug fixes

### Example:

feature/user-authentication  
fix/login-error  

---

## Workflow

1. Sync your local repository:

```bash
git checkout develop
git pull origin develop

---

# Commit Format

## Commit Format

We follow a structured commit convention to keep the project history clean and understandable.

### Format

type: short description

---

### Types

- feat → New feature
- fix → Bug fix
- docs → Documentation changes
- style → Code style or UI changes (no logic changes)
- refactor → Code improvement without changing functionality
- test → Adding or updating tests
- chore → Maintenance tasks (dependencies, configs, etc.)

---

### Examples

feat: add reservation system  
fix: correct login validation error  
docs: update API documentation  
style: improve button design  
refactor: optimize user controller logic  
test: add tests for authentication  
chore: update dependencies  

---

### Rules

- Use lowercase for the type
- Keep the description short and clear
- Use present tense (e.g., "add", not "added")
- Do not end with a period
- One purpose per commit