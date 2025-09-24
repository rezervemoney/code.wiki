# IStakingDistributionLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/131a0ff7370a5f6e635f4ba5f14406a25c5684d9/contracts/interfaces/IStakingDistributionLogic.sol)


## Functions
### allocate


```solidity
function allocate(uint256 yield, uint256 totalSupply, uint256 stakedSupply, uint256 floorPrice)
    external
    pure
    returns (uint256 toStakers, uint256 toOps, uint256 newFloorPrice);
```

