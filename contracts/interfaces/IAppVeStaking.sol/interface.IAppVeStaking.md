# IAppVeStaking
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/interfaces/IAppVeStaking.sol)

Interface for the AppVeStaking contract that manages vote-escrowed RZR token staking

Implements a ve-tokenomics model where users lock RZR tokens for voting power

Each staking position is represented as an ERC721 NFT that can be transferred, split, or merged


## Functions
### initialize

Initializes the contract (upgradeable pattern)


```solidity
function initialize(address _rzr, address _tokenFactory, address _authority) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzr`|`address`|The address of the RZR token contract|
|`_tokenFactory`|`address`|The address of the PermissionedERC20Factory for creating voting power tokens|
|`_authority`|`address`|The address of the AppAuthority contract|


### rzr

Returns the RZR token contract


```solidity
function rzr() external view returns (IERC20);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IERC20`|The IERC20 interface for the RZR token|


### votingPowerToken

Returns the voting power token contract

This token tracks voting power and is non-transferable except through position transfers


```solidity
function votingPowerToken() external view returns (IPermissionedERC20);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IPermissionedERC20`|The IPermissionedERC20 interface for the voting power token|


### lastId

Returns the ID of the last created position


```solidity
function lastId() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The most recent position ID|


### totalLocked

Returns the total amount of RZR tokens locked across all positions


```solidity
function totalLocked() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The total locked RZR amount|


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


### blacklisted

Checks if a position is blacklisted


```solidity
function blacklisted(uint256 tokenId) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the position is blacklisted, false otherwise|


### lock

Creates a new lock position by staking RZR tokens

Mints an NFT representing the lock position to the receiver

Voting power is calculated as: amount * duration / MAX_LOCK_DURATION


```solidity
function lock(uint256 amount, uint256 duration, address receiver) external;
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

Burns the position NFT and voting power tokens


```solidity
function unlock(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to unlock|


### increaseLockDuration

Increases the duration of an existing lock

Increases voting power proportionally to the duration increase

The new total duration cannot exceed MAX_LOCK_DURATION


```solidity
function increaseLockDuration(uint256 tokenId, uint256 duration) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to extend|
|`duration`|`uint256`|The additional duration to add (in seconds)|


### increaseLockAmount

Increases the amount of tokens locked in an existing position

Anyone can call this to increase any position's locked amount

Increases voting power proportionally to the amount increase

Voting power is minted to the position owner, not the caller


```solidity
function increaseLockAmount(uint256 tokenId, uint256 amount) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to increase|
|`amount`|`uint256`|The additional amount of RZR tokens to lock|


### split

Splits a lock position into two separate positions

The original position is reduced and a new position is created

Voting power is transferred proportionally from owner to recipient


```solidity
function split(uint256 tokenId, uint256 percentageE18, address to) external;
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

Takes the maximum duration and latest start date of the two positions

Caller must own or be approved for both positions


```solidity
function merge(uint256 tokenId1, uint256 tokenId2) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId1`|`uint256`|The ID of the position that will receive the merge|
|`tokenId2`|`uint256`|The ID of the position to merge in (will be burned)|


### blacklist

Blacklists a staking position, preventing most operations

Only callable by guardian or governor

Blacklisted positions cannot be unlocked, transferred, or have duration increased

However, they can still have their locked amount increased


```solidity
function blacklist(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to blacklist|


### votingPower

Calculates voting power for a given amount and duration

Formula: votingPower = amount * duration / MAX_LOCK_DURATION

Maximum voting power (1:1 with amount) is achieved at MAX_LOCK_DURATION


```solidity
function votingPower(uint256 amount, uint256 duration) external view returns (uint256);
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
function votingPowerOfLock(Lock memory lock) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`lock`|`Lock`|The Lock struct to calculate voting power for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The calculated voting power|


### MAX_LOCK_DURATION

Returns the maximum allowed lock duration


```solidity
function MAX_LOCK_DURATION() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum lock duration in seconds (6 months)|


## Events
### Locked
Emitted when a user locks RZR tokens


```solidity
event Locked(address indexed user, address indexed receiver, uint256 amount, uint256 duration);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address that initiated the lock|
|`receiver`|`address`|The address that receives the staking position NFT|
|`amount`|`uint256`|The amount of RZR tokens locked|
|`duration`|`uint256`|The duration of the lock in seconds|

### Unlocked
Emitted when a user unlocks their staking position


```solidity
event Unlocked(address indexed user, uint256 tokenId, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address that unlocked the position|
|`tokenId`|`uint256`|The ID of the position being unlocked|
|`amount`|`uint256`|The amount of RZR tokens returned|

### LockDurationIncreased
Emitted when a lock's duration is increased


```solidity
event LockDurationIncreased(address indexed user, uint256 tokenId, uint256 duration);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address that increased the duration|
|`tokenId`|`uint256`|The ID of the position|
|`duration`|`uint256`|The new total duration of the lock|

### LockAmountIncreased
Emitted when additional tokens are locked into an existing position


```solidity
event LockAmountIncreased(address indexed user, uint256 tokenId, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address that increased the lock amount|
|`tokenId`|`uint256`|The ID of the position|
|`amount`|`uint256`|The additional amount of tokens locked|

### PositionTransferred
Emitted when a staking position NFT is transferred


```solidity
event PositionTransferred(address indexed from, address indexed to, uint256 tokenId, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address transferring the position|
|`to`|`address`|The address receiving the position|
|`tokenId`|`uint256`|The ID of the position being transferred|
|`amount`|`uint256`|The voting power being transferred with the position|

### PositionBlacklisted
Emitted when a staking position is blacklisted by governance


```solidity
event PositionBlacklisted(uint256 tokenId);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position being blacklisted|

### Split
Emitted when a staking position is split into two positions


```solidity
event Split(
    uint256 tokenId,
    uint256 newTokenId,
    address indexed owner,
    address indexed to,
    uint256 amount,
    uint256 votingPower
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The original position ID|
|`newTokenId`|`uint256`|The new position ID created from the split|
|`owner`|`address`|The owner of the original position|
|`to`|`address`|The recipient of the new split position|
|`amount`|`uint256`|The amount of tokens in the new position|
|`votingPower`|`uint256`|The voting power allocated to the new position|

### Merged
Emitted when two staking positions are merged into one


```solidity
event Merged(uint256 tokenId1, uint256 tokenId2, uint256 amount, uint256 votingPower);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId1`|`uint256`|The ID of the position that receives the merge|
|`tokenId2`|`uint256`|The ID of the position being merged (will be burned)|
|`amount`|`uint256`|The total amount after merge|
|`votingPower`|`uint256`|The total voting power after merge|

## Structs
### Lock
Represents an individual ve staking lock position

Each lock is represented as an ERC721 token


```solidity
struct Lock {
    /// @notice Amount of RZR tokens locked in this position
    uint256 amount;
    /// @notice Duration of the lock in seconds
    uint256 duration;
    /// @notice Current voting power of this position (amount * duration / MAX_LOCK_DURATION)
    uint256 votingPower;
    /// @notice Timestamp when the lock was created
    uint256 lockStartDate;
}
```

