# IStakingDistributionLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/c8e79556eadf424a9901b9536c3f5d12c78856a5/contracts/interfaces/IStakingDistributionLogic.sol)


## Functions
### allocate


```solidity
function allocate(uint256 yield, uint256 totalSupply, uint256 stakedSupply, uint256 floorPrice)
    external
    pure
    returns (uint256 toStakers, uint256 toOps, uint256 newFloorPrice);
```

