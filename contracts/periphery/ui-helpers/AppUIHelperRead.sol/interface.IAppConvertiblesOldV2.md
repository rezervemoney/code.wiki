# IAppConvertiblesOldV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/periphery/ui-helpers/AppUIHelperRead.sol)


## Functions
### positions


```solidity
function positions(uint256 tokenId) external view returns (Position memory);
```

## Structs
### Position

```solidity
struct Position {
    uint256 amountStaked;
    uint256 amountConvertible;
    uint256 fixedInterestRate;
    uint256 fixedInterestClaimed;
    uint256 lockDuration;
    uint256 lockStartTime;
    uint256 priceConversion;
    uint256 priceEntry;
}
```

