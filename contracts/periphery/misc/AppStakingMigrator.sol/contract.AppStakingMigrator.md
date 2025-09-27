# AppStakingMigrator
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/123d9edc74e54b129d4674d3a8a7221887c618e6/contracts/periphery/misc/AppStakingMigrator.sol)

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

