# SKILL PASSPORT - MASTER PLAN

> **Verifiable skills on the blockchain. Built on Intuition L3.**

---

## 📋 TABLE OF CONTENTS

1. [Project Overview](#project-overview)
2. [Business Model](#business-model)
3. [Technical Architecture](#technical-architecture)
4. [Data Model](#data-model)
5. [Verification System](#verification-system)
6. [Smart Contracts](#smart-contracts)
7. [Implementation Phases](#implementation-phases)
8. [POC Demo Strategy](#poc-demo-strategy)
9. [File Structure](#file-structure)
10. [Next Steps](#next-steps)

---

## 🎯 PROJECT OVERVIEW

### The Problem

- **88% of recruiters verify skills**, but 30% of CVs contain lies
- Traditional certificates are easy to fake (PDF, paper)
- No universal standard for skill verification
- LinkedIn profiles are self-reported

### The Solution: Skill Passport

A verifiable credential platform where:
- **Users** receive blockchain-verified badges from trusted organizations
- **Issuers** (schools, companies, platforms) emit tamper-proof certifications
- **Verifiers** (recruiters, employers) can instantly validate skills
- **All data** lives on Intuition L3 blockchain (low cost, fast, graph-based)

### Key Differentiators

✅ **Blockchain-verified** - Impossible to fake
✅ **Graph-based** - Query relationships (all badges from org X)
✅ **Low cost** - $0.01/badge vs $10+ on Ethereum L1
✅ **Composable** - Multiple orgs can issue same badge template
✅ **Public profiles** - Share your skills via URL/QR code

---

## 💰 BUSINESS MODEL

### Target Segments

#### 1. Bootcamps & Private Tech Schools (Priority)
- **Why**: No state diplomas, need credibility
- **Pricing**: €299/month (up to 100 badges)
- **Examples**: Le Wagon, Ironhack, Simplon

#### 2. MOOC Platforms
- **Why**: PDF certificates have low value
- **Pricing**: €0.50/badge (min €1000/month)
- **Examples**: Udemy, Coursera Enterprise, 360Learning

#### 3. Enterprises (Internal Certifications)
- **Why**: Track compliance training, skill development
- **Pricing**: €2000/month + onboarding
- **Examples**: SAP Expert, AWS Certified (internal)

#### 4. Universities (Long-term)
- **Why**: Supplement diplomas with micro-credentials
- **Pricing**: Custom

### Revenue Projections (Year 1)

- 20 schools @ €499/month = **€120k ARR**
- 100 companies @ €200 one-time = **€20k**
- **Total**: €140k ARR with small client base

### Freemium Model

- **Students**: FREE (receive badges, public profile)
- **Premium students**: €9/month (analytics, customization)
- **Issuers**: Pay to emit badges

---

## 🏗️ TECHNICAL ARCHITECTURE

### Stack

```
Frontend:       Next.js 15 (App Router)
Auth:           Privy (wallet-only authentication)
Blockchain:     Wagmi v2 + Viem
Queries:        React Query + Apollo GraphQL
Styling:        TailwindCSS + shadcn/ui
Chain:          Intuition L3 (Optimistic rollup)
Storage:        IPFS (metadata)
Deployment:     Vercel (free tier for MVP)
```

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────┐
│              SKILL PASSPORT (Next.js App)                 │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Privy Provider (Wallet Auth)                      │  │
│  │  - MetaMask, WalletConnect, Coinbase Wallet       │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Wagmi Provider (Transaction Signing)              │  │
│  │  - Intuition L3 chain                              │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  React Query (Data Fetching & Caching)             │  │
│  │  - GraphQL to Intuition                            │  │
│  │  - IPFS metadata fetching                          │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  Routes:                                                  │
│  - /                    → Landing page                    │
│  - /dashboard           → Issuer dashboard (protected)    │
│  - /profile/[wallet]    → Public skill passport          │
│  - /verify/[badgeId]    → Verify badge authenticity      │
│  - /admin               → Admin panel (verification)      │
│                                                           │
└──────────────────────────────────────────────────────────┘
                        ↓
        ┌───────────────────────────────────┐
        │   INTUITION L3 BLOCKCHAIN         │
        │   - Atoms (entities)              │
        │   - Triples (relationships)       │
        │   - IssuerRegistry (verification) │
        └───────────────────────────────────┘
                        ↓
        ┌───────────────────────────────────┐
        │   IPFS (Metadata Storage)         │
        │   - Badge templates               │
        │   - Credential details            │
        │   - User profiles                 │
        └───────────────────────────────────┘
```

### Why Standalone (Not Integrated with SOFIA)?

- **Focus**: Skill Passport is a complete product, not a feature
- **Privy**: Direct integration (same config as SOFIA)
- **Reusable**: Copy blockchain hooks from SOFIA
- **Scalable**: Can grow independently

---

## 🗂️ DATA MODEL

### Atoms (Entities on Blockchain)

#### 1. User Atom
```typescript
{
  name: "user:0x1234...abcd",
  description: "Marie Dupont - Full Stack Developer",
  url: "https://skillpassport.io/marie",
  image: "ipfs://Qm...avatar",
  type: "user_profile"
}
```

#### 2. Badge Template Atom
```typescript
{
  name: "badge:react-advanced",
  description: "React Advanced Certification",
  url: "https://skillpassport.io/badges/react-advanced",
  image: "ipfs://Qm...badge-icon",
  type: "badge_template",
  ownerWallet: "0x742d35..." // Only this wallet can issue
}
```

#### 3. Organization Atom
```typescript
{
  name: "org:school-42",
  description: "School 42 - Coding Bootcamp",
  url: "https://42.fr",
  image: "ipfs://Qm...logo",
  type: "organization"
}
```

#### 4. Predicate Atom
```typescript
{
  name: "predicate:earned",
  description: "Earned a certification",
  type: "predicate"
}
```

### Triples (Relationships)

#### User earned Badge
```typescript
Triple(
  subject: user:0x1234...abcd,
  predicate: "earned",
  object: badge:react-advanced
)

// Metadata on IPFS:
{
  issuedDate: "2026-02-02",
  issuer: "org:school-42",
  credentialId: "REACT-001",
  expiryDate: null,
  evidence: [
    {
      type: "github",
      value: "https://github.com/marie/react-project",
      description: "Final project"
    }
  ]
}
```

#### Organization issued Badge
```typescript
Triple(
  subject: org:school-42,
  predicate: "issued",
  object: badge:react-advanced
)
```

### TypeScript Types

```typescript
// Badge Template
export interface BadgeTemplate {
  vaultId: string              // Atom ID on blockchain
  slug: string                 // "react-advanced"
  name: string                 // "React Advanced"
  description: string
  category: SkillCategory
  icon: string                 // ipfs://...
  ownerWallet: string          // Who can issue this badge
  organizationName: string
  verified: boolean            // Is issuer verified?
  createdAt: string
}

// Badge Credential (issued to user)
export interface BadgeCredential {
  tripleVaultId: string        // Triple ID
  badgeTemplateId: string
  recipientWallet: string
  recipientName?: string
  issuerWallet: string
  issuerName: string
  issuerVerified: boolean
  issuedDate: string
  expiryDate?: string
  credentialId: string
  evidence?: Evidence[]
  transactionHash: string
}

// Skill Categories
export type SkillCategory =
  | "frontend"
  | "backend"
  | "devops"
  | "design"
  | "data"
  | "mobile"
  | "blockchain"
  | "ai-ml"
  | "other"
```

---

## 🔒 VERIFICATION SYSTEM

### The Problem

**Anyone can create fake badges on the blockchain!**

Example attack:
1. Hacker creates atom: `"badge:fake-mit-diploma"`
2. Hacker creates triple: `(hacker_wallet, "earned", fake_badge)`
3. Badge shows up on Skill Passport!

### The Solution: Multi-Layer Verification

#### Layer 1: Badge Template Ownership ✅
```typescript
// Badge template contains owner wallet
badgeTemplate.ownerWallet = "0x742d35..." // École 42

// When displaying badge, verify:
if (credential.issuerWallet !== badgeTemplate.ownerWallet) {
  show_warning("Unauthorized issuer!")
}
```

#### Layer 2: On-Chain Issuer Registry ✅
```solidity
contract IssuerRegistry {
    mapping(address => IssuerInfo) public issuers;

    struct IssuerInfo {
        bool verified;
        string name;
        string website;
        string logo;
        uint256 verifiedAt;
    }

    function verifyIssuer(address issuer, ...) external onlyAdmin;
    function isVerified(address issuer) external view returns (bool);
}
```

#### Layer 3: Verification UI ✅
```typescript
// Display trust indicators
<VerificationBadge credential={...}>
  - ✓ On-chain existence
  - ✓ Authorized issuer (owner match)
  - ✓ Verified organization (registry)
  - ✓ Not expired

  Trust Score: 100%
</VerificationBadge>
```

### Organization Verification Process

```
┌─────────────────────────────────────────────────────────┐
│  1. ORGANIZATION APPLIES                                 │
│  - Submit form: name, website, wallet, logo, email      │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  2. AUTOMATED CHECKS                                     │
│  - DNS TXT record verification                          │
│  - Email confirmation                                   │
│  - Website exists check                                 │
│  - Social media presence (optional)                     │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  3. MANUAL REVIEW (Admin Dashboard)                     │
│  - Review organization legitimacy                       │
│  - Check documents                                      │
│  - Approve or Reject                                    │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│  4. ON-CHAIN VERIFICATION                                │
│  - Call IssuerRegistry.verifyIssuer()                   │
│  - Store: name, website, logo, proof (IPFS)            │
│  - Emit IssuerVerified event                            │
│  - Organization is now VERIFIED ✅                       │
└─────────────────────────────────────────────────────────┘
```

### Simple DNS Verification

**École 42 wants to be verified:**

1. Submit form with domain `42.fr`
2. Skill Passport generates challenge:
   ```
   Add this DNS TXT record:
   _skillpassport.42.fr TXT "skillpassport-verify=0x742d35..."
   ```
3. École 42 adds DNS record
4. Skill Passport verifies:
   ```bash
   dig TXT _skillpassport.42.fr
   # → skillpassport-verify=0x742d35... ✅
   ```
5. Admin approves → On-chain verification

---

## 📜 SMART CONTRACTS

### IssuerRegistry Contract

**Purpose**: Store verified organizations on-chain

**Key Functions**:
```solidity
// Admin functions
function verifyIssuer(address issuer, string name, ...) external onlyAdmin
function revokeIssuer(address issuer, string reason) external onlyAdmin
function updateIssuer(address issuer, ...) external onlyAdmin

// View functions
function isVerified(address issuer) external view returns (bool)
function getIssuer(address issuer) external view returns (IssuerInfo)
function getAllVerifiedIssuers() external view returns (address[])
```

**Storage**:
```solidity
struct IssuerInfo {
    bool verified;
    string name;
    string website;
    string logo;
    uint256 verifiedAt;
    uint256 revokedAt;
    string verificationProof; // IPFS hash of docs
}
```

**Events**:
```solidity
event IssuerVerified(address indexed issuer, string name, uint256 timestamp)
event IssuerRevoked(address indexed issuer, string reason, uint256 timestamp)
event IssuerUpdated(address indexed issuer, string name)
```

### Deployment Plan

**For MVP/POC**:
- Deploy on Intuition L3 testnet first
- Admin = Your wallet
- Manually verify 2-3 demo organizations
- Cost: ~$0.10

**For Production**:
- Deploy on Intuition L3 mainnet
- Keep admin control initially
- Later: Transfer to DAO/multisig

---

## 📅 IMPLEMENTATION PHASES

### Phase 0: Setup Infrastructure (1 day) ✅
- [x] Init Next.js 15 project
- [x] Setup pnpm workspace
- [x] Install dependencies (Privy, Wagmi, React Query)
- [x] Configure TypeScript

### Phase 1: Core Infrastructure (2 days)
- [ ] Setup Privy provider (wallet auth)
- [ ] Setup Wagmi provider (transaction signing)
- [ ] Setup React Query provider
- [ ] Copy blockchain hooks from SOFIA
  - `useCreateAtom.ts`
  - `lib/clients/viemClients.ts`
  - `lib/services/blockchainService.ts`
  - `ABI/MultiVault.ts`
  - `ABI/SofiaFeeProxy.ts`
- [ ] Create `useCreateTriple.ts` hook
- [ ] Configure Intuition L3 chain

### Phase 2: Smart Contracts (1 day)
- [ ] Write IssuerRegistry.sol
- [ ] Deploy to Intuition L3 testnet
- [ ] Verify 2-3 demo organizations manually
- [ ] Create contract interaction hooks

### Phase 3: Badge System (3 days)
- [ ] Badge template creation flow
  - Form component
  - IPFS icon upload
  - Create atom on-chain
- [ ] Badge issuance flow
  - Select badge template
  - Enter recipient wallet
  - Create triple on-chain
- [ ] Badge listing (issuer dashboard)

### Phase 4: Public Profiles (2 days)
- [ ] Public profile page `/profile/[wallet]`
- [ ] Query user's badges (GraphQL)
- [ ] Display badge grid
- [ ] Generate QR code
- [ ] Share functionality

### Phase 5: Verification (2 days)
- [ ] Verify badge page `/verify/[badgeId]`
- [ ] Badge verification service
- [ ] VerificationBadge component
- [ ] Trust score calculation
- [ ] Blockchain proof links

### Phase 6: Admin Dashboard (2 days)
- [ ] Organization verification requests
- [ ] DNS verification checker
- [ ] Manual review interface
- [ ] Approve/reject flow
- [ ] On-chain verification trigger

### Phase 7: Polish & Deploy (2 days)
- [ ] Landing page
- [ ] Error handling
- [ ] Loading states
- [ ] Responsive design
- [ ] Deploy to Vercel
- [ ] Test end-to-end

**Total: ~2 weeks solo dev**

---

## 🎬 POC DEMO STRATEGY FOR INTUITION

### Goal
Present a working POC to Intuition team that showcases:
1. Real use case for their L3
2. Graph capabilities (atoms + triples)
3. Low transaction costs
4. Scalability potential

### Demo Setup (Before Pitch)

**1. Deploy Contracts**
- IssuerRegistry on Intuition L3

**2. Create Demo Organizations**
- École 42 (verified ✅)
- Udemy (verified ✅)
- Acme Corp (unverified ⚠️)

**3. Create Badge Templates**
- React Advanced (owner: École 42)
- Python Expert (owner: Udemy)
- DevOps Fundamentals (owner: École 42)
- UI/UX Design (owner: Udemy)
- Blockchain Developer (owner: Acme Corp - unverified)

**4. Create Demo Users**
- Marie Dupont (5 badges)
- John Doe (3 badges)
- Sarah Chen (7 badges)

**5. Issue Badges**
- 15 total badges issued
- Mix of verified and unverified issuers

### Live Demo Flow (5 minutes)

**Slide 1: Problem** (30s)
> "88% of recruiters verify skills, but 30% of CVs contain lies"

**Slide 2: Solution** (30s)
> "Skill Passport - Verifiable credentials on Intuition L3"

**Demo 1: Issuer Dashboard** (1 min)
1. Connect wallet (École 42)
2. Dashboard → "Issue Badge"
3. Select "React Advanced"
4. Enter Marie's wallet
5. Add credential details
6. Click "Issue" → Transaction sent
7. Show transaction confirmed
8. Badge issued successfully ✅

**Demo 2: Public Profile** (1 min)
1. Navigate to `skillpassport.io/profile/marie`
2. Show all 5 badges
3. Click on "React Advanced" badge
4. Show issuer: École 42 ✓ Verified
5. Show issue date, credential ID
6. Show QR code
7. "Impossible to fake - it's on the blockchain"

**Demo 3: Verification** (1 min)
1. Scan QR code with phone (or click link)
2. Badge details appear
3. Show verification checks:
   - ✓ On-chain existence
   - ✓ Authorized issuer
   - ✓ Verified organization
   - ✓ Not expired
4. Trust Score: 100%
5. Link to Intuition explorer

**Demo 4: Graph Visualization** (1 min)
1. Open Intuition explorer
2. Show Marie's user atom
3. Show all triples (earned badges)
4. Show badge template atoms
5. Show issuer atoms
6. "This is the skill graph - query relationships"

**Slide 3: Why Intuition?** (30s)
- Low cost: $0.01/badge vs $10+ on L1
- Graph queries (not possible on regular blockchain)
- Deduplication (badge templates shared)
- Fast (L3 speed)

**Slide 4: Traction & Roadmap** (30s)
- Target: Bootcamps, MOOCs, enterprises
- Revenue model: €299-2000/month
- Roadmap:
  - v1: Job marketplace integration
  - v2: AI skill matching
  - v3: Multi-chain support

### Key Metrics to Highlight

- **15 badges issued** in single batch = $0.15 total
- **Same on Ethereum L1** = $150+ (1000x cheaper)
- **Query time**: <100ms (graph database advantage)
- **Verification**: Instant (on-chain proof)

### What Intuition Team Should See

1. ✅ **Real use case** - Not just another DeFi toy
2. ✅ **Graph capabilities** - Leveraging their unique feature
3. ✅ **Scalability** - Batch operations, low cost
4. ✅ **B2B revenue model** - Sustainable business
5. ✅ **Network effect** - More issuers = more value

---

## 📁 FILE STRUCTURE

```
skill-passport/
├── app/
│   ├── layout.tsx                  # Root layout with providers
│   ├── page.tsx                    # Landing page
│   ├── providers.tsx               # Privy + Wagmi + React Query
│   │
│   ├── dashboard/
│   │   ├── layout.tsx              # Protected layout
│   │   ├── page.tsx                # Dashboard home
│   │   ├── create-badge/
│   │   │   └── page.tsx            # Create badge template
│   │   └── issue/
│   │       └── page.tsx            # Issue badge to user
│   │
│   ├── profile/
│   │   └── [wallet]/
│   │       └── page.tsx            # Public skill passport
│   │
│   ├── verify/
│   │   └── [badgeId]/
│   │       └── page.tsx            # Verify badge
│   │
│   ├── admin/
│   │   ├── page.tsx                # Admin dashboard
│   │   └── verification-requests/
│   │       └── page.tsx            # Review org requests
│   │
│   └── api/
│       ├── verification/
│       │   ├── request/route.ts    # Submit verification request
│       │   └── dns-check/route.ts  # Check DNS TXT record
│       └── ipfs/
│           └── pin/route.ts        # Server-side IPFS pinning
│
├── components/
│   ├── ui/                         # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── form.tsx
│   │   └── ...
│   │
│   ├── auth/
│   │   ├── wallet-connect-button.tsx
│   │   └── protected-route.tsx
│   │
│   ├── badge/
│   │   ├── badge-card.tsx
│   │   ├── badge-form.tsx
│   │   ├── badge-grid.tsx
│   │   ├── badge-detail.tsx
│   │   └── verification-badge.tsx
│   │
│   ├── issuer/
│   │   ├── verified-badge.tsx
│   │   └── verification-form.tsx
│   │
│   ├── profile/
│   │   ├── profile-header.tsx
│   │   ├── skills-grid.tsx
│   │   └── qr-code.tsx
│   │
│   └── layout/
│       ├── navbar.tsx
│       └── footer.tsx
│
├── hooks/
│   ├── auth/
│   │   └── useAuth.ts              # Privy wrapper
│   │
│   ├── blockchain/
│   │   ├── useCreateAtom.ts        # From SOFIA
│   │   ├── useCreateTriple.ts      # New
│   │   └── useQueryAtoms.ts        # GraphQL queries
│   │
│   └── badge/
│       ├── useCreateBadge.ts
│       ├── useIssueBadge.ts
│       └── useUserBadges.ts
│
├── lib/
│   ├── clients/
│   │   ├── viemClients.ts          # From SOFIA
│   │   └── graphqlClient.ts        # Apollo client
│   │
│   ├── services/
│   │   ├── blockchainService.ts    # From SOFIA
│   │   ├── badgeService.ts
│   │   ├── verificationService.ts
│   │   └── ipfsService.ts
│   │
│   ├── contracts/
│   │   └── issuerRegistry.ts       # Contract interactions
│   │
│   ├── config/
│   │   ├── chains.ts               # Intuition L3 config
│   │   ├── contracts.ts            # Contract addresses
│   │   └── privy.ts                # Privy config
│   │
│   └── utils/
│       ├── formatters.ts
│       └── validators.ts
│
├── types/
│   ├── auth.ts
│   ├── badge.ts
│   ├── blockchain.ts               # From SOFIA
│   ├── profile.ts
│   └── verification.ts
│
├── contracts/                      # Smart contracts
│   ├── IssuerRegistry.sol
│   ├── deploy.ts
│   └── test/
│       └── IssuerRegistry.test.ts
│
├── ABI/
│   ├── MultiVault.ts               # From SOFIA
│   ├── SofiaFeeProxy.ts            # From SOFIA (if using)
│   └── IssuerRegistry.ts
│
├── public/
│   ├── logo.svg
│   └── badge-templates/
│
├── .env.example
├── .env.local
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── pnpm-lock.yaml
├── README.md
└── PLAN.md                         # This file
```

---

## 🚀 NEXT STEPS

### Immediate (This Week)

1. **Setup Providers** (`app/providers.tsx`)
   - Privy configuration
   - Wagmi configuration
   - React Query setup

2. **Copy Blockchain Hooks from SOFIA**
   - `useCreateAtom.ts`
   - `viemClients.ts`
   - `blockchainService.ts`
   - ABIs

3. **Create `useCreateTriple.ts`**
   - For badge issuance (user → earned → badge)

4. **Write IssuerRegistry.sol**
   - Deploy to Intuition L3 testnet
   - Test verification flow

### This Month (MVP)

5. **Build Badge Creation Flow**
   - Form to create badge templates
   - IPFS upload for icons
   - On-chain atom creation

6. **Build Badge Issuance Flow**
   - Select badge + enter wallet
   - Create triple on-chain

7. **Build Public Profile**
   - Query user's badges via GraphQL
   - Display badge grid
   - QR code generation

8. **Build Verification Page**
   - Verify badge authenticity
   - Trust score calculation
   - Blockchain proof links

9. **Polish & Deploy**
   - Landing page
   - Error handling
   - Deploy to Vercel

### Preparation for Intuition Demo

10. **Create Demo Data**
    - 3 organizations
    - 10 badge templates
    - 3 user profiles
    - 15 badges issued

11. **Rehearse Demo**
    - 5-minute pitch
    - Live demo flow
    - Q&A preparation

12. **Prepare Materials**
    - Slide deck
    - Demo video (backup)
    - One-pager
    - Metrics sheet

---

## 📊 SUCCESS METRICS

### POC Success Criteria

- ✅ 3 organizations created (1 verified, 2 not)
- ✅ 10 badge templates on-chain
- ✅ 3 demo user profiles
- ✅ 15 badges issued successfully
- ✅ Public profiles accessible and shareable
- ✅ QR code verification working
- ✅ Graph visible on Intuition explorer
- ✅ Demo runs smoothly in <5 minutes

### Production Metrics (Post-POC)

- **Month 1**: 5 paying issuers
- **Month 3**: 20 paying issuers
- **Month 6**: 100 paying issuers, 10k badges issued
- **Year 1**: €140k ARR

---

## 🔗 IMPORTANT LINKS

### Development
- **Intuition Docs**: https://docs.intuition.systems
- **Intuition GraphQL**: [Get from Intuition team]
- **Privy Docs**: https://docs.privy.io
- **Wagmi Docs**: https://wagmi.sh
- **shadcn/ui**: https://ui.shadcn.com

### Deployment
- **Vercel**: https://vercel.com (free tier)
- **IPFS**: Via Intuition's pinning service

### Blockchain
- **Intuition Explorer**: [Get from Intuition team]
- **Chain ID**: [Get from Intuition team]
- **RPC URL**: [Get from Intuition team]

---

## 📝 NOTES

### Key Decisions Made

1. **Standalone app** (not integrated with SOFIA landing page)
   - Reason: Focus, clarity, scalability

2. **On-chain registry** for verified issuers
   - Reason: Decentralized, tamper-proof, transparent

3. **Badge template ownership** (ownerWallet field)
   - Reason: Prevent unauthorized badge issuance

4. **DNS verification** for organizations
   - Reason: Simple, credible, standard practice

5. **Manual admin approval** (for MVP)
   - Reason: Quality control, later can transition to DAO

### Open Questions

- [ ] Exact Intuition L3 chain ID and RPC URL?
- [ ] GraphQL endpoint for querying atoms/triples?
- [ ] IPFS pinning service details?
- [ ] Gas costs on Intuition L3?
- [ ] Best time to present POC to Intuition?

---

## 🎯 VISION

**Short-term (3 months)**
- Launch MVP
- Sign 10 paying customers
- Present POC to Intuition
- Validate product-market fit

**Medium-term (6 months)**
- 50 paying customers
- Job marketplace integration
- Mobile app
- API for integrations

**Long-term (1 year)**
- Standard for on-chain credentials
- Integration with major platforms (LinkedIn, Indeed)
- Multi-chain support
- DAO governance for issuer verification

---

**Built with ❤️ on Intuition L3**
