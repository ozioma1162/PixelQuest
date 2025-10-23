# PixelQuest - In-Game Asset Management System

A comprehensive blockchain-based smart contract for managing in-game assets, marketplace trading, questing systems, and player progression built on the Stacks blockchain using Clarity.

## Overview

PixelQuest provides a complete economy system for blockchain games, featuring gems (premium currency), gold (standard currency), a player marketplace, quest mechanics, achievement tracking, and reputation systems.

## Features

### 💎 Dual Currency System
- **Gems**: Premium in-game currency with circulation controls
- **Gold**: Standard currency earned through gameplay
- Configurable conversion rates between gems and gold

### 🏪 Marketplace
- Player-to-player gem trading
- Customizable listing prices
- Platform fee system (5% default)
- Anti-self-trading protection

### ⚔️ Quest System
- Lock gems to start quests
- Earn gold rewards based on quest duration
- Configurable quest multipliers
- Block-height based time tracking

### 🔒 Asset Locking
- Time-locked gem staking
- Unlock after specified block height
- Prevents premature withdrawals

### 🏆 Achievements & Progression
- Achievement system with bonus rewards
- Player leveling through trading
- Reputation system based on trades and gifts
- Trade history tracking

### 🎁 Social Features
- Bulk gem transfers (up to 10 recipients)
- Peer-to-peer trading with reputation tracking
- Gift system with reputation bonuses
- Trade volume tracking

## Contract Constants

### Error Codes
```clarity
u100 - access-denied (unauthorized access)
u101 - asset-unavailable (insufficient balance)
u102 - transaction-failed (general transaction error)
u103 - invalid-price (price must be > 0)
u104 - invalid-amount (amount must be > 0)
u105 - fee-error (fee rate exceeds limits)
u106 - conversion-failed (insufficient gold reserves)
u107 - same-player (cannot trade with self)
u108 - storage-full (max circulation exceeded)
u109 - limit-exceeded (new limit below current supply)
u110 - quest-active (gems still locked)
u111 - achievement-missing (achievement not found)
u112 - achievement-exists (already granted)
u113 - reward-failed (insufficient reward pool)
```

## Key Functions

### Player Functions

#### `list-gems (quantity uint) (price uint)`
List gems for sale on the marketplace.
- **Parameters**: quantity of gems, price per gem in gold
- **Returns**: `(ok true)` on success

#### `unlist-gems (quantity uint)`
Remove gems from marketplace listings.

#### `purchase-gems (seller principal) (quantity uint)`
Buy gems from another player's listing.
- Deducts total cost + platform fee from buyer
- Transfers gems to buyer
- Pays seller and platform fee to game master

#### `convert-to-gold (quantity uint)`
Convert gems to gold at the current exchange rate (90% default).

#### `start-quest (quantity uint)`
Lock gems to begin a quest.
- Gems are removed from available balance
- Quest start time recorded

#### `complete-quest (quantity uint)`
Complete a quest and claim rewards.
- Returns locked gems
- Awards gold based on quest duration
- Reward formula: `(quantity × multiplier × blocks) / 10000`

#### `lock-gems (quantity uint) (blocks uint)`
Lock gems for a specified number of blocks.

#### `unlock-gems ()`
Retrieve locked gems after unlock time has passed.

#### `transfer-gems (recipients list)`
Transfer gems to multiple recipients (max 10).
- Format: `{player: principal, quantity: uint}`

#### `trade-with-player (recipient principal) (gems-offered uint) (gold-requested uint)` **[NEW]**
Direct peer-to-peer trade of gems for gold.
- Updates trade history for both parties
- Increases reputation for both traders
- No platform fees

#### `gift-gems (recipient principal) (quantity uint) (message string-utf8)`  **[NEW]**
Gift gems to another player.
- Increases sender's reputation by 2 points
- Includes optional message (max 100 characters)
- Great for community building

### Game Master Functions

#### `update-gem-value (value uint)`
Set the base value of gems in gold.

#### `update-platform-fee (rate uint)`
Set marketplace fee percentage (0-100).

#### `update-exchange-rate (rate uint)`
Set gem-to-gold conversion rate (0-100%).

#### `update-circulation-limit (limit uint)`
Set maximum gem supply cap.

#### `grant-achievement (player principal)`
Award achievement to player.
- Grants 100 level points
- Awards achievement bonus gold (50 default)
- Can only be granted once per player

#### `set-max-storage (capacity uint)`
Set maximum storage capacity per player.

#### `set-quest-multiplier (multiplier uint)`
Adjust quest reward multiplier (0-100).

#### `set-achievement-bonus (bonus uint)`
Set gold reward for achievements.

#### `distribute-gems (recipients list)` **[NEW]**
Bulk distribute gems to multiple players (max 20).
- Game master only
- Format: `{player: principal, amount: uint}`
- Useful for events, rewards, or airdrops

### Read-Only Functions

- `get-gem-value()` - Current gem value
- `get-platform-fee()` - Current platform fee rate
- `get-exchange-rate()` - Current conversion rate
- `get-player-gems (player)` - Player's gem balance
- `get-player-gold (player)` - Player's gold balance
- `get-listing (seller)` - Marketplace listing details
- `get-max-storage()` - Maximum storage capacity
- `get-total-gems()` - Total gems in circulation
- `get-max-circulation()` - Maximum allowed circulation
- `get-quest-status (player)` - Active quest information
- `get-locked-gems (player)` - Locked gem information
- `get-player-level (player)` - Player's level
- `has-achievement (player)` - Achievement status
- `get-trade-history (player)` - Trading statistics **[NEW]**
- `get-player-reputation (player)` - Reputation score **[NEW]**

## Default Configuration

```clarity
gem-value: 100 gold
player-max-storage: 10,000 gems
platform-fee: 5%
exchange-rate: 90% (10% conversion fee)
max-circulation: 1,000,000 gems
quest-multiplier: 10
achievement-bonus: 50 gold
```

## Usage Examples

### Listing Gems for Sale
```clarity
(contract-call? .pixelquest list-gems u100 u150)
;; Lists 100 gems at 150 gold each
```

### Purchasing from Marketplace
```clarity
(contract-call? .pixelquest purchase-gems 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 u50)
;; Buys 50 gems from the specified seller
```

### Starting a Quest
```clarity
(contract-call? .pixelquest start-quest u500)
;; Locks 500 gems for questing
```

### Completing a Quest
```clarity
(contract-call? .pixelquest complete-quest u500)
;; Completes quest, returns gems + gold reward
```

### Trading with Another Player
```clarity
(contract-call? .pixelquest trade-with-player 'SP2J6ZY... u100 u8000)
;; Trades 100 gems for 8000 gold directly
```

### Gifting Gems
```clarity
(contract-call? .pixelquest gift-gems 'SP2J6ZY... u50 u"Thanks for the help!")
;; Gifts 50 gems with a message
```

## Security Features

- **Access Control**: Game master functions restricted to contract deployer
- **Balance Checks**: All transfers verify sufficient balance
- **Self-Trading Prevention**: Cannot trade with yourself
- **Circulation Limits**: Maximum supply enforcement
- **Time Locks**: Block-height based unlocking mechanism
- **Overflow Protection**: Safe arithmetic operations

## Economy Design

The contract implements a controlled economy with:
- **Deflationary Mechanism**: Conversion from gems to gold reduces gem supply
- **Platform Revenue**: 5% fee on all marketplace transactions
- **Quest Incentives**: Time-based rewards encourage engagement
- **Reputation System**: Rewards social behavior and trading activity
- **Achievement System**: Recognition for player accomplishments

## Integration Guide

### For Game Developers

1. **Deploy Contract**: Deploy to Stacks blockchain
2. **Initialize Economy**: Set appropriate gem values and fees
3. **Fund Reserve**: Load game-master account with gold for conversions
4. **Implement UI**: Connect contract functions to game interface
5. **Monitor Supply**: Track circulation and adjust parameters

### For Players

1. **Acquire Gems**: Receive from game master or purchase from marketplace
2. **Participate in Economy**: Trade, quest, or convert to gold
3. **Build Reputation**: Trade and gift to increase standing
4. **Complete Achievements**: Earn bonuses and level up
5. **Manage Assets**: Use locking mechanisms for security

## Development & Testing

### Prerequisites
- Clarity CLI tools
- Stacks blockchain node (testnet or mainnet)
- Wallet with STX for deployment

### Testing Checklist
- [ ] Deploy contract successfully
- [ ] Test all player functions
- [ ] Verify game master controls
- [ ] Test edge cases (zero amounts, insufficient balance)
- [ ] Verify circulation limits
- [ ] Test marketplace flows
- [ ] Validate quest reward calculations
- [ ] Test reputation system
- [ ] Verify achievement system

## Roadmap

Future enhancements could include:
- NFT integration for unique items
- Guild/clan systems
- Auction mechanisms
- Seasonal events
- Leaderboards
- Staking rewards
- Cross-game asset portability
