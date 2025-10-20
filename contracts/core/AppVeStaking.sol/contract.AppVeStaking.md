# AppVeStaking
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/core/AppVeStaking.sol)

**Inherits:**
[IAppVeStaking](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppVeStaking.sol/interface.IAppVeStaking.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ERC721EnumerableUpgradeable, ReentrancyGuardUpgradeable

Implementation of the ve staking system that allows users to stake RZR tokens and earn rewards

This contract handles ve staking positions as NFTs, with reward distribution


## State Variables
### MAX_LOCK_DURATION
Returns the maximum allowed lock duration


```solidity
uint256 public immutable MAX_LOCK_DURATION = 6 * 30 days
```


### rzr
Returns the RZR token contract


```solidity
IERC20 public rzr
```


### votingPowerToken
Returns the voting power token contract

This token tracks voting power and is non-transferable except through position transfers


```solidity
IPermissionedERC20 public votingPowerToken
```


### lastId
Returns the ID of the last created position


```solidity
uint256 public lastId
```


### totalLocked
Returns the total amount of RZR tokens locked across all positions


```solidity
uint256 public totalLocked
```


### blacklisted
Checks if a position is blacklisted


```solidity
mapping(uint256 tokenId => bool blacklisted) public blacklisted
```


### _locks

```solidity
mapping(uint256 tokenId => Lock lock) private _locks
```


## Functions
### onlyOwnerOrAuthorized


```solidity
modifier onlyOwnerOrAuthorized(uint256 tokenId) ;
```

### initialize

Initializes the contract (upgradeable pattern)


```solidity
function initialize(address _rzr, address _tokenFactory, address _authority) public reinitializer(1);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzr`|`address`|The address of the RZR token contract|
|`_tokenFactory`|`address`|The address of the PermissionedERC20Factory for creating voting power tokens|
|`_authority`|`address`|The address of the AppAuthority contract|


### lock

Creates a new lock position by staking RZR tokens

Mints an NFT representing the lock position to the receiver


```solidity
function lock(uint256 amount, uint256 duration, address receiver) external nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of RZR tokens to lock|
|`duration`|`uint256`|The duration of the lock in seconds (must be <= MAX_LOCK_DURATION)|
|`receiver`|`address`|The address that will receive the lock position NFT|


### unlock

Unlocks a position and returns the staked RZR tokens

Can only be called after the lock duration has expired


```solidity
function unlock(uint256 tokenId) external nonReentrant onlyOwnerOrAuthorized(tokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to unlock|


### increaseLockDuration

Increases the duration of an existing lock

Increases voting power proportionally to the duration increase


```solidity
function increaseLockDuration(uint256 tokenId, uint256 duration)
    external
    nonReentrant
    onlyOwnerOrAuthorized(tokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to extend|
|`duration`|`uint256`|The additional duration to add (in seconds)|


### increaseLockAmount

Increases the amount of tokens locked in an existing position

Anyone can call this to increase any position's locked amount


```solidity
function increaseLockAmount(uint256 tokenId, uint256 amount) external nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to increase|
|`amount`|`uint256`|The additional amount of RZR tokens to lock|


### split

Splits a lock position into two separate positions

The original position is reduced and a new position is created


```solidity
function split(uint256 tokenId, uint256 percentageE18, address to)
    external
    nonReentrant
    onlyOwnerOrAuthorized(tokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to split|
|`percentageE18`|`uint256`|The percentage to split off (in 18 decimals, where 1e18 = 100%)|
|`to`|`address`|The address that will receive the new split position|


### merge

Merges two lock positions owned by the same user into one

The second position is burned and its amounts are added to the first


```solidity
function merge(uint256 tokenId1, uint256 tokenId2) external nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId1`|`uint256`|The ID of the position that will receive the merge|
|`tokenId2`|`uint256`|The ID of the position to merge in (will be burned)|


### blacklist

Blacklists a staking position, preventing most operations

Only callable by guardian or governor


```solidity
function blacklist(uint256 tokenId) external onlyGuardianOrGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to blacklist|


### votingPower

Calculates voting power for a given amount and duration

Formula: votingPower = amount * duration / MAX_LOCK_DURATION


```solidity
function votingPower(uint256 amount, uint256 duration) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of RZR tokens|
|`duration`|`uint256`|The lock duration in seconds|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The calculated voting power|


### votingPowerOfLock

Calculates voting power for a given lock


```solidity
function votingPowerOfLock(Lock memory lock) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`lock`|`Lock`|The Lock struct to calculate voting power for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The calculated voting power|


### locks

Retrieves the lock data for a specific position


```solidity
function locks(uint256 tokenId) external view returns (Lock memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to query|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Lock`|The Lock struct containing all position details|


### _onlyOwnerOrAuthorized


```solidity
function _onlyOwnerOrAuthorized(uint256 tokenId) internal view;
```

### _onlyNotBlacklisted


```solidity
function _onlyNotBlacklisted(uint256 tokenId) internal view;
```

### _checkPercentage


```solidity
function _checkPercentage(uint256 percentageE18) internal pure;
```

### _validAndActiveLock


```solidity
function _validAndActiveLock(uint256 tokenId) internal view;
```

### _update


```solidity
function _update(address to, uint256 tokenId, address auth) internal override returns (address from);
```

