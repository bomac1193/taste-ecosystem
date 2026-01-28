# COMPND BUILD SPECIFICATION

## Product Definition

**Name:** COMPND (pronounced "comp-end")
**Tagline:** Creative Wealth OS
**Domain:** compnd.ai / compnd.com
**Thesis:** The first platform that makes diaspora creative IP visible, bankable, and collectively powerful.

---

## Brand Archetype: The Sage-Ruler Hybrid

COMPND operates at the intersection of wisdom (Sage) and legitimate authority (Ruler). It doesn't rebel against the financial system—it makes creators legible to it while preserving their sovereignty.

### Brand Voice
- **Confident, not aggressive** — "Your wealth is already here. We make it visible."
- **Sophisticated, not elitist** — Accessible language, premium feel
- **Grounded, not hype** — Data-driven, no crypto-bro energy
- **Pan-African elegance** — Subtle cultural references, never tokenizing

### Brand Personality
- The advisor who already knows your situation before you explain it
- The bridge between creative chaos and financial order
- The quiet authority in the room

### Tone Examples
✅ "Your catalog generated £347,000 in the last 12 months. Here's what that's worth."
✅ "Banks see streams. We see assets."
✅ "Compound your creative wealth."

❌ "Unlock your earning potential!" (too SaaS-y)
❌ "Break free from the system!" (too rebellious)
❌ "Revolutionary AI-powered..." (too hype)

---

## Visual Identity

### Color Palette

```css
:root {
  /* Primary */
  --obsidian: #0D0D0D;          /* Primary background */
  --ivory: #F5F2EB;              /* Primary text on dark */
  --gold: #C9A962;               /* Accent, wealth signifier */
  
  /* Secondary */
  --slate: #2D2D2D;              /* Cards, elevated surfaces */
  --pewter: #6B6B6B;             /* Secondary text */
  --bone: #E8E4DC;               /* Borders, dividers */
  
  /* Semantic */
  --success: #4A7C59;            /* Green - money in */
  --warning: #B8860B;            /* Dark gold - attention */
  --error: #8B3A3A;              /* Muted red - money out/issues */
  
  /* Gradients */
  --wealth-gradient: linear-gradient(135deg, #C9A962 0%, #8B7355 100%);
  --surface-gradient: linear-gradient(180deg, #1A1A1A 0%, #0D0D0D 100%);
}
```

### Typography

```css
/* Primary: Editorial serif for headlines */
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&display=swap');

/* Secondary: Clean sans for body/UI */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap');

/* Monospace: For numbers/data */
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&display=swap');

:root {
  --font-display: 'Cormorant Garamond', Georgia, serif;
  --font-body: 'Inter', -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}

/* Scale */
--text-xs: 0.75rem;    /* 12px */
--text-sm: 0.875rem;   /* 14px */
--text-base: 1rem;     /* 16px */
--text-lg: 1.125rem;   /* 18px */
--text-xl: 1.25rem;    /* 20px */
--text-2xl: 1.5rem;    /* 24px */
--text-3xl: 2rem;      /* 32px */
--text-4xl: 2.5rem;    /* 40px */
--text-5xl: 3.5rem;    /* 56px */
```

### Spacing System

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
--space-24: 6rem;     /* 96px */
```

### Border Radius

```css
--radius-sm: 4px;
--radius-md: 8px;
--radius-lg: 12px;
--radius-xl: 16px;
--radius-full: 9999px;
```

### Shadows

```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.4);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.5);
--shadow-gold: 0 0 20px rgba(201, 169, 98, 0.15);
```

---

## Component Library

### Cards

```jsx
// Wealth Card - for displaying financial metrics
<div className="bg-slate rounded-xl p-6 border border-bone/10">
  <p className="text-pewter text-sm font-body uppercase tracking-wider">
    Total Catalog Value
  </p>
  <p className="text-ivory text-4xl font-display font-semibold mt-2">
    £2,340,000
  </p>
  <p className="text-success text-sm font-mono mt-1">
    +12.4% from last quarter
  </p>
</div>

// Asset Card - for individual IP assets
<div className="bg-slate rounded-xl overflow-hidden border border-bone/10">
  <div className="aspect-square bg-obsidian">
    {/* Album art or waveform visualization */}
  </div>
  <div className="p-4">
    <h3 className="text-ivory font-display text-xl">Track Title</h3>
    <p className="text-pewter text-sm mt-1">Est. value: £45,000</p>
  </div>
</div>
```

### Buttons

```jsx
// Primary - Gold accent
<button className="bg-gold text-obsidian font-body font-medium px-6 py-3 rounded-lg hover:bg-gold/90 transition-colors">
  Generate Report
</button>

// Secondary - Outlined
<button className="border border-bone/20 text-ivory font-body font-medium px-6 py-3 rounded-lg hover:bg-slate transition-colors">
  View Details
</button>

// Ghost - Text only
<button className="text-gold font-body font-medium px-4 py-2 hover:text-gold/80 transition-colors">
  Learn More →
</button>
```

### Data Displays

```jsx
// Metric Row
<div className="flex justify-between items-center py-4 border-b border-bone/10">
  <span className="text-pewter font-body">Streaming Revenue</span>
  <span className="text-ivory font-mono">£127,340</span>
</div>

// Percentage Bar
<div className="w-full bg-slate rounded-full h-2">
  <div 
    className="bg-gold h-2 rounded-full" 
    style={{ width: '67%' }}
  />
</div>

// Status Badge
<span className="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium bg-success/20 text-success">
  Verified
</span>
```

### Navigation

```jsx
// Sidebar
<nav className="w-64 bg-obsidian border-r border-bone/10 h-screen p-6">
  <div className="text-gold font-display text-2xl font-semibold mb-8">
    COMPND
  </div>
  <ul className="space-y-2">
    <li>
      <a className="flex items-center gap-3 px-4 py-3 rounded-lg bg-slate text-ivory">
        <DashboardIcon />
        Dashboard
      </a>
    </li>
    <li>
      <a className="flex items-center gap-3 px-4 py-3 rounded-lg text-pewter hover:text-ivory hover:bg-slate/50 transition-colors">
        <AssetsIcon />
        Assets
      </a>
    </li>
  </ul>
</nav>
```

---

## Page Layouts

### Dashboard

```
┌─────────────────────────────────────────────────────────────────────┐
│ COMPND                                              [User] [Settings]│
├──────────┬──────────────────────────────────────────────────────────┤
│          │                                                          │
│ Dashboard│  Welcome back, {Name}                                    │
│ ────────│                                                          │
│ Assets   │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐     │
│ Income   │  │ Total Wealth │ │ This Month   │ │ Pending      │     │
│ Reports  │  │ £2,340,000   │ │ £47,230      │ │ £12,400      │     │
│ Settings │  └──────────────┘ └──────────────┘ └──────────────┘     │
│          │                                                          │
│          │  Income Streams ─────────────────────────────────────    │
│          │  ┌─────────────────────────────────────────────────┐    │
│          │  │ [Chart: Stacked area showing income by source]  │    │
│          │  └─────────────────────────────────────────────────┘    │
│          │                                                          │
│          │  Top Performing Assets ──────────────────────────────    │
│          │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐           │
│          │  │ Track1 │ │ Track2 │ │ Track3 │ │ Track4 │           │
│          │  └────────┘ └────────┘ └────────┘ └────────┘           │
│          │                                                          │
└──────────┴──────────────────────────────────────────────────────────┘
```

### Creative Wealth Report

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CREATIVE WEALTH REPORT                           │
│                    Prepared for: {Artist Name}                      │
│                    Generated: {Date}                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  EXECUTIVE SUMMARY                                                  │
│  ─────────────────                                                  │
│  Total Portfolio Value: £2,340,000                                  │
│  Annual Income (TTM): £347,000                                      │
│  Income Stability Score: 8.4/10                                     │
│  Growth Trajectory: +24% YoY                                        │
│                                                                     │
│  INCOME BREAKDOWN                                                   │
│  ────────────────                                                   │
│  Streaming          £127,340    36.7%  ████████████░░░░░░░░        │
│  Sync Licensing     £98,200     28.3%  █████████░░░░░░░░░░░        │
│  Publishing         £67,400     19.4%  ██████░░░░░░░░░░░░░░        │
│  Performance        £54,060     15.6%  █████░░░░░░░░░░░░░░░        │
│                                                                     │
│  ASSET VALUATION                                                    │
│  ───────────────                                                    │
│  [Table of top 20 assets with estimated values]                     │
│                                                                     │
│  BANKABILITY ASSESSMENT                                             │
│  ─────────────────────                                              │
│  Recommended Credit Limit: £150,000 - £250,000                      │
│  Collateral Quality: A-                                             │
│  Income Verification: ✓ Verified across 4 sources                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Technical Architecture

### Stack

```yaml
Frontend:
  Framework: Next.js 14 (App Router)
  Styling: TailwindCSS
  Components: shadcn/ui (customized)
  Charts: Recharts
  State: Zustand
  Forms: React Hook Form + Zod

Backend:
  Runtime: Node.js
  Framework: Express or Next.js API routes
  Database: Supabase (PostgreSQL)
  Auth: Supabase Auth or Clerk
  Queue: Inngest or Trigger.dev
  
Integrations:
  Blockchain: Polygon (read from Imperium)
  Storage: Supabase Storage / IPFS
  Email: Resend
  PDF: React-PDF

External APIs:
  - Imperium (on-chain royalties)
  - ISSUANCE (asset valuations)
  - Palmlion (conviction scores)
  - Spotify API (streaming data)
  - Various PRO APIs (where available)
```

### Database Schema (Core Tables)

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  name TEXT,
  wallet_address TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Assets (IP catalog)
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  type TEXT NOT NULL, -- 'track', 'album', 'catalog', 'sync_placement'
  title TEXT NOT NULL,
  isrc TEXT,
  iswc TEXT,
  metadata JSONB,
  estimated_value DECIMAL(12,2),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Income Streams
CREATE TABLE income_streams (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  asset_id UUID REFERENCES assets(id),
  source TEXT NOT NULL, -- 'spotify', 'apple_music', 'prs', 'ascap', 'sync', 'imperium'
  amount DECIMAL(12,2) NOT NULL,
  currency TEXT DEFAULT 'GBP',
  period_start DATE,
  period_end DATE,
  raw_data JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Reports
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  type TEXT NOT NULL, -- 'wealth_report', 'income_summary', 'tax_export'
  status TEXT DEFAULT 'generating',
  data JSONB,
  pdf_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Integrations
CREATE TABLE integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  provider TEXT NOT NULL, -- 'spotify', 'distrokid', 'prs', 'imperium', etc.
  credentials JSONB, -- encrypted
  status TEXT DEFAULT 'pending',
  last_sync TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### API Routes

```
/api/auth/*              - Authentication
/api/users/me            - Current user profile
/api/assets              - CRUD for assets
/api/assets/[id]/value   - Get/update asset valuation
/api/income              - Income stream management
/api/income/import       - Bulk import from CSV/API
/api/reports             - Generate/list reports
/api/reports/[id]/pdf    - Download PDF
/api/integrations        - Manage connected services
/api/integrations/sync   - Trigger data sync
/api/webhooks/imperium   - Receive on-chain events
/api/webhooks/palmlion   - Receive conviction updates
```

---

## MVP Features (M4 Milestone)

### Must Have
- [ ] User authentication (email + wallet)
- [ ] Manual asset entry (title, ISRC, ownership %)
- [ ] CSV import for income (Spotify, PRO statements)
- [ ] Dashboard with total income/assets
- [ ] Basic valuation (multiple of annual income)
- [ ] Generate PDF Creative Wealth Report
- [ ] Imperium integration (read on-chain royalties)

### Nice to Have (Post-MVP)
- [ ] Spotify OAuth direct import
- [ ] PRO API integrations
- [ ] Palmlion conviction data
- [ ] Tax jurisdiction reporting
- [ ] Remittance optimization
- [ ] Bank/lender directory

---

## Development Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Next.js project setup with Tailwind
- [ ] Design system implementation (colors, typography, components)
- [ ] Supabase setup (auth, database)
- [ ] Basic routing and layouts

### Phase 2: Core Features (Week 3-4)
- [ ] User authentication flow
- [ ] Asset management CRUD
- [ ] Income entry and CSV import
- [ ] Dashboard with charts

### Phase 3: Integration (Week 5-6)
- [ ] Imperium blockchain reader
- [ ] Income aggregation engine
- [ ] Basic valuation algorithm

### Phase 4: Reports (Week 7-8)
- [ ] Report generation logic
- [ ] PDF rendering
- [ ] Creative Wealth Report template

### Phase 5: Polish (Week 9-10)
- [ ] Error handling
- [ ] Loading states
- [ ] Mobile responsiveness
- [ ] Testing

---

## Claude Code Prompt

Use this prompt to initialize the project:

```
Create a Next.js 14 application called COMPND - a Creative Wealth OS for music creators.

Tech Stack:
- Next.js 14 with App Router
- TailwindCSS for styling
- Supabase for auth and database
- shadcn/ui for base components
- Recharts for data visualization
- React Hook Form + Zod for forms

Design System:
- Dark theme with obsidian (#0D0D0D) background
- Gold (#C9A962) as primary accent
- Ivory (#F5F2EB) for text
- Cormorant Garamond for display headings
- Inter for body text
- JetBrains Mono for numbers/data

Brand: Sophisticated, premium feel. Think private bank meets music industry. No crypto-bro energy. The Sage-Ruler archetype.

Core Pages:
1. Landing page (marketing)
2. Login/Signup
3. Dashboard (overview of wealth)
4. Assets (list and detail views)
5. Income (entries and import)
6. Reports (generate and download)
7. Settings

Start with the design system and component library, then build out the pages.

Reference the full spec at: /path/to/COMPND-SPEC.md
```

---

## File Structure

```
compnd/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── signup/
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── page.tsx           # Dashboard
│   │   ├── assets/
│   │   ├── income/
│   │   ├── reports/
│   │   └── settings/
│   ├── (marketing)/
│   │   ├── layout.tsx
│   │   └── page.tsx           # Landing
│   ├── api/
│   │   ├── auth/
│   │   ├── assets/
│   │   ├── income/
│   │   ├── reports/
│   │   └── webhooks/
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── ui/                    # shadcn/ui components
│   ├── dashboard/
│   ├── assets/
│   ├── income/
│   ├── reports/
│   └── shared/
├── lib/
│   ├── supabase/
│   ├── imperium/              # Blockchain integration
│   ├── valuation/             # Asset valuation logic
│   └── utils.ts
├── styles/
│   └── design-tokens.css
├── types/
│   └── index.ts
└── public/
    └── fonts/
```

---

## Success Metrics

| Metric | Target (MVP) | Target (6 months) |
|--------|--------------|-------------------|
| Users | 50 beta | 500 |
| Assets tracked | 500 | 10,000 |
| Income aggregated | £1M | £50M |
| Reports generated | 100 | 2,000 |
| Integrations live | 2 (Imperium, CSV) | 5+ |

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| PRO API access | Start with CSV, negotiate APIs with traction |
| Valuation accuracy | Clear disclaimers, conservative multiples |
| Regulatory (financial advice) | "Informational only" disclaimers, no direct advice |
| User trust | Privacy-first, no data sharing without consent |
| Integration complexity | Modular architecture, one integration at a time |
