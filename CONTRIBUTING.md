# Contributing to PayFlex

## How to Contribute

### 1. Fork and Clone

```bash
git clone https://github.com/your-username/payflex.git
cd payflex
git checkout develop
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

Branch naming:
- `feature/invoice-upload` - New feature
- `fix/settlement-bug` - Bug fix
- `docs/api-docs` - Documentation

### 3. Make Changes

- Backend: See [Backend Setup](./docs/BACKEND_SETUP.md)
- Frontend: See [Frontend Setup](./docs/FRONTEND_SETUP.md)
- Contracts: See [Contracts Setup](./docs/CONTRACTS_SETUP.md)

### 4. Test Your Changes

```bash
# Backend
cd backend && npm test

# Frontend
cd frontend && npm test

# Contracts
cd contracts && cargo test
```

### 5. Commit and Push

```bash
git add .
git commit -m "feat: add invoice upload feature"
git push origin feature/your-feature-name
```

Commit types:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `test:` Tests
- `refactor:` Code refactoring

### 6. Create Pull Request

- Go to GitHub
- Create PR against `develop` branch
- Describe your changes
- Wait for review

---

## Code Review

- Minimum 1 approval to merge
- Tests must pass
- No console.log in production code
- Code must be formatted with prettier/rustfmt

---

## Questions?

Open an issue or ask in Discord.

---

Thank you for contributing! 🙏