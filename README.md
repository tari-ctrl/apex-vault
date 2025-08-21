# ApexVault Protocol

[![Clarity Version](https://img.shields.io/badge/Clarity-3.0-blue)](https://docs.stacks.co/clarity)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Vitest-yellow)](tests/)

> A next-generation DeFi contract designed to merge staking, governance, and protocol resilience into a single, analytics-driven framework secured on Stacks.

## Overview

ApexVault empowers users with a dynamic staking system featuring optional lock periods, multi-tier rewards, and on-chain governance. Participants can earn enhanced rewards, gain voting power, and shape protocol evolution through proposals. The system integrates detailed position tracking and health metrics while providing robust emergency controls for contract stability.

## Key Features

- **Multi-Tier Staking System**: Progressive reward multipliers based on stake amounts
- **Flexible Lock Periods**: Optional time-based locks with enhanced rewards
- **On-Chain Governance**: Proposal creation and voting with stake-weighted power
- **Analytics Token**: Fungible token for advanced protocol features
- **Emergency Controls**: Pause/resume functionality for contract security
- **Health Monitoring**: Comprehensive position tracking and metrics
- **Cooldown Mechanisms**: Security-focused unstaking procedures

## System Architecture

### Contract Components

```
ApexVault Protocol
├── Core Staking Engine
│   ├── Stake Management
│   ├── Tier System
│   └── Reward Calculation
├── Governance Module
│   ├── Proposal Creation
│   ├── Voting Mechanism
│   └── Execution Logic
├── Analytics Framework
│   ├── Position Tracking
│   ├── Health Metrics
│   └── Performance Analytics
└── Security Layer
    ├── Emergency Controls
    ├── Access Management
    └── Cooldown Periods
```

### Data Flow

```
1. User Stakes STX
   ├── Validate Amount & Lock Period
   ├── Transfer STX to Contract
   ├── Calculate Tier & Multipliers
   ├── Update User Position
   └── Grant Voting Power

2. Governance Participation
   ├── Create Proposals (Min Voting Power Required)
   ├── Vote on Active Proposals
   ├── Weight Votes by Staking Power
   └── Execute Successful Proposals

3. Unstaking Process
   ├── Initiate Unstake Request
   ├── Start Cooldown Period
   ├── Wait for Cooldown Completion
   └── Complete Unstake & Withdraw
```

## Contract Architecture

### Core Data Structures

#### UserPositions

Tracks comprehensive user state including:

- Total collateral and debt positions
- Health factor calculations
- Staked STX amounts
- Analytics token holdings
- Voting power and tier level
- Reward multipliers

#### StakingPositions

Manages individual staking records:

- Stake amount and timing
- Lock period configurations
- Cooldown state management
- Accumulated rewards tracking

#### TierLevels

Defines reward tiers:

- Minimum stake requirements
- Reward multipliers
- Feature access permissions

#### Proposals

Governance proposal structure:

- Creator and description
- Voting period management
- Vote tallying (for/against)
- Execution status

### Tier System

| Tier | Minimum Stake | Reward Multiplier | Features |
|------|---------------|-------------------|----------|
| 1    | 1,000,000 STX | 1.0x | Basic staking |
| 2    | 5,000,000 STX | 1.5x | Enhanced governance |
| 3    | 10,000,000 STX | 2.0x | Advanced analytics |

### Lock Period Multipliers

- **No Lock (0 blocks)**: 1.0x multiplier
- **1 Month (4,320 blocks)**: 1.25x multiplier  
- **2+ Months (8,640+ blocks)**: 1.5x multiplier

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 2.0
- [Node.js](https://nodejs.org/) >= 18
- [Stacks CLI](https://docs.stacks.co/build-apps/references/stacks-cli)

### Installation

```bash
# Clone the repository
git clone https://github.com/tari-ctrl/apex-vault.git
cd apex-vault

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Contract Deployment

```bash
# Format contracts
clarinet fmt

# Deploy to devnet
clarinet integrate

# Deploy to testnet
clarinet deploy --testnet
```

## Usage Examples

### Staking STX

```clarity
;; Stake 5,000,000 STX with 1-month lock
(contract-call? .apex-vault stake-stx u5000000 u4320)
```

### Creating Governance Proposals

```clarity
;; Create a proposal (requires minimum voting power)
(contract-call? .apex-vault create-proposal 
  u"Increase base reward rate to 6%" 
  u1440) ;; 24-hour voting period
```

### Voting on Proposals

```clarity
;; Vote for proposal #1
(contract-call? .apex-vault vote-on-proposal u1 true)
```

### Unstaking Process

```clarity
;; Step 1: Initiate unstake
(contract-call? .apex-vault initiate-unstake u1000000)

;; Step 2: Wait for cooldown period (24 hours)
;; Step 3: Complete unstake
(contract-call? .apex-vault complete-unstake)
```

## API Reference

### Public Functions

#### `initialize-contract()`

Initializes tier levels and protocol parameters.

- **Returns**: `(ok true)` on success
- **Auth**: Contract owner only

#### `stake-stx(amount uint, lock-period uint)`

Stakes STX with optional lock period.

- **Parameters**:
  - `amount`: STX amount to stake (minimum 1,000,000)
  - `lock-period`: Lock duration in blocks (0, 4320, or 8640)
- **Returns**: `(ok true)` on success

#### `initiate-unstake(amount uint)`

Starts cooldown period for unstaking.

- **Parameters**:
  - `amount`: STX amount to unstake
- **Returns**: `(ok true)` on success

#### `complete-unstake()`

Finalizes unstake after cooldown completion.

- **Returns**: `(ok true)` on success

#### `create-proposal(description, voting-period)`

Creates new governance proposal.

- **Parameters**:
  - `description`: Proposal description (10-256 chars)
  - `voting-period`: Voting duration (100-2880 blocks)
- **Returns**: `(ok proposal-id)` on success

#### `vote-on-proposal(proposal-id uint, vote-for bool)`

Votes on active proposal.

- **Parameters**:
  - `proposal-id`: ID of proposal to vote on
  - `vote-for`: true for yes, false for no
- **Returns**: `(ok true)` on success

### Read-Only Functions

#### `get-contract-owner()`

Returns contract owner principal.

#### `get-stx-pool()`

Returns total STX in staking pool.

#### `get-proposal-count()`

Returns current proposal count.

## Security Features

### Access Controls

- Contract owner privileges for emergency functions
- Minimum voting power requirements for proposal creation
- Stake-weighted voting system

### Emergency Mechanisms

- Contract pause/resume functionality
- Emergency mode activation
- Cooldown periods for unstaking

### Validation Checks

- Minimum stake enforcement
- Lock period validation
- Proposal parameter validation
- Health factor monitoring

## Testing

The project includes comprehensive test coverage using Vitest and Clarinet SDK:

```bash
# Run all tests
npm test

# Run tests with coverage report
npm run test:report

# Watch mode for development
npm run test:watch
```

Test files are located in the `tests/` directory and cover:

- Staking functionality
- Governance mechanisms
- Security controls
- Edge cases and error conditions

## Configuration

### Network Settings

Configuration files are located in the `settings/` directory:

- `Devnet.toml`: Local development settings
- `Testnet.toml`: Stacks testnet configuration
- `Mainnet.toml`: Production deployment settings

### Contract Parameters

Key protocol parameters (modifiable by governance):

- Base reward rate: 5% (500 basis points)
- Bonus rate: 1% (100 basis points)
- Minimum stake: 1,000,000 STX
- Cooldown period: 1,440 blocks (24 hours)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow Clarity best practices
- Add comprehensive tests for new features
- Update documentation for API changes
- Run `clarinet check` before submitting
- Ensure all tests pass

## Error Codes

| Code | Description |
|------|-------------|
| 1000 | ERR-NOT-AUTHORIZED |
| 1001 | ERR-INVALID-PROTOCOL |
| 1002 | ERR-INVALID-AMOUNT |
| 1003 | ERR-INSUFFICIENT-STX |
| 1004 | ERR-COOLDOWN-ACTIVE |
| 1005 | ERR-NO-STAKE |
| 1006 | ERR-BELOW-MINIMUM |
| 1007 | ERR-PAUSED |

## Roadmap

### Phase 1: Core Protocol ✅

- [x] Basic staking functionality
- [x] Tier system implementation
- [x] Governance framework
- [x] Security controls

### Phase 2: Advanced Features 🚧

- [ ] Liquid staking derivatives
- [ ] Cross-chain integrations
- [ ] Advanced analytics dashboard
- [ ] Automated rebalancing

### Phase 3: Ecosystem Expansion 📋

- [ ] Third-party integrations
- [ ] Mobile application
- [ ] Institutional features
- [ ] Layer 2 optimization

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Stacks Foundation for the Clarity language
- Hiro Systems for development tools
- The DeFi community for inspiration and feedback
