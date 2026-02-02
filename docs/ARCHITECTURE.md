# Skill Passport - Technical Architecture

## Table of Contents
1. [System Overview](#system-overview)
2. [Frontend Architecture](#frontend-architecture)
3. [Blockchain Integration](#blockchain-integration)
4. [Data Flow](#data-flow)
5. [Authentication](#authentication)
6. [Smart Contracts](#smart-contracts)

---

## System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      USER (Browser)                          │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│              NEXT.JS APP (skill-passport)                    │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Presentation Layer                                   │  │
│  │  - React Components                                   │  │
│  │  - shadcn/ui                                          │  │
│  │  - TailwindCSS                                        │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Application Layer                                    │  │
│  │  - Custom Hooks                                       │  │
│  │  - React Query (data fetching)                        │  │
│  │  - State Management                                   │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Infrastructure Layer                                 │  │
│  │  - Privy (Auth)                                       │  │
│  │  - Wagmi (Blockchain)                                 │  │
│  │  - Apollo (GraphQL)                                   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
            ↓                              ↓
┌─────────────────────┐      ┌────────────────────────────┐
│  INTUITION L3       │      │  IPFS                      │
│  - Atoms            │      │  - Badge metadata          │
│  - Triples          │      │  - User profiles           │
│  - IssuerRegistry   │      │  - Verification docs       │
└─────────────────────┘      └────────────────────────────┘
```

---

## Frontend Architecture

### Component Hierarchy

```
App
├── Providers
│   ├── PrivyProvider (Auth)
│   ├── QueryClientProvider (React Query)
│   └── WagmiProvider (Blockchain)
│
├── Layout
│   ├── Navbar
│   │   ├── Logo
│   │   ├── Navigation
│   │   └── WalletConnectButton
│   │
│   ├── Main Content
│   │   ├── Page Content
│   │   └── ...
│   │
│   └── Footer
│
├── Pages
│   ├── Landing (/)
│   │   ├── Hero
│   │   ├── Features
│   │   └── CallToAction
│   │
│   ├── Dashboard (/dashboard)
│   │   ├── ProtectedRoute wrapper
│   │   ├── BadgeStats
│   │   ├── BadgeGrid
│   │   └── Actions
│   │
│   ├── CreateBadge (/dashboard/create-badge)
│   │   ├── ProtectedRoute wrapper
│   │   └── BadgeForm
│   │
│   ├── IssueBadge (/dashboard/issue)
│   │   ├── ProtectedRoute wrapper
│   │   ├── BadgeSelector
│   │   └── RecipientForm
│   │
│   ├── Profile (/profile/[wallet])
│   │   ├── ProfileHeader
│   │   ├── SkillsGrid (BadgeCard[])
│   │   └── QRCode
│   │
│   └── Verify (/verify/[badgeId])
│       ├── BadgeDetail
│       ├── VerificationBadge
│       └── BlockchainProof
│
└── Admin
    └── VerificationRequests
        ├── RequestList
        └── ReviewForm
```

### Data Fetching Strategy

#### React Query Patterns

```typescript
// 1. Query (Read data)
const { data, isLoading, error } = useQuery({
  queryKey: ['user-badges', walletAddress],
  queryFn: () => fetchUserBadges(walletAddress),
  staleTime: 60 * 1000, // 1 minute
  enabled: !!walletAddress,
})

// 2. Mutation (Write data)
const mutation = useMutation({
  mutationFn: createBadge,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['badges'] })
  },
})

// 3. Optimistic Updates
const mutation = useMutation({
  mutationFn: issueBadge,
  onMutate: async (newBadge) => {
    // Cancel outgoing queries
    await queryClient.cancelQueries({ queryKey: ['user-badges'] })

    // Snapshot previous value
    const previous = queryClient.getQueryData(['user-badges'])

    // Optimistically update
    queryClient.setQueryData(['user-badges'], (old) => [...old, newBadge])

    return { previous }
  },
  onError: (err, newBadge, context) => {
    // Rollback on error
    queryClient.setQueryData(['user-badges'], context.previous)
  },
  onSettled: () => {
    // Always refetch after error or success
    queryClient.invalidateQueries({ queryKey: ['user-badges'] })
  },
})
```

---

## Blockchain Integration

### Wagmi + Viem Flow

```
┌─────────────────────────────────────────────────────────────┐
│  Component calls hook                                        │
│  const { createBadge } = useCreateBadge()                   │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  Hook orchestrates operations                                │
│  - Pin metadata to IPFS                                     │
│  - Create atom on blockchain                                │
│  - Update UI state                                          │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  useCreateAtom (low-level blockchain hook)                  │
│  1. Get wallet client (Wagmi)                               │
│  2. Simulate transaction (Viem)                             │
│  3. Sign & send transaction (Wagmi)                         │
│  4. Wait for confirmation (Viem)                            │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  Intuition L3 Blockchain                                     │
│  - Transaction executed                                      │
│  - Atom/Triple created                                       │
│  - Event emitted                                             │
└─────────────────────────────────────────────────────────────┘
```

### Transaction Flow Example

```typescript
// High-level: Create badge template
async function createBadgeTemplate(data: BadgeTemplateInput) {
  // 1. Upload icon to IPFS
  const iconIpfs = await uploadToIpfs(data.icon)

  // 2. Create atom with metadata
  const atom = await createAtom({
    name: `badge:${data.slug}`,
    description: data.description,
    url: `https://skillpassport.io/badges/${data.slug}`,
    image: iconIpfs,
    type: 'badge_template',
    ownerWallet: currentUserWallet, // Important for verification!
  })

  // 3. Return result
  return {
    vaultId: atom.vaultId,
    txHash: atom.txHash,
  }
}

// Mid-level: Create atom
async function createAtom(data: AtomIPFSData) {
  // 1. Pin metadata to IPFS
  const ipfsUri = await pinToIpfs(data)

  // 2. Check if exists
  const exists = await checkAtomExists(ipfsUri)
  if (exists) return exists

  // 3. Get cost
  const cost = await getAtomCost()

  // 4. Simulate
  const { request } = await simulateContract({
    address: CONTRACT_ADDRESS,
    abi: ABI,
    functionName: 'createAtoms',
    args: [walletAddress, [stringToHex(ipfsUri)], [0n], 1n],
    value: cost,
  })

  // 5. Execute
  const txHash = await writeContract(request)

  // 6. Wait
  const receipt = await waitForTransactionReceipt({ hash: txHash })

  return {
    vaultId: extractVaultIdFromReceipt(receipt),
    txHash,
  }
}

// Low-level: Viem/Wagmi interaction
const { data: walletClient } = useWalletClient()
const publicClient = usePublicClient()

await walletClient.writeContract({...})
await publicClient.waitForTransactionReceipt({...})
```

---

## Data Flow

### Badge Creation Flow

```
User fills form
      ↓
Badge data validated
      ↓
Icon uploaded to IPFS
      ↓
Metadata structure created
      ↓
Transaction simulated (gas estimation)
      ↓
User approves in wallet
      ↓
Transaction sent to blockchain
      ↓
Transaction confirmed
      ↓
Atom created (vaultId returned)
      ↓
UI updated (React Query invalidation)
      ↓
Success message shown
```

### Badge Issuance Flow

```
Issuer selects badge template
      ↓
Enters recipient wallet
      ↓
Adds credential metadata (date, ID, evidence)
      ↓
Check: Does user atom exist?
      ├─ No → Create user atom first
      └─ Yes → Continue
      ↓
Create triple: (user, "earned", badge)
      ↓
Metadata pinned to IPFS
      ↓
Transaction sent
      ↓
Transaction confirmed
      ↓
Triple created (tripleVaultId returned)
      ↓
UI updated
      ↓
Success + share options shown
```

### Badge Verification Flow

```
User scans QR code / visits link
      ↓
Parse badge ID from URL
      ↓
Query blockchain (GraphQL)
      ├─ Get triple data
      ├─ Get badge template
      └─ Get issuer info
      ↓
Fetch IPFS metadata
      ↓
Run verification checks:
      ├─ On-chain existence ✓
      ├─ Issuer = template owner? ✓
      ├─ Issuer verified in registry? ✓
      └─ Not expired? ✓
      ↓
Calculate trust score
      ↓
Display verification result
```

---

## Authentication

### Privy Integration

```typescript
// Provider setup
<PrivyProvider
  appId={PRIVY_APP_ID}
  config={{
    loginMethods: ['wallet'],
    appearance: { theme: 'dark' },
    defaultChain: INTUITION_CHAIN,
  }}
>
  <App />
</PrivyProvider>

// Hook usage
const { ready, authenticated, user, login, logout } = usePrivy()

// Wallet access
const { wallets } = useWallets()
const wallet = wallets[0]
const address = wallet.address
```

### Protected Routes

```typescript
// Method 1: Component wrapper
<ProtectedRoute>
  <DashboardPage />
</ProtectedRoute>

// Method 2: Layout-level
// app/dashboard/layout.tsx
export default function DashboardLayout({ children }) {
  const { authenticated } = useAuth()

  if (!authenticated) {
    redirect('/')
  }

  return <>{children}</>
}

// Method 3: Server-side (future)
// middleware.ts
export function middleware(request: NextRequest) {
  // Check auth cookie/JWT
  // Redirect if not authenticated
}
```

---

## Smart Contracts

### IssuerRegistry

**Purpose**: Store verified organizations on-chain

**Key Storage**:
```solidity
mapping(address => IssuerInfo) public issuers;

struct IssuerInfo {
    bool verified;
    string name;
    string website;
    string logo;
    uint256 verifiedAt;
    uint256 revokedAt;
    string verificationProof;
}
```

**Key Functions**:
```solidity
function verifyIssuer(address issuer, ...) external onlyAdmin
function revokeIssuer(address issuer, ...) external onlyAdmin
function isVerified(address issuer) external view returns (bool)
```

**Integration in App**:
```typescript
// Check if issuer is verified
const isVerified = await publicClient.readContract({
  address: ISSUER_REGISTRY_ADDRESS,
  abi: IssuerRegistryABI,
  functionName: 'isVerified',
  args: [issuerAddress],
})

// Get issuer info
const issuerInfo = await publicClient.readContract({
  address: ISSUER_REGISTRY_ADDRESS,
  abi: IssuerRegistryABI,
  functionName: 'getIssuer',
  args: [issuerAddress],
})
```

### MultiVault (Intuition)

**Purpose**: Create and manage atoms/triples

**Key Functions (used by app)**:
```solidity
function createAtom(bytes memory data) external payable returns (uint256)
function createTriple(uint256 subject, uint256 predicate, uint256 object) external payable returns (uint256)
```

---

## Performance Optimizations

### 1. React Query Caching

```typescript
// Global defaults
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,        // 1 minute
      cacheTime: 5 * 60 * 1000,    // 5 minutes
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
})

// Per-query overrides
useQuery({
  queryKey: ['badges'],
  queryFn: fetchBadges,
  staleTime: 5 * 60 * 1000, // 5 minutes for static badge list
})
```

### 2. GraphQL Query Optimization

```typescript
// ❌ Bad: Fetch all data
query GetUserBadges($wallet: String!) {
  user(wallet: $wallet) {
    badges {
      ... (all fields)
    }
  }
}

// ✅ Good: Fetch only needed fields
query GetUserBadges($wallet: String!) {
  user(wallet: $wallet) {
    badges {
      id
      name
      icon
      issuer { name, verified }
      issuedDate
    }
  }
}
```

### 3. Image Optimization

```typescript
// Use Next.js Image component
import Image from 'next/image'

<Image
  src={badge.icon}
  alt={badge.name}
  width={80}
  height={80}
  className="rounded-lg"
  loading="lazy"
/>
```

### 4. Code Splitting

```typescript
// Dynamic imports for heavy components
const AdminDashboard = dynamic(() => import('@/components/admin/dashboard'), {
  loading: () => <Spinner />,
  ssr: false,
})
```

---

## Security Considerations

### 1. Wallet Security
- Never store private keys
- All signing done in user's wallet
- Use simulation before transactions

### 2. Input Validation
- Validate all user inputs (client + server)
- Sanitize data before IPFS upload
- Check wallet address format

### 3. Transaction Safety
- Always simulate before executing
- Show clear transaction details to user
- Handle reverts gracefully

### 4. Admin Protection
- Protected admin routes
- Verify admin wallet on-chain
- Rate limiting on sensitive operations

---

## Monitoring & Debugging

### Useful Tools

```typescript
// 1. React Query Devtools
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

<ReactQueryDevtools initialIsOpen={false} />

// 2. Console logging for transactions
console.log('📦 Creating badge:', {
  name: badge.name,
  cost: cost.toString(),
  simulation: 'success',
})

// 3. Error boundary
<ErrorBoundary fallback={<ErrorPage />}>
  <App />
</ErrorBoundary>
```

### Performance Metrics to Track

- Transaction success rate
- Average transaction time
- IPFS upload time
- GraphQL query latency
- Page load time

---

**Last Updated**: 2026-02-02
