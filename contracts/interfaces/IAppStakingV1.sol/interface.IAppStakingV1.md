# IAppStakingV1
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7ca82c12d6bab65a3aba9cc5a63c734b02bc25b9/contracts/interfaces/IAppStakingV1.sol)

**Inherits:**
IERC721Enumerable


## Functions
### lastId


```solidity
function lastId() external view returns (uint256);
```

### initialize

Initializes the staking contract


```solidity
function initialize(address _appToken, address _trackingToken, address _authority, address _burner) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_appToken`|`address`|The address of the dre token|
|`_trackingToken`|`address`|The address of the tracking token|
|`_authority`|`address`|The address of the authority contract|
|`_burner`|`address`|The address of the burner contract|


### lastTimeRewardApplicable

Gets the last time rewards were applicable


```solidity
function lastTimeRewardApplicable() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The timestamp of the last reward application|


### rewardPerToken

Gets the current reward per token rate


```solidity
function rewardPerToken() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The reward per token rate|


### earned

Gets the earned rewards for a specific position


```solidity
function earned(uint256 tokenId) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of rewards earned|


### totalStaked

Gets the total amount of tokens staked


```solidity
function totalStaked() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The total amount of staked tokens|


### notifyRewardAmount

Notifies the contract of new rewards to be distributed


```solidity
function notifyRewardAmount(uint256 reward) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`reward`|`uint256`|The amount of rewards to be distributed|


### createPosition

Creates a new staking position


```solidity
function createPosition(address _user, uint256 _amount, uint256 _declaredValue, uint256 _lockEnd)
    external
    returns (uint256 tokenId, uint256 taxPaid);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The address of the user creating the position|
|`_amount`|`uint256`|The amount of tokens to stake|
|`_declaredValue`|`uint256`|The self-declared value for harberger tax|
|`_lockEnd`|`uint256`|The timestamp when the lock period ends|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the created position NFT|
|`taxPaid`|`uint256`|The amount of tax paid for the position|


### startUnstaking

Starts the unstaking process for a position


```solidity
function startUnstaking(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|


### completeUnstaking

Completes the unstaking process for a position


```solidity
function completeUnstaking(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|


### buyPosition

Buys a staking position


```solidity
function buyPosition(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT to buy|


### claimRewards

Claims rewards from a staking position


```solidity
function claimRewards(uint256 tokenId) external returns (uint256 reward);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`reward`|`uint256`|The amount of rewards claimed|


### increaseAmount

Increases the amount of tokens staked in a position


```solidity
function increaseAmount(uint256 tokenId, uint256 additionalAmount, uint256 addtionalDeclaredValue)
    external
    returns (uint256 taxPaid);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`additionalAmount`|`uint256`|The additional amount of tokens to stake|
|`addtionalDeclaredValue`|`uint256`|The additional declared value|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`taxPaid`|`uint256`|The amount of tax paid for the additional amount|


### cancelUnstaking

Cancels the unstaking process for a position


```solidity
function cancelUnstaking(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|


### positions

Gets the details of a staking position


```solidity
function positions(uint256 tokenId) external view returns (Position memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Position`|The position details|


### rewardRate

Gets the current reward rate


```solidity
function rewardRate() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current reward rate|


### rewardPerTokenStored

Gets the current reward per token rate


```solidity
function rewardPerTokenStored() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current reward per token rate|


### lastUpdateTime

Gets the last time rewards were applicable


```solidity
function lastUpdateTime() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The timestamp of the last reward application|


### periodFinish

Gets the current reward rate


```solidity
function periodFinish() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current reward rate|


### burner

Gets the address of the burner contract


```solidity
function burner() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the burner contract|


### harbergerTaxRate

Gets the harberger tax rate


```solidity
function harbergerTaxRate() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The harberger tax rate|


### withdrawCooldownPeriod

Gets the withdraw cooldown period


```solidity
function withdrawCooldownPeriod() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The withdraw cooldown period|


### rewardCooldownPeriod

Gets the reward cooldown period


```solidity
function rewardCooldownPeriod() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The reward cooldown period|


### isInBuyCooldown

Checks if a bond position is in cooldown (vesting period)


```solidity
function isInBuyCooldown(uint256 _tokenId) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the position is in cooldown, false otherwise|


### isInWithdrawCooldown

Checks if a bond position is in withdraw cooldown (vesting period)


```solidity
function isInWithdrawCooldown(uint256 _tokenId) external view returns (bool, uint256 withdrawCooldownEnd);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the position is in withdraw cooldown, false otherwise|
|`withdrawCooldownEnd`|`uint256`|The timestamp when the withdraw cooldown ends|


### buyCooldownPeriod

Gets the buy cooldown period


```solidity
function buyCooldownPeriod() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|buyCooldownPeriod The buy cooldown period|


### getBuyCooldownEnd

Gets the buy cooldown end timestamp for a position


```solidity
function getBuyCooldownEnd(uint256 _tokenId) external view returns (uint256 buyCooldownEnd);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`buyCooldownEnd`|`uint256`|The buy cooldown end timestamp|


### EPOCH_DURATION

Gets the epoch duration


```solidity
function EPOCH_DURATION() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The epoch duration|


### appToken

Gets the app token


```solidity
function appToken() external view returns (IERC20);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IERC20`|The app token|


### splitPosition

Splits a position into two positions, sending the new position to a specified address


```solidity
function splitPosition(uint256 tokenId, uint256 splitRatio, address to) external returns (uint256 newTokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to split|
|`splitRatio`|`uint256`|The ratio to split the position|
|`to`|`address`|The address to receive the new position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`newTokenId`|`uint256`|The ID of the newly created position|


### mergePositions

Merges two positions owned by the caller into a single position.


```solidity
function mergePositions(uint256 tokenId1, uint256 tokenId2) external returns (uint256 mergedTokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId1`|`uint256`|The ID of the first position NFT (this one will survive).|
|`tokenId2`|`uint256`|The ID of the second position NFT (this one will be burned).|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`mergedTokenId`|`uint256`|The ID of the resulting merged position (equals tokenId1)|


### increaseDeclaredValue

Increases only the declared (buy-out) value of a position and pays the corresponding Harberger tax.


```solidity
function increaseDeclaredValue(uint256 tokenId, uint256 additionalDeclaredValue) external returns (uint256 taxPaid);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`additionalDeclaredValue`|`uint256`|The additional declared value to add (in RZR)|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`taxPaid`|`uint256`|The amount of tax paid for the declared value increment|


## Events
### PositionCreated
Emitted when a new staking position is created


```solidity
event PositionCreated(uint256 indexed tokenId, address indexed owner, uint256 amount, uint256 declaredValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the created position NFT|
|`owner`|`address`|The address of the position owner|
|`amount`|`uint256`|The amount of RZR tokens staked|
|`declaredValue`|`uint256`|The self-declared value for harberger tax|

### PositionSold
Emitted when a staking position is sold


```solidity
event PositionSold(uint256 indexed tokenId, address indexed seller, address indexed buyer, uint256 price);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`seller`|`address`|The address of the seller|
|`buyer`|`address`|The address of the buyer|
|`price`|`uint256`|The price paid for the position|

### RewardsClaimed
Emitted when rewards are claimed from a position


```solidity
event RewardsClaimed(uint256 indexed tokenId, address indexed owner, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`owner`|`address`|The address of the position owner|
|`amount`|`uint256`|The amount of rewards claimed|

### PositionUnstaked
Emitted when tokens are unstaked from a position


```solidity
event PositionUnstaked(uint256 indexed tokenId, address indexed owner, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`owner`|`address`|The address of the position owner|
|`amount`|`uint256`|The amount of tokens unstaked|

### CooldownStarted
Emitted when a position enters cooldown period


```solidity
event CooldownStarted(uint256 indexed tokenId, address indexed owner);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`owner`|`address`|The address of the position owner|

### CooldownEnded
Emitted when a position's cooldown period ends


```solidity
event CooldownEnded(uint256 indexed tokenId, address indexed owner);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`owner`|`address`|The address of the position owner|

### PositionUpdated
Emitted when a position is updated


```solidity
event PositionUpdated(uint256 indexed tokenId, address indexed owner, uint256 newAmount, uint256 newDeclaredValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`owner`|`address`|The address of the position owner|
|`newAmount`|`uint256`|The new amount of tokens staked|
|`newDeclaredValue`|`uint256`|The new declared value|

### UnstakingCancelled
Emitted when unstaking is cancelled


```solidity
event UnstakingCancelled(uint256 indexed tokenId, address indexed owner);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`owner`|`address`|The address of the position owner|

### RewardAdded
Emitted when new rewards are added to the staking pool


```solidity
event RewardAdded(uint256 reward);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`reward`|`uint256`|The amount of rewards added|

### RewardPaid
Emitted when rewards are paid to a user


```solidity
event RewardPaid(address indexed user, uint256 reward);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user receiving rewards|
|`reward`|`uint256`|The amount of rewards paid|

### HarbergerTaxRateUpdated
Emitted when harberger tax rate is updated


```solidity
event HarbergerTaxRateUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old harberger tax rate|
|`newValue`|`uint256`|The new harberger tax rate|

### StakingFeeRateUpdated
Emitted when staking fee rate is updated


```solidity
event StakingFeeRateUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old staking fee rate|
|`newValue`|`uint256`|The new staking fee rate|

### BasisPointsUpdated
Emitted when basis points is updated


```solidity
event BasisPointsUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old basis points|
|`newValue`|`uint256`|The new basis points|

### WithdrawCooldownPeriodUpdated
Emitted when withdraw cooldown period is updated


```solidity
event WithdrawCooldownPeriodUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old withdraw cooldown period|
|`newValue`|`uint256`|The new withdraw cooldown period|

### RewardCooldownPeriodUpdated
Emitted when reward cooldown period is updated


```solidity
event RewardCooldownPeriodUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old reward cooldown period|
|`newValue`|`uint256`|The new reward cooldown period|

### BuyCooldownPeriodUpdated
Emitted when buy cooldown period is updated


```solidity
event BuyCooldownPeriodUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old buy cooldown period|
|`newValue`|`uint256`|The new buy cooldown period|

### EpochDurationUpdated
Emitted when epoch duration is updated


```solidity
event EpochDurationUpdated(uint256 oldValue, uint256 newValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldValue`|`uint256`|The old epoch duration|
|`newValue`|`uint256`|The new epoch duration|

### PositionSplit
Emitted when a position is split


```solidity
event PositionSplit(
    uint256 indexed originalTokenId,
    uint256 indexed newTokenId,
    address indexed owner,
    address to,
    uint256 splitAmount,
    uint256 splitDeclaredValue
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`originalTokenId`|`uint256`|The ID of the original position NFT|
|`newTokenId`|`uint256`|The ID of the new position NFT|
|`owner`|`address`|The address of the position owner|
|`to`|`address`|The address to which the new position is split|
|`splitAmount`|`uint256`|The amount of tokens split|
|`splitDeclaredValue`|`uint256`|The declared value of the split position|

### PositionMerged
Emitted when a position is merged


```solidity
event PositionMerged(
    uint256 indexed survivingTokenId,
    uint256 indexed mergedTokenId,
    address indexed owner,
    uint256 newAmount,
    uint256 newDeclaredValue
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`survivingTokenId`|`uint256`|The ID of the surviving position NFT|
|`mergedTokenId`|`uint256`|The ID of the merged position NFT|
|`owner`|`address`|The address of the position owner|
|`newAmount`|`uint256`|The new amount of tokens staked in the merged position|
|`newDeclaredValue`|`uint256`|The new declared value for harberger tax in the merged position|

## Structs
### Position
Represents a staking position


```solidity
struct Position {
    uint256 amount;
    uint256 declaredValue;
    uint256 rewardPerTokenPaid;
    uint256 rewards;
    uint256 cooldownEnd;
    uint256 rewardsUnlockAt;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|Amount of RZR tokens staked in the position|
|`declaredValue`|`uint256`|Self-declared value in RZR for harberger tax|
|`rewardPerTokenPaid`|`uint256`|Last reward per token paid to this position|
|`rewards`|`uint256`|Accumulated rewards for this position|
|`cooldownEnd`|`uint256`|Timestamp when cooldown period ends; if 0, position is not in cooldown|
|`rewardsUnlockAt`|`uint256`|Timestamp when rewards can be claimed; if >0, rewards can't be claimed before this time|

