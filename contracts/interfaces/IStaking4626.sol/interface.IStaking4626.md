# IStaking4626
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/300feb635a286df5bcfcfefabf7228c6f83cf9bc/contracts/interfaces/IStaking4626.sol)

**Inherits:**
IERC4626


## Functions
### harvest

Harvest rewards and compound them into the position


```solidity
function harvest() external;
```

### rate

Get the rate of the staking


```solidity
function rate() external view returns (uint256 rate);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rate`|`uint256`|The rate of the staking|


### initializePosition

Initialize a new position with an initial amount of assets


```solidity
function initializePosition(uint256 amount) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of assets to initialize the position with|


### overwriteRate

Overwrite the rate of the staking


```solidity
function overwriteRate(uint256 rate) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`rate`|`uint256`|The new rate|


### initialize

Initialize the staking contract


```solidity
function initialize(address _staking, address _authority, address _lzEndpoint, address _delegate) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_staking`|`address`|The address of the staking contract|
|`_authority`|`address`|The address of the authority contract|
|`_lzEndpoint`|`address`|The address of the LayerZero endpoint|
|`_delegate`|`address`|The address of the delegate|


### setBuyoutPremiumBps

Set the buyout premium


```solidity
function setBuyoutPremiumBps(uint256 _buyoutPremiumBps) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_buyoutPremiumBps`|`uint256`|The new buyout premium|


### unstakingTokenId

Get the token id of the unstaking position


```solidity
function unstakingTokenId(uint256 tokenId) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The token id of the position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|Whether the position is unstaking|


### recreatePosition

Recreate the position


```solidity
function recreatePosition() external;
```

## Events
### RateUpdated
Emitted when the rate is updated


```solidity
event RateUpdated(uint256 rate);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`rate`|`uint256`|The new rate|

### RewardsCompounded
Emitted when rewards are compounded into the position


```solidity
event RewardsCompounded(uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of rewards compounded|

### Staked
Emitted when a new position is initialized


```solidity
event Staked(uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of assets initialized the position with|

### BuyoutPremiumBpsUpdated
Emitted when the buyout premium is updated


```solidity
event BuyoutPremiumBpsUpdated(uint256 buyoutPremiumBps);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`buyoutPremiumBps`|`uint256`|The new buyout premium|

