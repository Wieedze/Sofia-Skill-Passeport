# Skill Passport

> Verifiable skills on the blockchain. Built on Intuition L3.

## 🚀 Quick Start

```bash
# Install dependencies
pnpm install

# Setup environment variables
cp .env.example .env.local
# Edit .env.local with your values

# Run development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📖 Documentation

- **[PLAN.md](./PLAN.md)** - Complete technical plan and architecture
- **[ARCHITECTURE.md](./docs/ARCHITECTURE.md)** - Detailed architecture (coming soon)
- **[VERIFICATION.md](./docs/VERIFICATION.md)** - Verification system (coming soon)

## 🏗️ Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Auth**: Privy (wallet authentication)
- **Blockchain**: Wagmi v2, Viem, Intuition L3
- **Data**: React Query, Apollo GraphQL
- **Styling**: TailwindCSS, shadcn/ui
- **Deployment**: Vercel

## 📦 Project Structure

```
skill-passport/
├── app/              # Next.js app router
├── components/       # React components
├── hooks/            # Custom hooks
├── lib/              # Services and utilities
├── types/            # TypeScript types
├── contracts/        # Smart contracts
└── ABI/              # Contract ABIs
```

## 🔑 Environment Variables

```bash
# Privy
NEXT_PUBLIC_PRIVY_APP_ID=
NEXT_PUBLIC_PRIVY_CLIENT_ID=

# Intuition Blockchain
NEXT_PUBLIC_CHAIN_ID=
NEXT_PUBLIC_RPC_URL=
NEXT_PUBLIC_CONTRACT_ADDRESS=
NEXT_PUBLIC_GRAPHQL_ENDPOINT=

# App
NEXT_PUBLIC_APP_URL=https://skillpassport.io
```

## 🧪 Development

```bash
# Install dependencies
pnpm install

# Run dev server
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start

# Lint code
pnpm lint
```

## 📝 License

Private - All rights reserved

## 🤝 Contributing

This is a private project. For questions, contact the maintainer.
