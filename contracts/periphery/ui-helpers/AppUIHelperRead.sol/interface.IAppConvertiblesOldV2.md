# IAppConvertiblesOldV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/123d9edc74e54b129d4674d3a8a7221887c618e6/contracts/periphery/ui-helpers/AppUIHelperRead.sol)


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

