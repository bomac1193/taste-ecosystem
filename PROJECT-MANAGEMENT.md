# PROJECT MANAGEMENT WORKFLOW

## Overview

A GitHub-native project management system for tracking all TASTE ecosystem products from concept to deployment.

---

## Repository Structure

```
github.com/bomac1193/
├── taste-ecosystem/          # Master coordination repo
│   ├── .github/
│   │   └── ISSUE_TEMPLATE/
│   │       ├── product-tracker.md
│   │       ├── feature-request.md
│   │       └── bug-report.md
│   ├── architecture/
│   ├── specs/
│   └── README.md
│
├── imperium/                 # ✅ Exists
├── issuance/                 # Product repo
├── canora/                   # Product repo
├── selectr/                  # Product repo
├── palmlion/                 # Product repo
├── stanvault/                # Product repo
├── compnd/                   # Product repo (to create)
├── sembla/                   # Product repo
├── peri/                     # Product repo
├── subtaste/                 # Product repo
├── o8-protocol/              # Protocol repo
└── ctad-protocol/            # Protocol repo
```

---

## GitHub Projects Setup

### Master Board: TASTE Ecosystem

Create a GitHub Project at the organization level with these views:

#### View 1: Product Pipeline (Kanban)

| Column | Description |
|--------|-------------|
| **Concept** | Idea documented, not started |
| **Spec Complete** | Full spec written, ready to build |
| **In Development** | Active coding |
| **MVP Complete** | Core functionality working |
| **Beta** | Testing with real users |
| **Live** | Production deployment |
| **Maintenance** | Stable, ongoing updates |

#### View 2: Timeline (Roadmap)

- X-axis: Time (quarters)
- Y-axis: Products grouped by layer
- Milestones as markers

#### View 3: Dependencies (Table)

| Product | Depends On | Blocks | Integration Status |
|---------|------------|--------|-------------------|
| COMPND | Imperium, ISSUANCE, Palmlion | - | Not Started |
| ISSUANCE | CANORA, Ø8 | COMPND | API Ready |
| etc. | | | |

---

## Product Tracker Template

Each product gets an issue in `taste-ecosystem` repo using this template:

```markdown
---
name: Product Tracker
about: Track a product from concept to deployment
title: '[PRODUCT] {Name}'
labels: product-tracker
---

## Product Overview

**Name:** 
**Layer:** Protocol / Credentialing / Application / Wealth
**Repo:** github.com/bomac1193/{repo-name}
**Status:** Concept / Spec / In Dev / MVP / Beta / Live

## Key Metrics

| Metric | Target | Current |
|--------|--------|---------|
| MVP Date | | |
| Beta Date | | |
| Launch Date | | |
| Users (target) | | |
| Users (actual) | | |

## MVP Definition

### Must Have
- [ ] Feature 1
- [ ] Feature 2
- [ ] Feature 3

### Nice to Have
- [ ] Feature 4
- [ ] Feature 5

## Dependencies

### Depends On
- [ ] Product A (status)
- [ ] Product B (status)

### Blocks
- Product C
- Product D

## Integration Points

| Integrates With | Data Flow | Status |
|-----------------|-----------|--------|
| | | |

## Technical Stack
- Frontend:
- Backend:
- Database:
- Blockchain:

## Team / Resources Needed
- 

## Links
- Spec:
- Figma:
- Deployment:

## Progress Log

### Week of YYYY-MM-DD
- 

```

---

## Milestone Tracking

### Per-Product Milestones

Each product repo should have these milestones:

1. **M0: Spec Complete**
   - Full product spec written
   - Technical architecture decided
   - UI/UX mockups done

2. **M1: Foundation**
   - Repo setup
   - CI/CD configured
   - Basic project structure

3. **M2: Core Features**
   - Primary functionality built
   - No external integrations yet

4. **M3: Integration**
   - Connected to dependent products
   - Data flows working

5. **M4: MVP**
   - All must-have features complete
   - Ready for internal testing

6. **M5: Beta**
   - Deployed to staging
   - Real users testing

7. **M6: Launch**
   - Production deployment
   - Public access

---

## Weekly Workflow

### Monday: Planning
1. Review all product trackers
2. Update status in GitHub Project
3. Identify blockers
4. Set weekly goals per product

### Friday: Review
1. Update progress logs
2. Move cards in kanban
3. Update milestone progress
4. Document blockers/decisions

### Automation

Use GitHub Actions for:
- Auto-update project board when PRs merge
- Notify on milestone completion
- Weekly digest of all product statuses

---

## Labels System

### Status Labels
- `status:concept`
- `status:spec`
- `status:in-dev`
- `status:mvp`
- `status:beta`
- `status:live`

### Layer Labels
- `layer:protocol`
- `layer:credentialing`
- `layer:application`
- `layer:wealth`
- `layer:synthetic-identity`

### Priority Labels
- `priority:critical` (blocking other products)
- `priority:high` (current sprint)
- `priority:medium` (this quarter)
- `priority:low` (backlog)

### Type Labels
- `type:product-tracker`
- `type:feature`
- `type:bug`
- `type:integration`
- `type:documentation`

---

## Quick Reference: Current Product Status

| Product | Status | Repo | Next Milestone |
|---------|--------|------|----------------|
| Ø8 | Spec | o8-protocol | M1: Foundation |
| CTAD | In Dev | ctad-protocol | M2: Core Features |
| Sembla | MVP | sembla | M5: Beta |
| PERI | In Dev | peri | M2: Core Features |
| SELECTR | MVP | selectr | M5: Beta |
| CANORA | MVP | canora | M5: Beta |
| Subtaste | In Dev | subtaste | M2: Core Features |
| Stanvault | Concept | stanvault | M0: Spec Complete |
| Palmlion | MVP | palmlion | M5: Beta |
| Imperium | MVP | imperium | M3: Integration |
| ISSUANCE | MVP | issuance | M5: Beta |
| **COMPND** | **Not Started** | **compnd** | **M0: Spec Complete** |

---

## Integration Status Matrix

```
              │ Ø8 │CTAD│Semb│PERI│SELC│CANO│Subt│Stan│Palm│Impr│ISSU│COMP│
──────────────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┤
Ø8            │ ── │ 🔗 │    │    │    │ 📋 │    │    │    │ 📋 │ 📋 │    │
CTAD          │ 🔗 │ ── │    │    │    │ 📋 │    │    │    │ 📋 │ 📋 │ 📋 │
Sembla        │    │    │ ── │ 🔗 │    │    │    │    │    │    │    │ 📋 │
PERI          │    │    │ 🔗 │ ── │    │    │    │    │    │    │    │ 📋 │
SELECTR       │    │    │    │    │ ── │ ✅ │ 📋 │    │    │    │    │    │
CANORA        │ 📋 │ 📋 │    │    │ ✅ │ ── │ 📋 │    │    │    │ ✅ │ 📋 │
Subtaste      │    │    │    │    │ 📋 │ 📋 │ ── │ 📋 │ 📋 │    │    │ 📋 │
Stanvault     │    │    │    │    │    │    │ 📋 │ ── │    │    │    │ 📋 │
Palmlion      │    │    │    │    │    │    │ 📋 │    │ ── │    │ ✅ │ 📋 │
Imperium      │ 📋 │ 📋 │    │    │    │    │    │    │    │ ── │ 🔗 │ 📋 │
ISSUANCE      │ 📋 │ 📋 │    │    │    │ ✅ │    │    │ ✅ │ 🔗 │ ── │ 📋 │
COMPND        │    │ 📋 │ 📋 │ 📋 │    │ 📋 │ 📋 │ 📋 │ 📋 │ 📋 │ 📋 │ ── │

Legend:
✅ = Integrated (working)
🔗 = In Progress
📋 = Planned
   = Not Applicable
```

---

## GitHub CLI Quick Commands

```bash
# Create product tracker issue
gh issue create --repo bomac1193/taste-ecosystem \
  --title "[PRODUCT] COMPND" \
  --label "product-tracker,layer:wealth,status:spec" \
  --body-file specs/compnd/TRACKER.md

# View all product trackers
gh issue list --repo bomac1193/taste-ecosystem \
  --label "product-tracker" \
  --json number,title,labels,state

# Update product status
gh issue edit {number} --remove-label "status:spec" --add-label "status:in-dev"

# Create milestone
gh api repos/bomac1193/compnd/milestones \
  --method POST \
  --field title="M4: MVP" \
  --field due_on="2026-04-01T00:00:00Z"

# View project board
gh project view {project-number} --owner bomac1193
```

---

## Setup Checklist

- [ ] Create `taste-ecosystem` master repo
- [ ] Set up GitHub Project with views
- [ ] Create issue templates
- [ ] Create product tracker for each product
- [ ] Set up labels
- [ ] Create milestones in each product repo
- [ ] Configure GitHub Actions for automation
- [ ] Create `compnd` repo
- [ ] Link all repos to master project
