# AppVeStaking
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/core/AppVeStaking.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ERC721EnumerableUpgradeable, ReentrancyGuardUpgradeable

Implementation of the ve staking system that allows users to stake RZR tokens and earn rewards

*This contract handles ve staking positions as NFTs, with reward distribution*


## State Variables
### EPOCH_DURATION

```solidity
uint256 public immutable EPOCH_DURATION = 23.5 hours;
```


### MAX_LOCK_DURATION

```solidity
uint256 public immutable MAX_LOCK_DURATION = 6 * 30 days;
```


### rzr

```solidity
IERC20 public rzr;
```


### votingPowerToken

```solidity
IPermissionedERC20 public votingPowerToken;
```


### lastId

```solidity
uint256 public lastId;
```


### totalLocked

```solidity
uint256 public totalLocked;
```


### locks

```solidity
mapping(uint256 tokenId => Lock lock) public locks;
```


### blacklisted

```solidity
mapping(uint256 tokenId => bool blacklisted) public blacklisted;
```


## Functions
### initialize


```solidity
function initialize(address _rzr, address _tokenFactory, address _authority) public reinitializer(1);
```

### onlyOwnerOrAuthorized


```solidity
modifier onlyOwnerOrAuthorized(uint256 tokenId);
```

### lock


```solidity
function lock(uint256 amount, uint256 duration, address receiver) external nonReentrant;
```

### unlock


```solidity
function unlock(uint256 tokenId) external nonReentrant onlyOwnerOrAuthorized(tokenId);
```

### increaseLockDuration


```solidity
function increaseLockDuration(uint256 tokenId, uint256 duration) external nonReentrant onlyOwnerOrAuthorized(tokenId);
```

### increaseLockAmount


```solidity
function increaseLockAmount(uint256 tokenId, uint256 amount) external nonReentrant;
```

### blacklist


```solidity
function blacklist(uint256 tokenId) external onlyGuardianOrGovernor;
```

### votingPower


```solidity
function votingPower(uint256 amount, uint256 duration) public pure returns (uint256);
```

### votingPowerOfLock


```solidity
function votingPowerOfLock(Lock memory lock) public pure returns (uint256);
```

### _onlyOwnerOrAuthorized


```solidity
function _onlyOwnerOrAuthorized(uint256 tokenId) internal view;
```

### _onlyNotBlacklisted


```solidity
function _onlyNotBlacklisted(uint256 tokenId) internal view;
```

### _update


```solidity
function _update(address to, uint256 tokenId, address auth) internal override returns (address from);
```

## Events
### Locked

```solidity
event Locked(address indexed user, address indexed receiver, uint256 amount, uint256 duration);
```

### Unlocked

```solidity
event Unlocked(address indexed user, uint256 tokenId, uint256 amount);
```

### LockDurationIncreased

```solidity
event LockDurationIncreased(address indexed user, uint256 tokenId, uint256 duration);
```

### LockAmountIncreased

```solidity
event LockAmountIncreased(address indexed user, uint256 tokenId, uint256 amount);
```

### PositionTransferred

```solidity
event PositionTransferred(address indexed from, address indexed to, uint256 tokenId, uint256 amount);
```

### PositionBlacklisted

```solidity
event PositionBlacklisted(uint256 tokenId);
```

## Structs
### Lock

```solidity
struct Lock {
    uint256 amount;
    uint256 duration;
    uint256 votingPower;
    uint256 lockStartDate;
    uint256 lockEndDate;
}
```

