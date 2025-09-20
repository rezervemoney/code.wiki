# IStakingDistributionLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/0758c446b747c612d115965fe37010bc8da9208e/contracts/interfaces/IStakingDistributionLogic.sol)


## Functions
### allocate


```solidity
function allocate(uint256 yield, uint256 totalSupply, uint256 stakedSupply, uint256 floorPrice)
    external
    pure
    returns (uint256 toStakers, uint256 toOps, uint256 newFloorPrice);
```

