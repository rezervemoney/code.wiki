# USD69Distributor
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/b28248cf9af31758f6a10424ecef636b2c70e851/contracts/core/usd69/USD69Distributor.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### _assets

```solidity
EnumerableSet.AddressSet private _assets;
```


### _shares

```solidity
mapping(address asset => uint256 shares) private _shares;
```


### usd69

```solidity
IERC20 public immutable usd69;
```


## Functions
### constructor


```solidity
constructor(address _authority, IERC20 _usd69);
```

### setDistribution

Set the distribution

*This function is only callable by the governor*


```solidity
function setDistribution(Distribution[] memory _distributions) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_distributions`|`Distribution[]`|The distributions|


### distribute

Distribute the USD69 to the assets

*This function is only callable by the executor*


```solidity
function distribute() external onlyExecutor;
```

### assets

Get the assets


```solidity
function assets() external view returns (address[] memory totalAssets);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalAssets`|`address[]`|The assets|


### shares

Get the shares for an asset


```solidity
function shares(address asset) external view returns (uint256 share);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`address`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`share`|`uint256`|The shares|


## Events
### Distributed

```solidity
event Distributed(address asset, uint256 shares);
```

### DistributionSet

```solidity
event DistributionSet(Distribution[] distributions);
```

## Structs
### Distribution

```solidity
struct Distribution {
    address asset;
    uint256 shares;
}
```

