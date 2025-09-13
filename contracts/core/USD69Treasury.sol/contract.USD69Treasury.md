# USD69Treasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/5331dd38f5b75feafed48e2010201cb8ba61cfef/contracts/core/USD69Treasury.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ReentrancyGuardUpgradeable

USD69 is a stablecoin that is used to lock debt for the protocol


## State Variables
### MAX_DEVIATION

```solidity
uint256 public immutable MAX_DEVIATION = 0.001e18;
```


### usd69

```solidity
IApp public usd69;
```


### appOracle

```solidity
IAppOracle public appOracle;
```


### assetInfos

```solidity
mapping(IERC20 asset => AssetInfo assetInfo) public assetInfos;
```


## Functions
### initialize

Initialize the contract


```solidity
function initialize(address _authority, address _usd69, address _appOracle) external initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_usd69`|`address`|The address of the USD69 token|
|`_appOracle`|`address`|The address of the app oracle|


### mint

Mint function is only callable by the policy

*This function is only callable by the policy*


```solidity
function mint(IERC20 asset, address account_, uint256 amount_) external nonReentrant whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`||
|`account_`|`address`|The address of the recipient|
|`amount_`|`uint256`|The amount of tokens to mint|


### borrow


```solidity
function borrow(IERC20 asset, address destination, uint256 amount_) external onlyReserveManager whenNotPaused;
```

### repay


```solidity
function repay(IERC20 asset, uint256 amount_) external onlyReserveManager whenNotPaused;
```

### burn

Burn function is only callable by the policy

*This function is only callable by the policy*


```solidity
function burn(uint256 amountToBurn, IERC20 asset) external whenNotPaused nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amountToBurn`|`uint256`|The amount of tokens to burn|
|`asset`|`IERC20`|The asset to burn|


### setAsset


```solidity
function setAsset(IERC20 asset, uint256 price, uint256 redeemFee, uint256 supplyCap) external onlyGovernor;
```

### setAssetSupplyCap


```solidity
function setAssetSupplyCap(IERC20 asset, uint256 supplyCap) external;
```

### pauseAsset


```solidity
function pauseAsset(IERC20 asset) external onlyGuardianOrGovernor;
```

### unpauseAsset


```solidity
function unpauseAsset(IERC20 asset) external onlyGovernor;
```

### _checkDeviation


```solidity
function _checkDeviation(uint256 mintPrice, uint256 redeemPrice) internal pure;
```

### _getMintPriceAndCheckDeviation


```solidity
function _getMintPriceAndCheckDeviation(IERC20 asset) internal view returns (uint256 mintPrice);
```

### _getRedeemPriceAndCheckDeviation


```solidity
function _getRedeemPriceAndCheckDeviation(IERC20 asset)
    internal
    view
    returns (uint256 redeemPrice, uint256 redeemPriceWithFee);
```

### _checkValidAsset


```solidity
function _checkValidAsset(IERC20 asset) internal view;
```

## Events
### AssetSet

```solidity
event AssetSet(IERC20 asset, uint256 price, uint256 redeemFee, uint256 supplyCap);
```

### AssetSupplyCapSet

```solidity
event AssetSupplyCapSet(IERC20 asset, uint256 supplyCap);
```

### AssetPaused

```solidity
event AssetPaused(IERC20 asset);
```

### AssetUnpaused

```solidity
event AssetUnpaused(IERC20 asset);
```

### Borrowed

```solidity
event Borrowed(IERC20 asset, address destination, uint256 amount);
```

### Repaid

```solidity
event Repaid(IERC20 asset, address destination, uint256 amount);
```

### Burned

```solidity
event Burned(IERC20 asset, address destination, uint256 amount);
```

### Minted

```solidity
event Minted(IERC20 asset, address destination, uint256 amount);
```

## Structs
### AssetInfo

```solidity
struct AssetInfo {
    bool paused;
    uint256 price;
    uint256 redeemFee;
    uint256 supplied;
    uint256 borrowed;
    uint256 supplyCap;
}
```

