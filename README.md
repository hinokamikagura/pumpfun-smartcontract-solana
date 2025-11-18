# PumpFun Solana Smart Contract

A high-performance Solana smart contract implementing a bonding curve mechanism for token launches, inspired by Pump.fun. Built with Anchor framework and optimized for security, gas efficiency, and scalability.

## 🚀 Features

### Core Functionality
- **Bonding Curve Trading**: Implements quadratic bonding curve for fair token price discovery
- **Liquidity Pool Management**: Create, add, and remove liquidity pools
- **Token Launch Platform**: Launch new tokens with automated liquidity provision
- **Buy/Sell Operations**: Seamless token trading with SOL

### Advanced Features
- **Program Derived Addresses (PDAs)**: Secure account management using PDAs
- **Fee Management**: Configurable protocol fees (0-100%)
- **Access Control**: Creator-only liquidity removal
- **Gas Optimized**: Efficient compute usage for cost-effective transactions
- **Input Validation**: Comprehensive amount and reserve checks
- **Error Handling**: Detailed error messages for debugging

## 📋 Architecture

### Program Structure
```
programs/bonding_curve/
├── src/
│   ├── lib.rs              # Main program entry point
│   ├── state.rs            # Account structures and business logic
│   ├── errors.rs           # Custom error definitions
│   ├── consts.rs           # Protocol constants
│   ├── instructions/       # Instruction handlers
│   │   ├── initialize.rs   # Initialize protocol configuration
│   │   ├── create_pool.rs  # Create new liquidity pool
│   │   ├── add_liquidity.rs    # Add initial liquidity
│   │   ├── remove_liquidity.rs # Remove liquidity (creator only)
│   │   ├── buy.rs          # Buy tokens with SOL
│   │   └── sell.rs         # Sell tokens for SOL
│   └── utils/              # Utility functions
└── tests/                  # Integration tests
```

### Key Components

#### State Accounts
- **CurveConfiguration**: Global protocol configuration (fees)
  - Size: 16 bytes (8 discriminator + 8 f64)
  - Seed: `"CurveConfiguration"`
  
- **LiquidityPool**: Pool state tracking reserves and supply
  - Size: 97 bytes
  - Seeds: `["liquidity_pool", token_mint]`
  - Fields: creator, token, total_supply, reserve_token, reserve_sol, bump
  
- **LiquidityProvider**: Provider shares tracking (future use)
  - Size: 16 bytes
  - Seed prefix: `"LiqudityProvider"`

#### Instructions
1. **initialize**: Set up protocol with fee configuration (0-100%)
2. **create_pool**: Initialize a new bonding curve pool for a token
3. **add_liquidity**: Add initial liquidity (transfers all tokens + 0.01 SOL)
4. **remove_liquidity**: Remove liquidity (creator only, requires bump)
5. **buy**: Purchase tokens using SOL via bonding curve
6. **sell**: Sell tokens for SOL via bonding curve (requires bump)

## 🛠️ Installation & Setup

### Prerequisites
- Rust 1.70+
- Solana CLI 1.14+
- Anchor 0.29+
- Node.js 16+
- Yarn or npm

### Build Instructions

```bash
# Install dependencies
npm install
# or
yarn install

# Build the program
anchor build

# Run tests
anchor test
# or
yarn test
```

### Configuration

Update `Anchor.toml` with your program ID and RPC endpoint:

```toml
[programs.devnet]
bonding_curve = "5mdPUgyK9mqosLtqZvfpY5pcpCqQBWHuS3XoU34CrJK3"

[provider]
cluster = "Devnet"
wallet = "./id.json"
```

## 📖 Usage

### Initialize Protocol

```typescript
import { PublicKey, SystemProgram, SYSVAR_RENT_PUBKEY } from "@solana/web3.js";
import { Program } from "@coral-xyz/anchor";

const [curveConfig] = PublicKey.findProgramAddressSync(
  [Buffer.from("CurveConfiguration")],
  program.programId
);

await program.methods
  .initialize(1.0) // 1% fee (0-100)
  .accounts({
    dexConfigurationAccount: curveConfig,
    admin: admin.publicKey,
    rent: SYSVAR_RENT_PUBKEY,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

### Create Pool

```typescript
import { getAssociatedTokenAddress, ASSOCIATED_PROGRAM_ID, TOKEN_PROGRAM_ID } from "@solana/spl-token";

const [poolPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_pool"), tokenMint.toBuffer()],
  program.programId
);

const poolTokenAccount = await getAssociatedTokenAddress(
  tokenMint,
  poolPda,
  true
);

await program.methods
  .createPool()
  .accounts({
    pool: poolPda,
    tokenMint: tokenMint,
    poolTokenAccount: poolTokenAccount,
    payer: creator.publicKey,
    tokenProgram: TOKEN_PROGRAM_ID,
    associatedTokenProgram: ASSOCIATED_PROGRAM_ID,
    rent: SYSVAR_RENT_PUBKEY,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

### Add Liquidity

```typescript
const [poolPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_pool"), tokenMint.toBuffer()],
  program.programId
);

const [poolSolVault] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_sol_vault"), tokenMint.toBuffer()],
  program.programId
);

const poolTokenAccount = await getAssociatedTokenAddress(
  tokenMint,
  poolPda,
  true
);

const userTokenAccount = await getAssociatedTokenAddress(
  tokenMint,
  user.publicKey
);

await program.methods
  .addLiquidity()
  .accounts({
    pool: poolPda,
    poolSolVault: poolSolVault,
    tokenMint: tokenMint,
    poolTokenAccount: poolTokenAccount,
    userTokenAccount: userTokenAccount,
    user: user.publicKey,
    tokenProgram: TOKEN_PROGRAM_ID,
    associatedTokenProgram: ASSOCIATED_PROGRAM_ID,
    rent: SYSVAR_RENT_PUBKEY,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

### Buy Tokens

```typescript
import { BN } from "bn.js";
import { ComputeBudgetProgram } from "@solana/web3.js";

const [curveConfig] = PublicKey.findProgramAddressSync(
  [Buffer.from("CurveConfiguration")],
  program.programId
);

const [poolPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_pool"), tokenMint.toBuffer()],
  program.programId
);

const [poolSolVault] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_sol_vault"), tokenMint.toBuffer()],
  program.programId
);

const poolTokenAccount = await getAssociatedTokenAddress(
  tokenMint,
  poolPda,
  true
);

const userTokenAccount = await getAssociatedTokenAddress(
  tokenMint,
  buyer.publicKey
);

const tx = new Transaction().add(
  ComputeBudgetProgram.setComputeUnitLimit({ units: 200_000 }),
  ComputeBudgetProgram.setComputeUnitPrice({ microLamports: 200_000 }),
  await program.methods
    .buy(new BN(10 ** 8)) // 0.1 SOL in lamports
    .accounts({
      dexConfigurationAccount: curveConfig,
      pool: poolPda,
      tokenMint: tokenMint,
      poolSolVault: poolSolVault,
      poolTokenAccount: poolTokenAccount,
      userTokenAccount: userTokenAccount,
      user: buyer.publicKey,
      tokenProgram: TOKEN_PROGRAM_ID,
      associatedTokenProgram: ASSOCIATED_PROGRAM_ID,
      rent: SYSVAR_RENT_PUBKEY,
      systemProgram: SystemProgram.programId,
    })
    .instruction()
);

await sendAndConfirmTransaction(connection, tx, [buyer]);
```

### Sell Tokens

```typescript
const [solVault, bump] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_sol_vault"), tokenMint.toBuffer()],
  program.programId
);

const tx = new Transaction().add(
  ComputeBudgetProgram.setComputeUnitLimit({ units: 200_000 }),
  ComputeBudgetProgram.setComputeUnitPrice({ microLamports: 200_000 }),
  await program.methods
    .sell(tokenAmount, bump) // token amount in smallest unit
    .accounts({
      dexConfigurationAccount: curveConfig,
      pool: poolPda,
      tokenMint: tokenMint,
      poolSolVault: solVault,
      poolTokenAccount: poolTokenAccount,
      userTokenAccount: userTokenAccount,
      user: seller.publicKey,
      tokenProgram: TOKEN_PROGRAM_ID,
      associatedTokenProgram: ASSOCIATED_PROGRAM_ID,
      rent: SYSVAR_RENT_PUBKEY,
      systemProgram: SystemProgram.programId,
    })
    .instruction()
);

await sendAndConfirmTransaction(connection, tx, [seller]);
```

### Remove Liquidity (Creator Only)

```typescript
const [poolSolVault, bump] = PublicKey.findProgramAddressSync(
  [Buffer.from("liquidity_sol_vault"), tokenMint.toBuffer()],
  program.programId
);

await program.methods
  .removeLiquidity(bump)
  .accounts({
    pool: poolPda,
    tokenMint: tokenMint,
    poolTokenAccount: poolTokenAccount,
    userTokenAccount: userTokenAccount,
    poolSolVault: poolSolVault,
    user: creator.publicKey, // Must be pool creator
    tokenProgram: TOKEN_PROGRAM_ID,
    associatedTokenProgram: ASSOCIATED_PROGRAM_ID,
    rent: SYSVAR_RENT_PUBKEY,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

## 🔐 Security

- **Input Validation**: All amounts validated before processing
- **Access Control**: Creator-only liquidity removal
- **Overflow Protection**: Safe arithmetic operations
- **Account Verification**: PDA seeds and bumps verified
- **Reserve Checks**: Ensures sufficient liquidity before trades
- **Amount Checks**: Validates amounts are greater than zero
- **Reserve Validation**: Prevents selling more tokens than available

## 📊 Protocol Constants

```rust
INITIAL_PRICE_DIVIDER: u64 = 800_000        // lamports per token
INITIAL_LAMPORTS_FOR_POOL: u64 = 10_000_000 // 0.01 SOL initial liquidity
TOKEN_SELL_LIMIT_PERCENT: u64 = 8000        // 80% sell limit
PROPORTION: u64 = 1280                       // Bonding curve proportion
```

## 📊 Bonding Curve Formula

The protocol uses a quadratic bonding curve for price discovery:

### Buy Formula
```
bought_amount = (total_supply - reserve_token) / 1_000_000 / 1_000_000_000
root_val = sqrt(PROPORTION * sol_amount / 1_000_000_000 + bought_amount²)
token_output = (root_val - bought_amount) * 1_000_000 * 1_000_000_000
```

### Sell Formula
```
bought_amount = (total_supply - reserve_token) / 1_000_000 / 1_000_000_000
result_amount = (total_supply - reserve_token - amount) / 1_000_000 / 1_000_000_000
sol_output = (bought_amount² - result_amount²) / PROPORTION * 1_000_000_000
```

## 🧪 Testing

Run the test suite:

```bash
anchor test
# or
yarn test
```

Test coverage includes:
- Protocol initialization
- Pool creation
- Liquidity operations (add/remove)
- Buy/sell transactions
- Error handling
- Edge cases and validation

## 📝 Demo Transactions

### Devnet Examples
- **Main Wallet**: [en1omyBPyReHeUQfRvFqPtDPrzwQWSuKQMRctXLFmwh](https://solscan.io/account/en1omyBPyReHeUQfRvFqPtDPrzwQWSuKQMRctXLFmwh?cluster=devnet)
- **Initialize**: [Transaction](https://solscan.io/tx/LhMyuC3uQbN3rxMwRHFZ17o6VGKtuyztesjpHuG3JnZqEFpRfRnnDBSwPCuXJnPkVfuLMGXEEaUd51m7E1zM99m?cluster=devnet)
- **Create Pool**: [Transaction](https://solscan.io/tx/48J3SsHG1urNR8BmCPKwX2gdq6SX7bkNRdXYjKT45npVTYdgftMbaJMyTBniMCzJa6BnPkmcip8pd4aTyXEnWoGj?cluster=devnet)
- **Add Whitelist**: [Transaction](https://solscan.io/tx/7Z9Fz18Eo99MAupb7tdSuMiYcz3pqvJdnCqKhWQuGrFtKcBKoxWJFKrk6H8Zqy5NvxgfZaukf2BgN4cvKTGhyju?cluster=devnet)
- **Migrate Meteora**: [Transaction](https://solscan.io/tx/524N14xCr75EiWP96xeQ6hFUxE8ewspjCbWUxqRZnCZfdGgCLVZDFuvxAQGka6rtArgKFDcPi2JYVU9JowyZvC8Z?cluster=devnet)

## 🐛 Error Codes

The program includes comprehensive error handling:

- `DuplicateTokenNotAllowed` - Duplicate tokens in pool
- `InvalidAmount` - Invalid amount (zero or invalid)
- `InvalidFee` - Fee outside valid range (0-100)
- `NotCreator` - Unauthorized liquidity removal
- `NotEnoughSolInVault` - Insufficient SOL reserves
- `NotEnoughTokenInVault` - Insufficient token reserves
- `TokenAmountToSellTooBig` - Sell amount exceeds reserves
- `OverflowOrUnderflowOccurred` - Arithmetic overflow/underflow

## 🤝 Contributing

Contributions are welcome! Please ensure:
- Code follows Rust best practices
- All tests pass
- Documentation is updated
- Security considerations are addressed
- Follow existing code style and patterns

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

- **Telegram**: [@CryptoSlayer](https://t.me/hinokamikagoora)
- **GitHub**: [CryptoSlayer](https://github.com/hinokamikagura)

**⚠️ Disclaimer**: This is a development version. Use at your own risk. Always audit smart contracts before deploying to mainnet. The code has been optimized and cleaned, but thorough security audits are recommended for production use.
