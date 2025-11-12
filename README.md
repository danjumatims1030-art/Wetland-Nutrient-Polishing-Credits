# Wetland Nutrient Polishing Credits

A blockchain-based system for verifying, tracking, and trading constructed wetland nutrient removal performance credits.

## Overview

This project implements a decentralized marketplace for wetland nutrient polishing credits, enabling transparent verification and trading of environmental credits based on actual nutrient removal performance in constructed wetlands. The system uses smart contracts on the Stacks blockchain to ensure accountability, transparency, and efficient market operations.

## System Architecture

The Wetland Nutrient Polishing Credits system consists of three core smart contracts that work together to create a complete credit lifecycle:

### 1. Inlet-Outlet Oracle Contract
**Purpose**: Data Collection and Verification

The inlet-outlet oracle contract manages the collection and storage of water quality data from constructed wetlands using flow-weighted composite sampling with autosamplers.

**Key Features**:
- Records inlet and outlet nutrient concentrations
- Stores flow measurements and composite sampling data
- Maintains temporal records for performance tracking
- Provides data verification and validation
- Ensures data integrity through blockchain immutability

**Use Case**: Wetland operators submit autosampler data showing influent and effluent nutrient concentrations (nitrogen, phosphorus) along with flow rates to establish baseline performance metrics.

### 2. Retention Model Contract
**Purpose**: Credit Calculation and Quantification

The retention model contract calculates nutrient removal credits using a first-order areal rate constant model with temperature correction algorithms.

**Key Features**:
- Implements first-order kinetic models for nutrient removal
- Applies temperature correction factors for seasonal variations
- Calculates actual kilograms of nutrients removed
- Generates verifiable credit quantities
- Accounts for wetland area and hydraulic loading rates

**Use Case**: Using inlet-outlet data, the model calculates the actual mass of nutrients removed (kg N or kg P), adjusted for temperature and wetland characteristics, generating quantified credits.

### 3. Market Clearing Contract
**Purpose**: Trading and Market Operations

The market clearing contract facilitates the trading of verified nutrient removal credits through batch auctions with buffer reserves to ensure ecosystem resilience.

**Key Features**:
- Implements batch auction mechanisms for price discovery
- Manages buy and sell orders for nutrient credits
- Maintains buffer reserves (percentage of credits withheld)
- Executes market clearing at regular intervals
- Handles credit transfers and settlement
- Tracks credit ownership and transaction history

**Use Case**: Credit buyers (municipalities, developers) and sellers (wetland operators) participate in periodic auctions. The system clears markets, establishes prices, and transfers credits while maintaining buffer reserves for environmental safety margins.

## Technical Specifications

**Blockchain**: Stacks (Clarity smart contracts)

**Contract Language**: Clarity (.clar)

**Development Tool**: Clarinet

**Credit Units**: Kilograms (kg) of nutrients removed

**Nutrients Tracked**: 
- Nitrogen (N)
- Phosphorus (P)

## Credit Lifecycle

1. **Data Collection**: Wetland operators deploy autosamplers to collect flow-weighted composite samples at inlet and outlet points
2. **Data Submission**: Operators submit verified sampling data to the inlet-outlet oracle contract
3. **Credit Calculation**: The retention model processes data to calculate nutrient removal quantities with temperature corrections
4. **Credit Issuance**: Verified credits are minted and assigned to wetland operators
5. **Market Listing**: Operators list credits for sale in the marketplace
6. **Auction Execution**: Batch auctions clear periodically, matching buyers and sellers
7. **Credit Transfer**: Credits transfer to buyers upon successful auction settlement
8. **Buffer Management**: System maintains reserve buffers to ensure environmental integrity

## Environmental Impact

This system incentivizes the construction and maintenance of high-performance wetlands for water quality improvement by:
- Providing economic value for nutrient removal services
- Ensuring transparent and verifiable environmental outcomes
- Creating market-based mechanisms for water quality trading
- Supporting compliance with nutrient reduction regulations
- Encouraging innovation in wetland design and operation

## Installation

```bash
# Clone the repository
git clone https://github.com/danjumatims1030-art/Wetland-Nutrient-Polishing-Credits.git

# Navigate to project directory
cd Wetland-Nutrient-Polishing-Credits

# Install dependencies
npm install

# Check contracts
clarinet check
```

## Testing

```bash
# Run all tests
npm test

# Run specific test file
clarinet test tests/inlet-outlet-oracle_test.ts
```

## Development

```bash
# Create a new contract
clarinet contract new <contract-name>

# Check contract syntax
clarinet check

# Start local development environment
clarinet integrate
```

## Configuration

Contract configurations are managed in `Clarinet.toml`. Network-specific settings are available in:
- `settings/Devnet.toml` - Local development
- `settings/Testnet.toml` - Testnet deployment  
- `settings/Mainnet.toml` - Production deployment

## Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Make your changes with clear commit messages
4. Test thoroughly using `clarinet check` and `clarinet test`
5. Submit a pull request with detailed description

## License

MIT License

## Contact

For questions, issues, or collaboration opportunities, please open an issue on GitHub.

## Acknowledgments

This project addresses critical water quality challenges by leveraging blockchain technology for environmental credit systems. Special thanks to the Stacks ecosystem and Clarinet development tools that make decentralized environmental markets possible.
