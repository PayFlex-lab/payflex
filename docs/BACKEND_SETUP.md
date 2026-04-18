# Backend Setup - Node.js / NestJS

## Prerequisites

- Node.js 18+
- PostgreSQL 13+
- npm or yarn

---

## OPTION A: Express.js (Simple)

### Step 1: Create Node Project

```bash
cd payflex
mkdir backend
cd backend
npm init -y
```

### Step 2: Install Dependencies

```bash
npm install express cors dotenv axios jsonwebtoken bcryptjs
npm install -D typescript ts-node @types/node @types/express nodemon
```

### Step 3: Create tsconfig.json

```bash
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
EOF
```

### Step 4: Create .env

```bash
cat > .env << 'EOF'
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:password@localhost:5432/payflex
JWT_SECRET=your-secret-key-change-this
STELLAR_NETWORK=testnet
STELLAR_RPC_ENDPOINT=https://soroban-testnet.stellar.org/
EOF
```

### Step 5: Create Folder Structure

```bash
mkdir -p src/{routes,services,models,middleware}
```

### Step 6: Create src/index.ts

```bash
cat > src/index.ts << 'EOF'
import express from 'express';
import cors from 'cors';
import dotenv from 'dotenv';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());
app.use(cors());

app.get('/health', (req, res) => {
  res.json({ status: 'Backend running' });
});

app.listen(PORT, () => {
  console.log(`🚀 Server running on http://localhost:${PORT}`);
});
EOF
```

### Step 7: Update package.json Scripts

```bash
npm set-script dev "nodemon --exec ts-node src/index.ts"
npm set-script build "tsc"
npm set-script start "node dist/index.js"
```

### Step 8: Run Dev Server

```bash
npm run dev
```

Test: `curl http://localhost:3000/health`

---

## OPTION B: NestJS (Advanced)

### Step 1: Create NestJS Project

```bash
cd payflex
npm i -g @nestjs/cli
nest new backend
```

Answer: Use npm (or yarn)

### Step 2: Install Dependencies

```bash
cd backend
npm install @nestjs/common @nestjs/core @nestjs/platform-express axios
npm install @prisma/client
npm install -D prisma
```

### Step 3: Create .env

```bash
cat > .env << 'EOF'
DATABASE_URL=postgresql://postgres:password@localhost:5432/payflex
JWT_SECRET=your-secret-key
STELLAR_NETWORK=testnet
EOF
```

### Step 4: Initialize Prisma

```bash
npx prisma init
```

Edit `prisma/.env` with your DATABASE_URL

### Step 5: Create schema.prisma

```bash
cat > prisma/schema.prisma << 'EOF'
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id    String  @id @default(cuid())
  email String  @unique
  name  String
  createdAt DateTime @default(now())
}

model Invoice {
  id        String  @id @default(cuid())
  borrowerId String
  amount    Float
  status    String  @default("pending")
  createdAt DateTime @default(now())
}
EOF
```

### Step 6: Run Migrations

```bash
npx prisma migrate dev --name init
```

### Step 7: Run Dev Server

```bash
npm run start:dev
```

Test: `curl http://localhost:3000`

---

## Setup Database (Both Options)

### Create Database

```bash
createdb payflex
```

Or with psql:

```bash
psql -U postgres
CREATE DATABASE payflex;
\q
```

### Verify Connection

```bash
psql payflex -c "SELECT 1"
```

---

## API Endpoints (Express Example)

Create `src/routes/invoices.ts`:

```bash
cat > src/routes/invoices.ts << 'EOF'
import { Router } from 'express';

const router = Router();

router.post('/', (req, res) => {
  // Create invoice
  res.json({ message: 'Invoice created' });
});

router.get('/', (req, res) => {
  // Get invoices
  res.json({ invoices: [] });
});

export default router;
EOF
```

Then import in `src/index.ts`:

```typescript
import invoiceRoutes from './routes/invoices';
app.use('/api/invoices', invoiceRoutes);
```

---

## Useful Commands

```bash
# Express
npm run dev          # Start dev server
npm run build        # Build for production
npm run start        # Run production build

# NestJS
npm run start:dev    # Start dev server
npm run build        # Build for production
npm run start:prod   # Run production build
npm run typeorm migration:generate src/migrations/CreateUser
```

---

## Documentation

- [Express Docs](https://expressjs.com)
- [NestJS Docs](https://docs.nestjs.com)
- [Prisma Docs](https://www.prisma.io/docs)
- [PostgreSQL Docs](https://www.postgresql.org/docs)
- [Stellar.js Docs](https://developers.stellar.org/docs/tools/js-stellar-sdk)

---

## Next Steps

1. Setup database with Prisma/TypeORM
2. Create API endpoints
3. Implement authentication (JWT)
4. Connect to Stellar blockchain
5. Deploy to production