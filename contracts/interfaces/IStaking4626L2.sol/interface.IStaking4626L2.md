# IStaking4626L2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/131a0ff7370a5f6e635f4ba5f14406a25c5684d9/contracts/interfaces/IStaking4626L2.sol)

**Inherits:**
IERC4626


## Functions
### rate

The rate of the staking


```solidity
function rate() external view returns (uint256);
```

### depositFee

The deposit fee


```solidity
function depositFee() external view returns (uint256);
```

### setDepositFee

Set the deposit fee


```solidity
function setDepositFee(uint256 _depositFee) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_depositFee`|`uint256`|The new deposit fee|


### initialize

Initialize the staking contract


```solidity
function initialize(address _authority, address _lzEndpoint, address _delegate, address _underlying) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|
|`_lzEndpoint`|`address`|The address of the LayerZero endpoint|
|`_delegate`|`address`|The address of the delegate contract|
|`_underlying`|`address`|The underlying token of the staking|


### setRate

Set the rate of the staking


```solidity
function setRate(uint256 _rate) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rate`|`uint256`|The new rate of the staking|


## Events
### RateUpdated
Emitted when the rate is updated


```solidity
event RateUpdated(uint256 rate, uint256 oldRate);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`rate`|`uint256`|The new rate|
|`oldRate`|`uint256`|The old rate|

### DepositFeeUpdated
Emitted when the deposit fee is updated


```solidity
event DepositFeeUpdated(uint256 depositFee);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`depositFee`|`uint256`|The new deposit fee|

### DepositFeeCollected
Emitted when a deposit fee is collected


```solidity
event DepositFeeCollected(address indexed user, uint256 feeAmount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The user who paid the fee|
|`feeAmount`|`uint256`|The amount of fee collected|

