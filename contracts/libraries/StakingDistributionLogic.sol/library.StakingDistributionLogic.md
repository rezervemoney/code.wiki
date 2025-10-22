# StakingDistributionLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/libraries/StakingDistributionLogic.sol)

Library‐style contract that, given one epoch's inputs, returns:
- how many RZR tokens to mint to stakers
- how much of the inflow (in USD-units) goes to the oracle floor
- how much goes to the ops wallet
- the bumped floor price (if the 5 % surplus rule is met)

All dollar values use 18-decimals fixed-point (1e18 == 1 USD).
The caller must pass in `supply` (current circulating RZR) so the
function can test whether the floor should ratchet.
Inputs
──────
• yieldTokens   – fresh tokens created by the rebase engine this epoch
• totalSupply   – circulating supply *before* mint
• stakedSupply  – amount of RZR already locked in the staking vault
Outputs
───────
• toStakers     – tokens that go to the staking contract
• toOps         – tokens that go to the DAO operations wallet (10 %)
• toBurner      – tokens that go to the burner contract


## State Variables
### ONE

```solidity
uint256 private constant ONE = 1e18
```


## Functions
### allocate


```solidity
function allocate(
    uint256 yield,
    uint256 totalSupply,
    uint256 stakedSupply,
    uint256 targetOpsPct, // ideally 10%
    uint256 minFloorPct, // minimum to the floor price ideally 15%
    uint256 maxFloorPct, // maximum to the floor price ideally 50%
    uint256 floorSlope // ideally 50%
) public pure returns (uint256 toStakers, uint256 toOps, uint256 toBurner);
```

