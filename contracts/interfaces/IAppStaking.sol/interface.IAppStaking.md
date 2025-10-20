# IAppStaking
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/interfaces/IAppStaking.sol)

**Inherits:**
IERC721Enumerable

Interface for the staking system that allows users to stake RZR tokens and earn rewards

This interface extends IERC721Enumerable to provide NFT functionality for staking positions


## Functions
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


### setVariables

Sets the variables


```solidity
function setVariables(Variables memory _variables) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_variables`|`Variables`|The new variables|


### variables

Gets the variables


```solidity
function variables() external view returns (Variables memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Variables`|The variables|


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


### setUpfrontTaxCredit

Sets upfront tax credit for a position (governor only)


```solidity
function setUpfrontTaxCredit(uint256 tokenId, uint256 creditAmount) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|
|`creditAmount`|`uint256`|The amount of upfront tax credit to set|


### getUpfrontTaxCredit

Gets the remaining upfront tax credit for a position


```solidity
function getUpfrontTaxCredit(uint256 tokenId) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The remaining upfront tax credit|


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


### collectStreamingTax

Collects streaming tax from a position


```solidity
function collectStreamingTax(uint256 id) external returns (uint256 tax, uint256 credit);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tax`|`uint256`|The amount of tax collected|
|`credit`|`uint256`|The amount of credit used|


### calculateStreamingTax

Calculates the streaming tax owed for a position


```solidity
function calculateStreamingTax(uint256 id) external view returns (uint256 tax);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tax`|`uint256`|The amount of tax owed|


## Events
### VariablesUpdated
Emitted when variables are updated


```solidity
event VariablesUpdated(Variables variables);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`variables`|`Variables`|The new variables|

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

### PositionMigrated
Emitted when a position is migrated


```solidity
event PositionMigrated(uint256 indexed tokenId, address indexed owner, uint256 amount, uint256 declaredValue);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the migrated position NFT|
|`owner`|`address`|The address of the position owner|
|`amount`|`uint256`|The amount of RZR tokens staked|
|`declaredValue`|`uint256`|The self-declared value for harberger tax|

### VariablesOverwritten
Emitted when variables are overwritten


```solidity
event VariablesOverwritten(
    uint256 periodFinish,
    uint256 rewardRate,
    uint256 lastUpdateTime,
    uint256 rewardPerTokenStored,
    uint256 totalStaked
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`periodFinish`|`uint256`|The timestamp when the reward period finishes|
|`rewardRate`|`uint256`|The reward rate|
|`lastUpdateTime`|`uint256`|The timestamp of the last reward update|
|`rewardPerTokenStored`|`uint256`|The reward per token stored|
|`totalStaked`|`uint256`|The total amount of tokens staked|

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

### UpfrontTaxCreditSet
Emitted when upfront tax credit is set for a position


```solidity
event UpfrontTaxCreditSet(uint256 indexed tokenId, uint256 creditAmount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|
|`creditAmount`|`uint256`|The amount of upfront tax credit set|

### UpfrontTaxCreditConsumed
Emitted when upfront tax credit is consumed


```solidity
event UpfrontTaxCreditConsumed(uint256 indexed tokenId, uint256 creditConsumed, uint256 remainingCredit);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|
|`creditConsumed`|`uint256`|The amount of credit consumed|
|`remainingCredit`|`uint256`|The remaining credit amount|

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

### StreamingTaxCollected
Emitted when streaming tax is collected from a position


```solidity
event StreamingTaxCollected(uint256 indexed tokenId, uint256 taxAmount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`taxAmount`|`uint256`|The amount of tax collected|

### StreamingTaxRateUpdated
Emitted when streaming tax rate is updated for a position


```solidity
event StreamingTaxRateUpdated(uint256 indexed tokenId, uint256 oldRate, uint256 newRate);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`oldRate`|`uint256`|The old streaming tax rate|
|`newRate`|`uint256`|The new streaming tax rate|

## Structs
### Position
Represents a staking position


```solidity
struct Position {
    uint256 amount;
    uint256 declaredValue;
    uint256 rewardPerTokenPaid;
    uint256 rewards;
    uint256 withdrawCooldownEnd;
    uint256 withdrawCooldownStart;
    uint256 buyCooldownEnd;
    uint256 taxPerSecond;
    uint256 taxCredit;
    uint256 lastTaxCollectionTime;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|Amount of RZR tokens staked in the position|
|`declaredValue`|`uint256`|Self-declared value in RZR for harberger tax|
|`rewardPerTokenPaid`|`uint256`|Last reward per token paid to this position|
|`rewards`|`uint256`|Accumulated rewards for this position|
|`withdrawCooldownEnd`|`uint256`|Timestamp when withdraw cooldown period ends; if 0, position is not in withdraw cooldown|
|`withdrawCooldownStart`|`uint256`|Timestamp when withdraw cooldown period starts; if 0, position is not in withdraw cooldown|
|`buyCooldownEnd`|`uint256`|Timestamp when buy cooldown period ends; if 0, position is not in buy cooldown|
|`taxPerSecond`|`uint256`|Tax rate for this position|
|`taxCredit`|`uint256`|Tax credit for this position|
|`lastTaxCollectionTime`|`uint256`|Timestamp of last tax collection for this position|

### Variables

```solidity
struct Variables {
    uint256 harbergerTaxRate;
    uint256 resellFeeRate;
    uint256 withdrawCooldownPeriod;
    uint256 buyCooldownPeriod;
    uint256 lowDemandThreshold;
    uint256 highDemandThreshold;
    uint256 maxDepositFee;
}
```

