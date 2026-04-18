# Frontend Setup - Next.js

## Prerequisites

- Node.js 18+
- npm or yarn

## Step 1: Create Next.js Project

```bash
cd payflex
npx create-next-app@latest frontend --typescript --tailwind
```

Answer the prompts:
- Use TypeScript? → Yes
- Use ESLint? → Yes
- Use Tailwind CSS? → Yes
- Use src/ directory? → No
- Use App Router? → Yes
- Import alias? → @/*

## Step 2: Install Dependencies

```bash
cd frontend
npm install
```

Install Web3 dependencies:

```bash
npm install stellar-sdk zustand axios
```

## Step 3: Create .env.local

```bash
cat > .env.local << 'EOF'
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_STELLAR_NETWORK=testnet
EOF
```

## Step 4: Create Folder Structure

```bash
mkdir -p src/app/{dashboard,invoices,deposits}
mkdir -p src/components/{ui,layouts}
mkdir -p src/hooks
mkdir -p src/services
mkdir -p src/store
mkdir -p src/types
```

## Step 5: Create pages

### app/page.tsx (Home)

```bash
cat > app/page.tsx << 'EOF'
export default function Home() {
  return (
    <main>
      <h1>💰 PayFlex</h1>
      <p>Invoice Financing for LATAM SMBs</p>
    </main>
  );
}
EOF
```

### app/dashboard/page.tsx (Dashboard)

```bash
mkdir -p app/dashboard
cat > app/dashboard/page.tsx << 'EOF'
export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <p>Coming soon...</p>
    </div>
  );
}
EOF
```

## Step 6: Run Dev Server

```bash
npm run dev
```

Go to: `http://localhost:3000`

---

## Useful Commands

```bash
npm run dev        # Start dev server
npm run build      # Build for production
npm start          # Run production build
npm test           # Run tests
npm run lint       # Run linter
```

---

## Documentation

- [Next.js Docs](https://nextjs.org/docs)
- [Stellar.js Docs](https://developers.stellar.org/docs/tools/js-stellar-sdk)
- [Zustand Docs](https://github.com/pmndrs/zustand)

---

## Next Steps

1. Create API service layer (`src/services/api.ts`)
2. Create store with Zustand (`src/store/app.ts`)
3. Create UI components with Tailwind
4. Connect to backend API