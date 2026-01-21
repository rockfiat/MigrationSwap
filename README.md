# MigrationSwap

Environmental displacement protocol delivering on-chain derivatives tied to climate-induced migration patterns, refugee flow dynamics, and territorial reorganization metrics.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Contract Functions](#contract-functions)
- [Deployment Guide](#deployment-guide)
- [Testing](#testing)
- [Security Considerations](#security-considerations)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

MigrationSwap is a decentralized protocol built on the Stacks blockchain using the Clarity smart contract language. The protocol enables the creation and trading of derivatives instruments based on environmental displacement metrics, including:

- Climate-induced migration patterns
- Refugee flow dynamics
- Territorial reorganization metrics

By tokenizing these real-world environmental and humanitarian indicators, MigrationSwap creates a transparent, immutable, and programmable framework for hedging, speculation, and risk management related to global displacement events.

---

## Features

### Core Functionality

- **Displacement Derivatives**: Create and manage derivative contracts tied to migration metrics
- **Oracle Integration**: Support for external data feeds providing verified displacement statistics
- **Position Management**: Open, close, and manage trading positions on migration indices
- **Settlement Mechanism**: Automated settlement based on oracle-verified outcomes
- **Risk Parameters**: Configurable collateral requirements and liquidation thresholds

### Protocol Capabilities

- **Multi-Asset Support**: Handle multiple displacement indices simultaneously
- **Time-Locked Contracts**: Support for various contract durations and expiration dates
- **Transparent Pricing**: On-chain price discovery and fair value calculations
- **Immutable Records**: Permanent audit trail of all protocol activities

---

## Technical Specifications

| Specification | Value |
|---------------|-------|
| Blockchain | Stacks |
| Smart Contract Language | Clarity |
| Clarity Version | 3 |
| Epoch | Latest |
| Runtime | Clarinet SDK v3.6.0+ |
| Transaction Library | @stacks/transactions v7.2.0 |

### Dependencies

- **Clarinet SDK**: ^3.6.0 - Development and testing framework
- **Stacks Transactions**: ^7.2.0 - Transaction construction and signing
- **Vitest**: ^3.2.4 - Unit testing framework
- **vitest-environment-clarinet**: ^2.3.0 - Clarinet integration for Vitest

---

## Project Structure

```
MigrationSwap/
├── README.md
├── .gitignore
└── MigrationSwap_contract/
    ├── Clarinet.toml           # Project configuration
    ├── package.json            # Node.js dependencies
    ├── tsconfig.json           # TypeScript configuration
    ├── vitest.config.js        # Test runner configuration
    ├── contracts/
    │   └── MigrationSwap.clar  # Main smart contract
    ├── tests/                  # Test suites
    ├── settings/               # Environment configurations
    └── .vscode/                # VS Code settings
```

---

## Installation

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [Clarinet](https://github.com/hirosystems/clarinet) (v2.0 or higher)
- [Git](https://git-scm.com/)

### Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-org/MigrationSwap.git
   cd MigrationSwap
   ```

2. **Install dependencies**

   ```bash
   cd MigrationSwap_contract
   npm install
   ```

3. **Verify installation**

   ```bash
   clarinet check
   ```

---

## Usage

### Local Development Console

Launch the Clarinet REPL for interactive development:

```bash
cd MigrationSwap_contract
clarinet console
```

### Contract Interaction Examples

#### Deploy and Initialize

```clarity
;; Deploy contract (handled by Clarinet)
;; Initialize protocol parameters after deployment
```

#### Creating a Displacement Derivative

```clarity
;; Example: Create a new derivative position
;; (contract-call? .MigrationSwap create-position
;;     u1000000         ;; collateral amount in microSTX
;;     "CLIMATE-IDX-01" ;; displacement index identifier
;;     u30              ;; duration in blocks
;;     true             ;; position direction (long)
;; )
```

#### Querying Position Data

```clarity
;; Example: Read position details
;; (contract-call? .MigrationSwap get-position tx-sender u1)
```

#### Settling a Contract

```clarity
;; Example: Settle an expired derivative
;; (contract-call? .MigrationSwap settle-position u1)
```

---

## Contract Functions

### Public Functions

The MigrationSwap contract exposes the following public functions for protocol interaction:

| Function | Description | Parameters |
|----------|-------------|------------|
| `create-position` | Open a new derivative position | collateral, index-id, duration, direction |
| `close-position` | Close an existing position before expiry | position-id |
| `settle-position` | Settle an expired derivative | position-id |
| `add-collateral` | Increase position collateral | position-id, amount |
| `withdraw-collateral` | Remove excess collateral | position-id, amount |

### Read-Only Functions

| Function | Description | Parameters |
|----------|-------------|------------|
| `get-position` | Retrieve position details | owner, position-id |
| `get-index-price` | Get current index value | index-id |
| `get-protocol-stats` | Retrieve protocol statistics | none |
| `calculate-pnl` | Compute profit/loss for position | position-id |
| `get-liquidation-price` | Get liquidation threshold | position-id |

### Administrative Functions

| Function | Description | Access |
|----------|-------------|--------|
| `set-oracle` | Configure oracle data source | Contract owner |
| `update-parameters` | Modify protocol parameters | Contract owner |
| `pause-protocol` | Emergency pause functionality | Contract owner |
| `resume-protocol` | Resume protocol operations | Contract owner |

---

## Deployment Guide

### Testnet Deployment

1. **Configure network settings**

   Edit `MigrationSwap_contract/settings/Testnet.toml` with your testnet configuration.

2. **Generate deployment plan**

   ```bash
   clarinet deployments generate --testnet
   ```

3. **Deploy to testnet**

   ```bash
   clarinet deployments apply --testnet
   ```

### Mainnet Deployment

1. **Audit preparation**

   - Complete security audit
   - Verify all test cases pass
   - Review deployment parameters

2. **Configure mainnet settings**

   Edit `MigrationSwap_contract/settings/Mainnet.toml` with production configuration.

3. **Generate and review deployment plan**

   ```bash
   clarinet deployments generate --mainnet
   ```

4. **Execute mainnet deployment**

   ```bash
   clarinet deployments apply --mainnet
   ```

### Post-Deployment Verification

```bash
# Verify contract deployment
clarinet deployments check --mainnet

# Test contract calls against deployed instance
stx call_read_only_function <contract-address> MigrationSwap get-protocol-stats
```

---

## Testing

### Run All Tests

```bash
cd MigrationSwap_contract
npm test
```

### Run Tests with Coverage

```bash
npm run test:report
```

### Watch Mode (Development)

```bash
npm run test:watch
```

### Clarinet Native Testing

```bash
clarinet test
```

### Test Structure

Tests are located in `MigrationSwap_contract/tests/` and use the Vitest framework with Clarinet integration:

```typescript
// Example test structure
import { describe, it, expect } from 'vitest';
import { Cl } from '@stacks/transactions';

describe('MigrationSwap', () => {
  it('should create a new position', () => {
    // Test implementation
  });

  it('should settle expired positions', () => {
    // Test implementation
  });
});
```

---

## Security Considerations

### Smart Contract Security

- **Reentrancy Protection**: All state changes occur before external calls
- **Integer Overflow**: Clarity's native uint handling prevents overflow attacks
- **Access Control**: Administrative functions restricted to contract owner
- **Input Validation**: All public function inputs are validated before processing

### Oracle Security

- **Data Verification**: Oracle data should be sourced from multiple providers
- **Staleness Checks**: Implement timestamp validation for oracle updates
- **Fallback Mechanisms**: Define behavior when oracle data is unavailable

### Operational Security

- **Emergency Pause**: Protocol includes pause functionality for critical situations
- **Upgrade Path**: Plan for contract upgrades via proxy patterns if needed
- **Key Management**: Secure storage of deployment and administrative keys

### Audit Recommendations

Before mainnet deployment:

1. Complete a professional security audit
2. Implement a bug bounty program
3. Conduct thorough testnet testing
4. Document all administrative procedures
5. Establish incident response protocols

### Known Limitations

- Clarity contracts are immutable once deployed
- Oracle dependency creates external trust requirements
- Block time variations may affect time-sensitive operations

---

## Contributing

Contributions are welcome. Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Write tests for new functionality
4. Ensure all tests pass (`npm test`)
5. Submit a pull request with a clear description

### Code Standards

- Follow Clarity best practices
- Document all public functions
- Maintain test coverage above 80%
- Use meaningful variable and function names

---

## License

This project is licensed under the ISC License. See the LICENSE file for details.

---

## Contact

For questions, issues, or collaboration inquiries, please open an issue in the repository.

---

**Disclaimer**: This protocol deals with sensitive humanitarian data. Users should ensure compliance with all applicable regulations regarding the use of migration and displacement information. The protocol is provided as-is without warranty of any kind.
