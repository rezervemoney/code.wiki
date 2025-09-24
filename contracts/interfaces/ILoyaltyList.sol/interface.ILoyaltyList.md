# ILoyaltyList
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/131a0ff7370a5f6e635f4ba5f14406a25c5684d9/contracts/interfaces/ILoyaltyList.sol)


## Functions
### addLoyaltyWallet

Adds a single loyalty wallet to the list

*Only callable by the owner*


```solidity
function addLoyaltyWallet(address _wallet) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address of the loyalty wallet to add|


### addLoyaltyWalletsBatch

Adds multiple loyalty wallets to the list in a single transaction

*Only callable by the owner*


```solidity
function addLoyaltyWalletsBatch(address[] calldata _wallets) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallets`|`address[]`|Array of loyalty wallet addresses to add|


### removeLoyaltyWallet

Removes a single loyalty wallet from the list

*Only callable by the owner*


```solidity
function removeLoyaltyWallet(address _wallet) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address of the loyalty wallet to remove|


### removeLoyaltyWalletsBatch

Removes multiple loyalty wallets from the list in a single transaction

*Only callable by the owner*


```solidity
function removeLoyaltyWalletsBatch(address[] calldata _wallets) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallets`|`address[]`|Array of loyalty wallet addresses to remove|


### isLoyaltyWallet

Checks if a wallet is a loyalty wallet


```solidity
function isLoyaltyWallet(address _wallet) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the wallet is a loyalty wallet, false otherwise|


### getLoyaltyWalletCount

Returns the total number of loyalty wallets


```solidity
function getLoyaltyWalletCount() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The total count of loyalty wallets|


### getLoyaltyWalletsPaginated

Returns a paginated list of loyalty wallet addresses

*Useful for large lists to avoid gas limit issues*


```solidity
function getLoyaltyWalletsPaginated(uint256 _offset, uint256 _limit) external view returns (address[] memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_offset`|`uint256`|The starting index for pagination|
|`_limit`|`uint256`|The maximum number of addresses to return|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address[]`|address[] Array of loyalty wallet addresses for the given page|


### areLoyaltyWallets

Checks if multiple wallets are loyalty wallets


```solidity
function areLoyaltyWallets(address[] calldata _wallets) external view returns (bool[] memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallets`|`address[]`|Array of addresses to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool[]`|bool[] Array of boolean values indicating if each wallet is a loyalty wallet|


## Events
### LoyaltyWalletAdded
Event emitted when a loyalty wallet is added


```solidity
event LoyaltyWalletAdded(address indexed wallet);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`wallet`|`address`|The address of the loyalty wallet that was added|

### LoyaltyWalletRemoved
Event emitted when a loyalty wallet is removed


```solidity
event LoyaltyWalletRemoved(address indexed wallet);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`wallet`|`address`|The address of the loyalty wallet that was removed|

