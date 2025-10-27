# USDDistributor
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/core/usdr/USDDistributor.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### _assets

```solidity
EnumerableSet.AddressSet private _assets
```


### _shares

```solidity
mapping(address asset => uint256 shares) private _shares
```


### usdr

```solidity
IERC20 public immutable usdr
```


## Functions
### constructor


```solidity
constructor(address _authority, IERC20 _usdr) ;
```

### setDistribution

Set the distribution

This function is only callable by the governor


```solidity
function setDistribution(Distribution[] memory _distributions) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_distributions`|`Distribution[]`|The distributions|


### distribute

Distribute the USDR to the assets

This function is only callable by the executor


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

