# TASTE ECOSYSTEM ARCHITECTURE

## Overview

A compound ecosystem of 12+ products building financial and cultural infrastructure for the AI-native music economy.

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    WEALTH LAYER                                         │
│                                                                                         │
│                              ┌─────────────────────┐                                    │
│                              │       COMPND        │                                    │
│                              │  Creative Wealth OS │                                    │
│                              │  TradFi Bridge      │                                    │
│                              └──────────┬──────────┘                                    │
│                                         │                                               │
│                          Aggregates all data flows below                                │
└─────────────────────────────────────────┼───────────────────────────────────────────────┘
                                          │
┌─────────────────────────────────────────┼───────────────────────────────────────────────┐
│                              APPLICATION LAYER                                          │
│                                         │                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──┴───────────┐  ┌──────────────┐                │
│  │   Stanvault  │  │   Palmlion   │  │   Imperium   │  │   ISSUANCE   │                │
│  │  Hold Rate   │  │  Conviction  │  │   Royalty    │  │    Asset     │                │
│  │   (Global)   │  │   (Africa)   │  │  Settlement  │  │   Registry   │                │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                │
│         │                 │                 │                 │                         │
│         └─────────────────┴────────┬────────┴─────────────────┘                         │
│                                    │                                                    │
└────────────────────────────────────┼────────────────────────────────────────────────────┘
                                     │
┌────────────────────────────────────┼────────────────────────────────────────────────────┐
│                           CREDENTIALING LAYER                                           │
│                                    │                                                    │
│         ┌──────────────┐  ┌────────┴───────┐  ┌──────────────┐                         │
│         │    SELECTR   │──│     CANORA     │──│   Subtaste   │                         │
│         │  Taste Game  │  │ JAM→PLATE→CANON│  │Psychometrics │                         │
│         └──────────────┘  └────────────────┘  └──────────────┘                         │
│                                                                                         │
└────────────────────────────────────┼────────────────────────────────────────────────────┘
                                     │
┌────────────────────────────────────┼────────────────────────────────────────────────────┐
│                         SYNTHETIC IDENTITY LAYER                                        │
│                                    │                                                    │
│                   ┌──────────────┐ │ ┌──────────────┐                                  │
│                   │    Sembla    │─┼─│     PERI     │                                  │
│                   │  AI Avatars  │ │ │  AI Voice    │                                  │
│                   └──────────────┘ │ └──────────────┘                                  │
│                                    │                                                    │
└────────────────────────────────────┼────────────────────────────────────────────────────┘
                                     │
┌────────────────────────────────────┼────────────────────────────────────────────────────┐
│                              PROTOCOL LAYER                                             │
│                                    │                                                    │
│                   ┌──────────────┐ │ ┌──────────────┐                                  │
│                   │      Ø8      │─┴─│     CTAD     │                                  │
│                   │  Provenance  │   │   Metadata   │                                  │
│                   └──────────────┘   └──────────────┘                                  │
│                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Architecture

### Inbound to COMPND (Wealth Aggregation)

| Source | Data Type | Flow |
|--------|-----------|------|
| **Imperium** | On-chain royalty settlements, split configurations | Real-time via Polygon events |
| **ISSUANCE** | Asset valuations, fractional ownership data | API pull |
| **Palmlion** | Conviction scores, superfan metrics | Webhook on score update |
| **Stanvault** | Hold rates, retention metrics | API pull |
| **Subtaste** | Taste intelligence, psychometric profiles | API pull |
| **CANORA** | Credentialing status (JAM/PLATE/CANON) | Webhook on graduation |
| **External PROs** | Off-chain royalties (ASCAP, BMI, PRS, GEMA) | CSV import / API where available |
| **Distributors** | Streaming revenue (DistroKid, TuneCore, etc.) | CSV import / OAuth where available |
| **Sync Agencies** | Sync licensing revenue | Manual / CSV import |

### Protocol Layer Integrations

| Protocol | Function | Integrates With |
|----------|----------|-----------------|
| **Ø8** | Provenance declarations | ISSUANCE (asset metadata), CANORA (credentialing), Imperium (rights verification) |
| **CTAD** | Metadata transport | All products (universal identifier layer) |

### Cross-Product Chainlinks

```
SELECTR ──signals──► CANORA ──graduates──► ISSUANCE
                        │
                        └──webhook──► COMPND (credentialing status)

Palmlion ──conviction──► Artist Profile ◄──hold-rate── Stanvault
                              │
                              └──► COMPND (unified fan intelligence)

Sembla ──consent-chain──► Brand Campaigns
PERI ──voice-license──► 
        │
        └──► COMPND (synthetic identity asset valuation)

Imperium ──settlements──► COMPND (on-chain income)
ISSUANCE ──assets──► COMPND (collectible valuations)
```

---

## Shared Infrastructure

### Identity Layer
All products should share a unified identity system:
- **Wallet-based** for Web3-native users (Polygon address)
- **Email-based** for Web2 users
- **Telco OTP** for African markets (Palmlion)
- **Mapping table** linking all identity types to single user profile

### Economic Layer
- **USDC** as settlement currency (Imperium, ISSUANCE)
- **Fiat bridge** needed for COMPND (TradFi integration)
- **Fractional tokens** (ERC-1155) for fan investment

### Data Layer
- **Supabase** as shared backend where applicable
- **Polygon** for on-chain state
- **IPFS/Arweave** for immutable storage
- **Redis** for real-time caching

---

## Product Status Matrix

| Product | Layer | Status | MVP Complete | Users |
|---------|-------|--------|--------------|-------|
| **Ø8** | Protocol | Spec | ❌ | - |
| **CTAD** | Protocol | In Dev | ❌ | - |
| **Sembla** | Synthetic Identity | Built | ✅ | - |
| **PERI** | Synthetic Identity | In Dev | ❌ | - |
| **SELECTR** | Credentialing | Built | ✅ | - |
| **CANORA** | Credentialing | Built | ✅ | - |
| **Subtaste** | Credentialing | In Dev | ❌ | - |
| **Stanvault** | Application | Concept | ❌ | - |
| **Palmlion** | Application | Built | ✅ | - |
| **Imperium** | Application | MVP Complete | ✅ | - |
| **ISSUANCE** | Application | Built | ✅ | - |
| **COMPND** | Wealth | Not Started | ❌ | - |

---

## Modular vs. Integrated Decision Framework

### Definitely Together (Deep Integration)
These products share so much data/identity that they should be tightly coupled:

1. **SELECTR → CANORA → ISSUANCE** (Taste Ecosystem core)
   - Same user journey: play game → earn credentials → mint assets
   - Shared identity required
   - Same deployment

2. **Imperium ↔ ISSUANCE**
   - Both on Polygon
   - Both handle royalty/ownership
   - Could share smart contract infrastructure

3. **Sembla ↔ PERI**
   - Both synthetic identity
   - Same consent-as-code architecture
   - Same brand licensing use cases

### Modular (API Integration)
These products serve different ICPs or have standalone value:

1. **Palmlion** - Africa-specific, telco infrastructure
2. **Stanvault** - Global, premium subscription model
3. **COMPND** - HNW advisory, TradFi bridge

### Protocol Layer (Foundational)
Must be integrated everywhere but remain protocol-level:

1. **Ø8** - Provenance standard
2. **CTAD** - Metadata transport

---

## Holding Company Structure

```
TASTE HOLDINGS
├── TASTE Protocol Foundation (non-profit)
│   ├── Ø8 (open standard)
│   └── CTAD (open standard)
│
├── TASTE Studios (product company)
│   ├── Core Ecosystem
│   │   ├── SELECTR
│   │   ├── CANORA
│   │   └── ISSUANCE
│   │
│   ├── Settlement Infrastructure
│   │   └── Imperium
│   │
│   └── Intelligence
│       └── Subtaste
│
├── COMPND (separate entity - regulated fintech)
│   └── Creative Wealth OS
│
├── Palmlion (Africa-focused entity)
│   └── Conviction scoring
│
├── Stanvault (consumer subscription)
│   └── Hold rate discovery
│
└── Synthetic Identity (could be separate or under Studios)
    ├── Sembla (likeness)
    └── PERI (voice)
```

---

## Integration Priority Order

### Phase 1: Core Infrastructure (Now)
1. Finish Imperium Phase 2
2. Build COMPND MVP
3. Establish shared identity layer

### Phase 2: Data Flows (Q2 2026)
1. Imperium → COMPND pipeline
2. ISSUANCE → COMPND pipeline
3. Palmlion → COMPND pipeline

### Phase 3: Full Integration (Q3-Q4 2026)
1. Unified dashboard across products
2. Single sign-on
3. Cross-product analytics

---

## Technical Decisions Needed

1. **Shared Auth System**: Clerk? Auth0? Custom?
2. **Shared Database**: Supabase for all products? Separate instances?
3. **API Gateway**: Kong? AWS API Gateway? Direct?
4. **Event Bus**: For cross-product webhooks - Kafka? Redis Pub/Sub?
5. **Monorepo vs. Polyrepo**: Single codebase or separate repos?

---

## Next Steps

1. Review this architecture
2. Confirm product status matrix
3. Prioritize COMPND build
4. Establish project management workflow (GitHub Projects)
