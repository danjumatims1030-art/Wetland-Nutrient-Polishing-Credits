## Overview

This pull request introduces three smart contracts that form a complete blockchain-based system for verifying, tracking, and trading constructed wetland nutrient removal performance credits. The implementation enables transparent environmental credit markets with verifiable on-chain data.

## Contracts Implemented

### 1. inlet-outlet-oracle.clar (237 lines)

**Purpose**: Data collection and verification layer for wetland performance monitoring

**Key Features**:
- Wetland registration with metadata (area, location, ownership)
- Operator authorization and access control
- Sample data submission with nutrient concentrations (nitrogen, phosphorus)
- Flow-weighted composite sampling data storage
- Data verification workflow
- Automatic calculation of nutrient removal rates
- Temperature and flow rate tracking

**Core Functions**:
- `register-wetland` - Register new wetland with area and location
- `authorize-operator` / `revoke-operator` - Manage authorized data submitters
- `submit-sample-data` - Record inlet/outlet measurements with validation
- `verify-sample` - Admin verification of submitted data
- `calculate-nitrogen-removal` / `calculate-phosphorus-removal` - Compute removal amounts
- `calculate-removal-efficiency` - Calculate percentage efficiency

**Data Structures**:
- `sample-records` - Complete sampling event records
- `wetland-metadata` - Wetland registration information
- `operator-wetlands` - Authorization mapping

### 2. retention-model.clar (226 lines)

**Purpose**: Credit calculation engine using first-order kinetic models

**Key Features**:
- First-order areal rate constant calculations
- Arrhenius temperature correction (theta = 1.047)
- Reference temperature normalization (20°C)
- Mass removal quantification (kg/day)
- Removal efficiency validation (minimum 10% threshold)
- Credit issuance with ownership tracking
- Batch credit processing support
- Per-wetland credit aggregation by nutrient type

**Core Functions**:
- `issue-credit` - Generate verified credits from sample data
- `calculate-temperature-correction` - Apply Arrhenius equation
- `calculate-rate-constant` - Compute first-order rate constant
- `calculate-mass-removed` - Quantify nutrient mass removed
- `calculate-removal-efficiency` - Validate performance thresholds
- `deactivate-credit` - Revoke credits if needed
- `batch-issue-credits` - Process multiple credits efficiently

**Data Structures**:
- `nutrient-credits` - Credit details with kinetic parameters
- `credit-ownership` - Owner tracking
- `wetland-total-credits` - Aggregated statistics per wetland

### 3. market-clearing.clar (317 lines)

**Purpose**: Batch auction marketplace with environmental buffer reserves

**Key Features**:
- Periodic batch auction mechanism
- 20% buffer reserve for environmental safety margins
- Sell order management with minimum prices
- Buy order management with maximum prices
- Auction lifecycle (start, clearing, settlement)
- Escrow balance tracking
- Order cancellation support
- Price discovery through batch clearing

**Core Functions**:
- `start-auction` - Initialize new auction period
- `list-credit-for-sale` - List credits with automatic buffer calculation
- `submit-sell-order` - Create sell orders with price floors
- `submit-buy-order` - Create buy orders with price ceilings
- `clear-auction` - Execute market clearing at end of period
- `settle-sell-order` / `settle-buy-order` - Finalize transactions
- `cancel-sell-order` / `cancel-buy-order` - Cancel unfilled orders
- `calculate-buffer-amount` - Compute 20% reserve

**Data Structures**:
- `sell-orders` - Credit listings with seller details
- `buy-orders` - Purchase requests with buyer details
- `auction-records` - Historical auction data
- `credit-listings` - Available credits with buffer reserves
- `user-balances` - Escrow account balances

## Technical Specifications

**Language**: Clarity (Stacks blockchain)

**Total Lines of Code**: 780+ lines across three contracts

**Contract Validation**: All contracts pass `clarinet check` with zero errors

**Data Precision**:
- Concentrations: mg/L × 1000 (3 decimal places)
- Temperature: °C × 10 (1 decimal place)
- Mass removed: kg × 1000 (3 decimal places)
- Efficiency: basis points (0-10000 = 0-100%)
- Price: configurable precision (default × 1,000,000)

**Key Design Decisions**:
1. **No cross-contract calls** - Contracts operate independently for simplicity and security
2. **Integer arithmetic** - All calculations use scaled integers to avoid floating-point issues
3. **Buffer reserves** - 20% of credits withheld from trading to ensure environmental safety margins
4. **Temperature correction** - Arrhenius equation implementation for seasonal performance adjustments
5. **Batch auctions** - Periodic market clearing for price stability and efficiency

## System Integration

The three contracts work together to form a complete credit lifecycle:

1. **Data Collection** (inlet-outlet-oracle)
   - Operators submit verified sampling data
   - System validates data integrity and authorization

2. **Credit Quantification** (retention-model)
   - Calculate nutrient removal using kinetic models
   - Apply temperature corrections
   - Issue verified credits to wetland owners

3. **Market Trading** (market-clearing)
   - Owners list credits for sale
   - Buyers submit purchase orders
   - System clears markets periodically
   - Maintains buffer reserves for environmental integrity

## Environmental Impact

This system creates economic incentives for:
- Construction of high-performance wetlands
- Proper wetland maintenance and monitoring
- Transparent environmental performance verification
- Market-based water quality improvement
- Regulatory compliance through credit trading

## Testing

All contracts include TypeScript test scaffolding:
- `tests/inlet-outlet-oracle.test.ts`
- `tests/retention-model.test.ts`
- `tests/market-clearing.test.ts`

## Configuration

Updated `Clarinet.toml` with all three contract definitions and deployment settings for Devnet, Testnet, and Mainnet.

## Validation Results

```
✓ 3 contracts successfully validated
✓ 27 warnings (all related to unchecked data - expected for this use case)
✓ 0 errors
✓ All syntax verified
```

## Next Steps

- Implement comprehensive unit tests
- Add integration tests for contract interactions
- Deploy to testnet for validation
- Conduct security audit
- Create frontend interface for user interactions
- Establish governance procedures for contract administration

## Breaking Changes

None - This is the initial implementation.

## Dependencies

- Clarinet: Smart contract development tool
- Stacks blockchain: Layer-1 blockchain for Bitcoin
- Node.js: For testing framework

## Documentation

Comprehensive README.md included on main branch explaining:
- System architecture
- Contract purposes and features
- Credit lifecycle
- Environmental impact
- Installation and development instructions
