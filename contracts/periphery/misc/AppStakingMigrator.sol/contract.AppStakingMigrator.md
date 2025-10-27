# AppStakingMigrator
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/periphery/misc/AppStakingMigrator.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### staking

```solidity
IAppStakingMigrator public immutable staking
```


### migrated

```solidity
mapping(uint256 => bool) public migrated
```


## Functions
### constructor


```solidity
constructor(address _staking, address _authority) ;
```

### migratePositions


```solidity
function migratePositions(Migration[] memory migrations) external onlyExecutor;
```

### _migratePosition


```solidity
function _migratePosition(address to, uint256 tokenId, IAppStaking.Position memory position) internal;
```

## Structs
### Migration

```solidity
struct Migration {
    address to;
    uint256 tokenId;
    IAppStaking.Position position;
}
```

