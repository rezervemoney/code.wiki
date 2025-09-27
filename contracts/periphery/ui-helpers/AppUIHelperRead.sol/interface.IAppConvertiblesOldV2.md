# IAppConvertiblesOldV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/c8e79556eadf424a9901b9536c3f5d12c78856a5/contracts/periphery/ui-helpers/AppUIHelperRead.sol)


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

