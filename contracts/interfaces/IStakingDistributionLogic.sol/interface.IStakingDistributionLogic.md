# IStakingDistributionLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/cac7761632a5a4a7b289018ad5e780223dcd70fa/contracts/interfaces/IStakingDistributionLogic.sol)


## Functions
### allocate


```solidity
function allocate(uint256 yield, uint256 totalSupply, uint256 stakedSupply, uint256 floorPrice)
    external
    pure
    returns (uint256 toStakers, uint256 toOps, uint256 newFloorPrice);
```

