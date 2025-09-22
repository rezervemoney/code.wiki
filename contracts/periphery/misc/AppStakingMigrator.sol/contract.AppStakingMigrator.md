# AppStakingMigrator
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/1cbbc1b64213a7ea193e5aaf17015a1495bd8a60/contracts/periphery/misc/AppStakingMigrator.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### staking

```solidity
IAppStakingMigrator public immutable staking;
```


### migrated

```solidity
mapping(uint256 => bool) public migrated;
```


## Functions
### constructor


```solidity
constructor(address _staking, address _authority);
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

