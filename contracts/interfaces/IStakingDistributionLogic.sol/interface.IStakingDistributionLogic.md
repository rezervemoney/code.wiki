# IStakingDistributionLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6a50abec469c49acc350533f6f8f6f9dc75df4cb/contracts/interfaces/IStakingDistributionLogic.sol)


## Functions
### allocate


```solidity
function allocate(uint256 yield, uint256 totalSupply, uint256 stakedSupply, uint256 floorPrice)
    external
    pure
    returns (uint256 toStakers, uint256 toOps, uint256 newFloorPrice);
```

