# Smart Contracts Setup - Soroban (Rust)

## Prerequisites

- Rust 1.70+
- Cargo (comes with Rust)
- Soroban CLI

## Step 1: Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Verify:

```bash
rustc --version
cargo --version
```

## Step 2: Install Soroban CLI

```bash
cargo install --locked soroban-cli
soroban --version
```

## Step 3: Create Contracts Project

```bash
cd payflex
cargo init --lib contracts
cd contracts
```

## Step 4: Update Cargo.toml

```bash
cat > Cargo.toml << 'EOF'
[package]
name = "payflex_contracts"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
soroban-sdk = { version = "20.5.0", features = ["testutils"] }

[profile.release]
opt-level = "z"
lto = true
EOF
```

## Step 5: Add WASM Target

```bash
rustup target add wasm32-unknown-unknown
```

## Step 6: Create src/lib.rs

```bash
cat > src/lib.rs << 'EOF'
#![no_std]

use soroban_sdk::{contract, contractimpl, Symbol, Env, Address};

#[contract]
pub struct PayFlex;

#[contractimpl]
impl PayFlex {
    pub fn hello(env: Env) -> Symbol {
        Symbol::new(&env, "hello")
    }
}

#[cfg(test)]
mod test {
    use super::*;
    use soroban_sdk::Env;

    #[test]
    fn test() {
        let env = Env::default();
        let contract_id = env.register_contract(None, PayFlex);

        let client = PayFlexClient::new(&env, &contract_id);
        let words = client.hello();
        assert_eq!(words, Symbol::new(&env, "hello"));
    }
}
EOF
```

## Step 7: Build Contract

```bash
cargo build --target wasm32-unknown-unknown --release
```

Expected output:

```
   Compiling payflex_contracts v0.1.0
    Finished release [optimized] target(s) in X.XXs
```

Compiled contract location:

```
target/wasm32-unknown-unknown/release/payflex_contracts.wasm
```

## Step 8: Run Tests

```bash
cargo test
```

---

## Create Smart Contract Functions

### Invoice Token Contract

Create `src/invoice_token.rs`:

```bash
cat > src/invoice_token.rs << 'EOF'
#![no_std]

use soroban_sdk::{contract, contractimpl, Symbol, Env, Address};

#[contract]
pub struct InvoiceToken;

#[contractimpl]
impl InvoiceToken {
    pub fn mint_invoice(env: Env, borrower: Address, amount: i128) -> bool {
        true
    }

    pub fn settle_invoice(env: Env, invoice_id: Symbol) -> bool {
        true
    }
}
EOF
```

Then update `src/lib.rs`:

```bash
cat >> src/lib.rs << 'EOF'

mod invoice_token;
pub use invoice_token::InvoiceToken;
EOF
```

---

## Deploy to Testnet

### Step 1: Generate Keypair

```bash
soroban keys generate --network testnet test-key
```

### Step 2: Fund Account

Go to: https://soroban-testnet.stellar.org/

Paste your public key to get 1000 XLM

### Step 3: Deploy Contract

```bash
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/payflex_contracts.wasm \
  --network testnet \
  --source-account test-key
```

Expected output:

```
Contract ID: CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAH5IA
```

Save this Contract ID! You'll need it for the backend.

### Step 4: Invoke Contract

```bash
soroban contract invoke \
  --id CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAH5IA \
  --network testnet \
  --source-account test-key \
  -- \
  hello
```

Output: `"hello"`

---

## Useful Commands

```bash
# Build
cargo build --target wasm32-unknown-unknown --release

# Test
cargo test

# Format code
cargo fmt

# Check for errors
cargo clippy

# Check WASM size
ls -lh target/wasm32-unknown-unknown/release/payflex_contracts.wasm

# Deploy to testnet
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/payflex_contracts.wasm \
  --network testnet \
  --source-account YOUR_KEY_NAME

# Invoke function
soroban contract invoke \
  --id YOUR_CONTRACT_ID \
  --network testnet \
  --source-account YOUR_KEY_NAME \
  -- \
  function_name arg1 arg2
```

---

## Documentation

- **Official Soroban Docs:** https://developers.stellar.org/docs/learn/smart-contracts
- **Soroban CLI Docs:** https://developers.stellar.org/docs/tools/soroban-cli
- **Soroban SDK Rust:** https://docs.rs/soroban-sdk/latest/soroban_sdk
- **Stellar Docs:** https://developers.stellar.org

---

## Project Structure

```
contracts/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── lib.rs              # Main contract
│   ├── invoice_token.rs    # Invoice token functions
│   ├── lending_pool.rs     # Lending pool functions
│   └── creditworthiness.rs # Risk scoring functions
├── tests/
│   └── integration_test.rs
└── target/
    └── wasm32-unknown-unknown/
        └── release/
            └── payflex_contracts.wasm
```

---

## Next Steps

1. ✅ Build contract
2. ✅ Deploy to testnet
3. → Call from backend API
4. → Build frontend UI
5. → Deploy to mainnet