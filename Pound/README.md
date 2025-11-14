# CompoundStack 

**Advanced Liquid Staking Platform on Stacks**

CompoundStack is a liquid staking protocol that allows users to stake their STX tokens and receive csSTX (CompoundStack STX) in return, enabling them to maintain liquidity while earning Bitcoin rewards through Stacks' Proof-of-Transfer (PoX) mechanism.

##  Features

- **Liquid Staking**: Stake STX and receive csSTX tokens that represent your staked position
- **Auto-Compounding**: Automatically restake rewards to maximize yields
- **Maintain Liquidity**: Use csSTX in DeFi protocols while earning staking rewards
- **Bitcoin Rewards**: Earn BTC through Stacks' native PoX mechanism
- **Dynamic Exchange Rate**: csSTX value appreciates as rewards compound
- **Low Fees**: Only 2% protocol fee on unstaking

##  Architecture

### Smart Contract Components

1. **Staking Module**: Handle STX deposits and csSTX minting
2. **Unstaking Module**: Burn csSTX and return STX with dynamic exchange rate
3. **Rewards Distribution**: Manage and distribute PoX rewards
4. **Auto-Compounding**: Reinvest rewards automatically
5. **SIP-010 Token**: csSTX follows the standard fungible token interface

### Token Economics

- **Initial Rate**: 1 STX = 1 csSTX
- **Dynamic Rate**: Exchange rate increases as rewards compound
- **Minimum Stake**: 1,000 STX
- **Protocol Fee**: 2% on unstaking (200 basis points)

##  Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Basic understanding of Clarity smart contracts
- Node.js and npm (for testing utilities)

### Installation

```bash
# Clone the repository
git clone https://github.com/mercyy09/Compound-Stack.git
cd compoundstack

# Install Clarinet (if not already installed)
# macOS
brew install clarinet

# Or use the installer
curl -L https://github.com/hirosystems/clarinet/releases/download/v1.8.0/clarinet-linux-x64.tar.gz | tar xz
```

### Project Structure

```
compoundstack/
├── contracts/
│   └── compoundstack.clar          # Main staking contract
├── tests/
│   └── compoundstack_test.ts       # Contract tests
├── settings/
│   └── Devnet.toml                 # Development network config
├── Clarinet.toml                   # Project configuration
└── README.md
```

##  Usage

### For Users

#### Staking STX

```clarity
;; Stake 10,000 STX (amount in micro-STX)
(contract-call? .compoundstack stake u10000000000)
;; Returns: {staked: u10000000000, csstx-minted: u10000000000}
```

#### Unstaking

```clarity
;; Unstake by burning csSTX
(contract-call? .compoundstack unstake u5000000000)
;; Returns: {unstaked: stx-amount, csstx-burned: u5000000000, fee: fee-amount, net-return: net-amount}
```

#### Compounding Rewards

```clarity
;; Automatically restake pending rewards
(contract-call? .compoundstack compound-rewards)
```

#### Checking Balance

```clarity
;; Get your csSTX balance
(contract-call? .compoundstack get-balance tx-sender)

;; Get your staking position
(contract-call? .compoundstack get-user-stake tx-sender)

;; Get your rewards
(contract-call? .compoundstack get-user-rewards tx-sender)
```

### For Integrators

csSTX is a standard SIP-010 fungible token and can be integrated into any DeFi protocol:

```clarity
;; Transfer csSTX
(contract-call? .compoundstack transfer u1000000000 tx-sender 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 none)

;; Get token info
(contract-call? .compoundstack get-name)        ;; "CompoundStack Token"
(contract-call? .compoundstack get-symbol)      ;; "csSTX"
(contract-call? .compoundstack get-decimals)    ;; u6
```

##  Contract Functions

### Public Functions

| Function | Description | Parameters |
|----------|-------------|------------|
| `stake` | Deposit STX and receive csSTX | `amount: uint` |
| `unstake` | Burn csSTX and withdraw STX | `csstx-amount: uint` |
| `compound-rewards` | Auto-restake pending rewards | None |
| `transfer` | Transfer csSTX tokens | `amount, sender, recipient, memo` |

### Read-Only Functions

| Function | Description | Returns |
|----------|-------------|---------|
| `get-total-staked` | Total STX staked in protocol | `uint` |
| `get-csstx-supply` | Total csSTX supply | `uint` |
| `get-exchange-rate` | Current STX/csSTX exchange rate | `uint` |
| `get-user-stake` | User's staking position | `{stx-amount, csstx-amount, ...}` |
| `get-protocol-stats` | Overall protocol statistics | `{total-staked, exchange-rate, ...}` |

### Admin Functions

| Function | Description | Access |
|----------|-------------|--------|
| `distribute-rewards` | Distribute PoX cycle rewards | Owner only |
| `toggle-stacking` | Enable/disable new stakes | Owner only |
| `withdraw-protocol-fees` | Withdraw accumulated fees | Owner only |

##  Exchange Rate Mechanism

The exchange rate between STX and csSTX is dynamic and increases over time as rewards compound:

```
Exchange Rate = (Total STX in Pool) / (Total csSTX Supply)
```

**Example:**
- Day 1: 1 STX = 1 csSTX (1:1 ratio)
- After rewards: 1.1 STX backing per 1 csSTX (1:1.1 ratio)
- Your csSTX becomes more valuable over time!

##  Security

### Audits

- [ ] Internal security review
- [ ] External audit (pending)
- [ ] Bug bounty program (planned)

### Best Practices

- All critical functions include authorization checks
- Minimum stake amounts prevent dust attacks
- Exchange rate calculations prevent manipulation
- Protocol fees are isolated and withdrawable only by admin

### Known Limitations

- No emergency pause mechanism (planned for v2)
- Reward distribution is manual (automation planned)
- Single admin key (multi-sig planned)

##  Roadmap

### Phase 1: MVP (Current)
- [ ] Core staking/unstaking functionality
- [ ] SIP-010 token implementation
- [ ] Basic reward distribution
- [ ] Auto-compounding

### Phase 2: Enhancement
- [ ] Automated PoX integration
- [ ] Multi-signature admin controls
- [ ] Emergency pause mechanism
- [ ] Enhanced analytics dashboard

### Phase 3: Ecosystem Integration
- [ ] DEX integrations for csSTX trading
- [ ] Lending protocol integrations
- [ ] Cross-chain bridges
- [ ] Mobile app

### Phase 4: Governance
- [ ] DAO implementation
- [ ] COMP governance token
- [ ] Community-driven upgrades