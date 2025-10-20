# LoyaltyList
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/periphery/misc/LoyaltyList.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [ILoyaltyList](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/ILoyaltyList.sol/interface.ILoyaltyList.md)

This contract manages a list of loyalty wallets and provides verification functionality

Allows authorized contracts to verify if a wallet is a loyalty wallet


## State Variables
### _loyaltyWallets
Set of loyalty wallet addresses


```solidity
EnumerableSet.AddressSet private _loyaltyWallets
```


## Functions
### constructor


```solidity
constructor(address _authority) ;
```

### addLoyaltyWallet

Adds a single loyalty wallet to the list

Only callable by the owner


```solidity
function addLoyaltyWallet(address _wallet) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address of the loyalty wallet to add|


### addLoyaltyWalletsBatch

Adds multiple loyalty wallets to the list in a single transaction

Only callable by the owner


```solidity
function addLoyaltyWalletsBatch(address[] calldata _wallets) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallets`|`address[]`|Array of loyalty wallet addresses to add|


### removeLoyaltyWallet

Removes a single loyalty wallet from the list

Only callable by the owner


```solidity
function removeLoyaltyWallet(address _wallet) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address of the loyalty wallet to remove|


### removeLoyaltyWalletsBatch

Removes multiple loyalty wallets from the list in a single transaction

Only callable by the owner


```solidity
function removeLoyaltyWalletsBatch(address[] calldata _wallets) external onlyExecutor;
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

Useful for large lists to avoid gas limit issues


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


### _addLoyaltyWallet

Internal function to add a loyalty wallet to the list


```solidity
function _addLoyaltyWallet(address _wallet) internal returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address of the loyalty wallet to add|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the wallet was added, false if it already existed|


### _removeLoyaltyWallet

Internal function to remove a loyalty wallet from the list


```solidity
function _removeLoyaltyWallet(address _wallet) internal returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_wallet`|`address`|The address of the loyalty wallet to remove|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the wallet was removed, false if it didn't exist|


