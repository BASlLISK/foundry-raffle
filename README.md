# Raffle (Chainlink VRF v2.5 + Foundry)

A minimal raffle contract that selects a random winner using Chainlink VRF v2.5. Includes Foundry scripts for deployment, VRF subscription management, and a full test suite using mocks.

---

## Features

* Uses Chainlink VRF v2.5 for verifiable randomness
* Automated draws using `checkUpkeep` and `performUpkeep`
* Supports local (Anvil) and Sepolia networks
* Deployment scripts handle VRF subscription creation, funding, and consumer setup
* Comprehensive test coverage with Foundry and VRF mocks

---

## Project Layout

```
src/
  Raffle.sol
script/
  DeployRaffle.s.sol
  HelperConfig.s.sol
  Interactions.s.sol
test/
  Raffle.t.sol
  mocks/LinkToken.sol
```

---

## Prerequisites

* [Foundry](https://book.getfoundry.sh/)
* Node.js (for `@chainlink/contracts`)
* RPC URL for target network (Sepolia or local)
* Funded deployer key for live networks

---

## Installation

```bash
git clone <repo-url>
cd <repo-folder>
forge install foundry-rs/forge-std --no-commit
forge install Cyfrin/foundry-devops --no-commit
npm i -D @chainlink/contracts
```

Add this to `remappings.txt`:

```
@chainlink/=node_modules/@chainlink/
```

---

## Environment Setup

Create a `.env` file:

```ini
SEPOLIA_RPC_URL=...
PRIVATE_KEY=0xYOUR_PRIVATE_KEY
```

---

## How It Works

1. Players enter using `enterRaffle()` by sending ETH >= entrance fee.
2. When conditions are met (`checkUpkeep` returns true), `performUpkeep()` requests a random number from Chainlink VRF.
3. `fulfillRandomWords()` selects a random winner, resets the raffle, and sends the balance to the winner.

Payment type for VRF requests is defined in:

```solidity
VRFV2PlusClient.ExtraArgsV1({ nativePayment: false })
```

---

## Configuration

`HelperConfig.s.sol` defines parameters for different networks:

* Sepolia uses live Chainlink VRF details.
* Anvil deploys mocks (`VRFCoordinatorV2_5Mock`, `LinkToken`) and creates a subscription locally.

---

## Deployment

### Local (Anvil)

```bash
anvil
export RPC_URL=http://127.0.0.1:8545
export PK=0x<private_key>
forge script script/DeployRaffle.s.sol:DeployRaffle \
  --rpc-url $RPC_URL --private-key $PK --broadcast -v
forge test -vvv
```

### Sepolia

```bash
export RPC_URL=$SEPOLIA_RPC_URL
export PK=$PRIVATE_KEY
forge script script/DeployRaffle.s.sol:DeployRaffle \
  --rpc-url $RPC_URL --private-key $PK --broadcast -v
```

If `subscriptionId == 0`, the deployment script will:

* Create a subscription
* Fund it
* Add the Raffle contract as a consumer

Alternatively, run each step manually:

```bash
forge script script/Interactions.s.sol:CreateSubscription --rpc-url $RPC_URL --private-key $PK --broadcast -v
forge script script/Interactions.s.sol:FundSubscription --rpc-url $RPC_URL --private-key $PK --broadcast -v
forge script script/Interactions.s.sol:AddConsumer --rpc-url $RPC_URL --private-key $PK --broadcast -v
```

---

## Testing

Run all tests:

```bash
forge test -vvv
```

Tests include:

* Raffle starts in `OPEN` state
* Reverts on insufficient ETH
* Records players and emits events
* Prevents entries while calculating
* Validates upkeep logic
* Verifies VRF fulfillment only after request
* End-to-end flow of winner selection and payout

---

## Useful Commands

```bash
forge build
forge fmt
forge test --gas-report
forge script script/DeployRaffle.s.sol:DeployRaffle --rpc-url $RPC_URL -v
forge script script/DeployRaffle.s.sol:DeployRaffle --rpc-url $RPC_URL --private-key $PK --broadcast -v
```

---

## Events

* `RaffleEntered(address indexed player)`
* `RequestedRaffleWinner(uint256 indexed requestId)`
* `WinnerPicked(address indexed winner)`

---

## Troubleshooting

**UpkeepNotNeeded Revert**
Ensure:

* Interval has elapsed
* Raffle is open
* Players exist
* Contract holds ETH

**VRF Not Fulfilling**
Check:

* Subscription is active and funded
* Raffle is a consumer
* Callback gas limit and keyHash are valid

**Wrong Deployer Address**
Confirm `HelperConfig.account` matches your deployer key.

**Import Errors**
Ensure `@chainlink/contracts` is installed and remapping is set correctly.

---

## Security Notes

* Contract balance is paid out entirely to the winner.
* No access control; extend carefully for admin features.
* Randomness modulo is safe for fair winner selection.
* Use time-based intervals for general automation, not strict timing.

---

## License

MIT

---

## Credits

* Chainlink VRF v2.5
* Foundry / forge-std
* Cyfrin foundry-devops

---

## Public API

```solidity
function enterRaffle() external payable;
function checkUpkeep(bytes calldata) external view returns (bool, bytes memory);
function performUpkeep(bytes calldata) external;
function getEntranceFee() external view returns (uint256);
function getInterval() external view returns (uint256);
function getRaffleState() external view returns (RaffleState);
function getPlayer(uint256 index) external view returns (address);
function getTimeStamp() external view returns (uint256);
function getRecentWinner() external view returns (address);
```

---

## Customization

* Switch payment mode by changing `nativePayment` in `performUpkeep`.
* Adjust `interval` in `HelperConfig`.
* Consider adding access controls or pausable features.
* Index emitted events for frontend integration.
