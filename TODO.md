# Skill Passport - TODO List

## 🚀 Phase 1: Core Infrastructure (Week 1)

### Setup & Configuration
- [ ] Install additional dependencies
  ```bash
  pnpm add @privy-io/react-auth @privy-io/wagmi
  pnpm add @tanstack/react-query @apollo/client graphql
  pnpm add @0xintuition/graphql
  pnpm add wagmi viem
  pnpm add lucide-react class-variance-authority clsx tailwind-merge
  ```
- [ ] Setup shadcn/ui
  ```bash
  npx shadcn@latest init
  npx shadcn@latest add button card dialog form input label separator progress tooltip badge alert
  ```
- [ ] Configure Privy in `app/providers.tsx`
- [ ] Configure Wagmi for Intuition L3
- [ ] Configure React Query
- [ ] Create `.env.local` from `.env.example`

### Copy Files from SOFIA
- [ ] Copy `hooks/useCreateAtom.ts`
- [ ] Copy `lib/clients/viemClients.ts`
- [ ] Copy `lib/services/blockchainService.ts`
- [ ] Copy `lib/config/chainConfig.ts`
- [ ] Copy `ABI/MultiVault.ts`
- [ ] Copy `ABI/SofiaFeeProxy.ts`
- [ ] Copy `types/blockchain.ts`

### New Hooks & Services
- [ ] Create `hooks/auth/useAuth.ts`
- [ ] Create `hooks/blockchain/useCreateTriple.ts`
- [ ] Create `hooks/blockchain/useQueryAtoms.ts`
- [ ] Create `lib/services/badgeService.ts`
- [ ] Create `lib/services/verificationService.ts`
- [ ] Create `lib/services/ipfsService.ts`
- [ ] Create `lib/clients/graphqlClient.ts`

### Types
- [ ] Create `types/auth.ts`
- [ ] Create `types/badge.ts`
- [ ] Create `types/profile.ts`
- [ ] Create `types/verification.ts`

---

## 📜 Phase 2: Smart Contracts (Week 1-2)

### IssuerRegistry Contract
- [ ] Write `contracts/IssuerRegistry.sol`
- [ ] Write deployment script
- [ ] Write tests
- [ ] Deploy to Intuition L3 testnet
- [ ] Manually verify 2-3 demo organizations
- [ ] Create `lib/contracts/issuerRegistry.ts` (interaction hooks)
- [ ] Create `ABI/IssuerRegistry.ts`

---

## 🎨 Phase 3: Badge System (Week 2)

### Badge Template Creation
- [ ] Create `app/dashboard/create-badge/page.tsx`
- [ ] Create `components/badge/badge-form.tsx`
- [ ] Implement IPFS icon upload
- [ ] Implement badge template atom creation
- [ ] Add form validation
- [ ] Add loading states
- [ ] Add error handling

### Badge Issuance
- [ ] Create `app/dashboard/issue/page.tsx`
- [ ] Create badge selection component
- [ ] Create recipient input form
- [ ] Implement triple creation (user → earned → badge)
- [ ] Add metadata form (issue date, credential ID, evidence)
- [ ] Add success confirmation

### Badge Listing
- [ ] Create `app/dashboard/page.tsx`
- [ ] Create `components/badge/badge-card.tsx`
- [ ] Create `components/badge/badge-grid.tsx`
- [ ] Query user's created badges
- [ ] Display badge statistics

### Hooks
- [ ] Create `hooks/badge/useCreateBadge.ts`
- [ ] Create `hooks/badge/useIssueBadge.ts`
- [ ] Create `hooks/badge/useUserBadges.ts`
- [ ] Create `hooks/badge/useBadgeTemplates.ts`

---

## 👤 Phase 4: Public Profiles (Week 2-3)

### Profile Page
- [ ] Create `app/profile/[wallet]/page.tsx`
- [ ] Create `components/profile/profile-header.tsx`
- [ ] Create `components/profile/skills-grid.tsx`
- [ ] Create `components/profile/qr-code.tsx`
- [ ] Query user's badges via GraphQL
- [ ] Display badge grid with filtering/sorting
- [ ] Generate shareable QR code
- [ ] Add share functionality (Twitter, LinkedIn)
- [ ] Make responsive (mobile-first)

### Components
- [ ] Create `components/badge/badge-detail.tsx`
- [ ] Add badge detail modal/page
- [ ] Show issuer info
- [ ] Show issue date, credential ID
- [ ] Show evidence links

---

## ✅ Phase 5: Verification System (Week 3)

### Verification Page
- [ ] Create `app/verify/[badgeId]/page.tsx`
- [ ] Create `components/badge/verification-badge.tsx`
- [ ] Implement badge verification service
- [ ] Calculate trust score
- [ ] Display verification checks:
  - On-chain existence
  - Authorized issuer
  - Verified organization
  - Not expired
- [ ] Add blockchain proof links
- [ ] Make shareable

### Issuer Verification UI
- [ ] Create `components/issuer/verified-badge.tsx`
- [ ] Add tooltip with verification details
- [ ] Show verification date
- [ ] Handle revoked issuers

---

## 🔐 Phase 6: Organization Verification (Week 3-4)

### Verification Request
- [ ] Create `app/api/verification/request/route.ts`
- [ ] Create verification request form
- [ ] Implement email sending
- [ ] Store requests (JSON file or database)

### DNS Verification
- [ ] Create `app/api/verification/dns-check/route.ts`
- [ ] Implement DNS TXT record checker
- [ ] Add verification instructions

### Admin Dashboard
- [ ] Create `app/admin/page.tsx`
- [ ] Create `app/admin/verification-requests/page.tsx`
- [ ] Display pending requests
- [ ] Show automated check results
- [ ] Add manual review form
- [ ] Implement approve flow (on-chain verification)
- [ ] Implement reject flow (email notification)
- [ ] Add protected route (admin only)

---

## 🎨 Phase 7: UI/UX Polish (Week 4)

### Landing Page
- [ ] Create beautiful landing page
- [ ] Add hero section
- [ ] Add features section
- [ ] Add how it works section
- [ ] Add CTA buttons
- [ ] Add testimonials (later)

### Layout Components
- [ ] Create `components/layout/navbar.tsx`
- [ ] Create `components/layout/footer.tsx`
- [ ] Add responsive mobile menu
- [ ] Add wallet connect button in navbar

### Auth Components
- [ ] Create `components/auth/wallet-connect-button.tsx`
- [ ] Create `components/auth/protected-route.tsx`
- [ ] Add loading states
- [ ] Add error states

### General Polish
- [ ] Add loading skeletons
- [ ] Add error boundaries
- [ ] Add toast notifications
- [ ] Improve form validation messages
- [ ] Add animations (Framer Motion)
- [ ] Test on mobile devices
- [ ] Optimize images
- [ ] Add meta tags for SEO

---

## 🎬 Phase 8: POC Demo Preparation (Week 4)

### Demo Data Creation
- [ ] Deploy contracts to Intuition L3
- [ ] Create 3 demo organizations:
  - École 42 (verified ✅)
  - Udemy (verified ✅)
  - Acme Corp (unverified ⚠️)
- [ ] Create 10 badge templates
- [ ] Create 3 demo user profiles:
  - Marie Dupont (5 badges)
  - John Doe (3 badges)
  - Sarah Chen (7 badges)
- [ ] Issue 15 badges total

### Demo Preparation
- [ ] Create demo script (5 minutes)
- [ ] Rehearse demo flow
- [ ] Create slide deck
- [ ] Record demo video (backup)
- [ ] Prepare one-pager
- [ ] Prepare metrics sheet
- [ ] Test on fresh browser (incognito)

---

## 🚢 Phase 9: Deployment (Week 4)

### Vercel Deployment
- [ ] Create Vercel project
- [ ] Configure environment variables
- [ ] Deploy to production
- [ ] Test deployed app
- [ ] Setup custom domain (if available)

### Final Checks
- [ ] Test all flows end-to-end
- [ ] Check mobile responsiveness
- [ ] Check error handling
- [ ] Check loading states
- [ ] Verify blockchain interactions
- [ ] Test with real wallets

---

## 📊 Post-POC (After Demo)

### Feedback & Iteration
- [ ] Present to Intuition team
- [ ] Gather feedback
- [ ] Prioritize improvements
- [ ] Fix critical bugs

### Marketing
- [ ] Create Twitter account
- [ ] Post launch announcement
- [ ] Reach out to first customers
- [ ] Create demo video for social media

### Features V2
- [ ] Batch badge issuance (CSV upload)
- [ ] Email notifications
- [ ] API for integrations
- [ ] Webhook support
- [ ] Badge expiration reminders
- [ ] Analytics dashboard
- [ ] Job marketplace integration

---

## 🐛 Known Issues / Tech Debt

- [ ] (Add issues as they come up)

---

## 📝 Notes

### Important Links
- Intuition Docs: https://docs.intuition.systems
- Privy Docs: https://docs.privy.io
- Wagmi Docs: https://wagmi.sh
- shadcn/ui: https://ui.shadcn.com

### Questions for Intuition Team
- [ ] Exact chain ID and RPC URL?
- [ ] GraphQL endpoint?
- [ ] IPFS pinning service details?
- [ ] Gas costs on L3?
- [ ] Best time to present POC?

---

**Last Updated**: 2026-02-02
