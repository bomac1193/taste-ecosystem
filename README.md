# TASTE ECOSYSTEM

> Financial and cultural infrastructure for the AI-native music economy.

## Quick Links

| Document | Description |
|----------|-------------|
| [Ecosystem Architecture](./architecture/ECOSYSTEM-ARCHITECTURE.md) | How all 12 products connect |
| [Project Management](./PROJECT-MANAGEMENT.md) | GitHub workflow for tracking |
| [COMPND Spec](./specs/COMPND-SPEC.md) | Full build spec with UI/brand |

---

## The Stack

```
WEALTH         COMPND ─────────────────────────────── TradFi Bridge
                  │
APPLICATION    Imperium │ ISSUANCE │ Palmlion │ Stanvault
                  │
CREDENTIALING  SELECTR → CANORA → Subtaste
                  │
IDENTITY       Sembla │ PERI
                  │
PROTOCOL       Ø8 │ CTAD
```

---

## Product Status

| Product | Status | Priority |
|---------|--------|----------|
| Imperium | MVP ✅ | Finish Phase 2 |
| ISSUANCE | MVP ✅ | Beta users |
| CANORA | MVP ✅ | Beta users |
| SELECTR | MVP ✅ | Beta users |
| Palmlion | MVP ✅ | Beta users |
| Sembla | MVP ✅ | Beta users |
| PERI | In Dev 🔨 | Continue |
| Subtaste | In Dev 🔨 | Continue |
| CTAD | In Dev 🔨 | Continue |
| Ø8 | Spec 📋 | When ready |
| Stanvault | Concept 💭 | Defer |
| **COMPND** | **Not Started** | **START NOW** |

---

## Immediate Action Plan

### This Week

1. **Create `taste-ecosystem` repo** on GitHub
   - Use this directory structure
   - Set up GitHub Project

2. **Create `compnd` repo**
   - Initialize Next.js project
   - Implement design system from spec

3. **Create product trackers**
   - One issue per product in `taste-ecosystem`
   - Update status matrix

### Next 2 Weeks

4. **COMPND Foundation** (Weeks 1-2)
   - Auth, database, basic UI
   - Dashboard layout

5. **COMPND Core** (Weeks 3-4)
   - Asset management
   - Income import
   - Charts

### Next Month

6. **COMPND Integration** (Weeks 5-6)
   - Connect to Imperium
   - Aggregate income sources

7. **COMPND Reports** (Weeks 7-8)
   - PDF generation
   - Creative Wealth Report

---

## Claude Code Commands

### Initialize COMPND

```bash
# In your projects directory
npx create-next-app@latest compnd --typescript --tailwind --app --src-dir

# Install dependencies
cd compnd
npx shadcn-ui@latest init
npm install @supabase/supabase-js recharts zustand react-hook-form zod @react-pdf/renderer
```

### Prompt for Claude Code

Copy the spec from `specs/COMPND-SPEC.md` and paste as context, then:

```
Read the COMPND spec I've provided. Start by:

1. Setting up the design system (colors, typography, spacing) in globals.css
2. Creating base components: Card, Button, Badge, Input following the brand
3. Building the dashboard layout with sidebar navigation
4. Creating placeholder pages for all routes

Use the Sage-Ruler brand archetype: sophisticated, premium, dark theme with gold accents.
```

---

## Key Decisions Made

| Decision | Choice | Rationale |
|----------|--------|-----------|
| COMPND positioning | Wealth OS, not just dashboard | Differentiation from Stem/Songtrust |
| Target ICP | HNW diaspora creatives (£150K+/year) | Higher ARPU, less support burden |
| Pricing model | £5K-£25K/year | Advisory-tier positioning |
| Integration priority | Imperium first | You own it, clean data |
| Brand archetype | Sage-Ruler | Authority + wisdom, not rebellion |
| Tech stack | Next.js + Supabase | Fast iteration, familiar tools |

---

## Integration Roadmap

### Phase 1: Internal (Now)
- COMPND ← Imperium (on-chain royalties)
- COMPND ← ISSUANCE (asset data)

### Phase 2: External (Q2 2026)
- COMPND ← Spotify API
- COMPND ← DistroKid/TuneCore exports
- COMPND ← PRO statements (CSV)

### Phase 3: Full Ecosystem (Q3 2026)
- COMPND ← Palmlion (conviction)
- COMPND ← Subtaste (taste intelligence)
- COMPND ← Stanvault (hold rate)

---

## Contact

Questions about the ecosystem? Open an issue in `taste-ecosystem`.
