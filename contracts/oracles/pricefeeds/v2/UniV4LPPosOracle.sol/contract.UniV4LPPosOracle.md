# UniV4LPPosOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/oracles/pricefeeds/v2/UniV4LPPosOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md), IERC20Metadata, [UniV4PositionHelper](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/libraries/UniV4PositionHelper.sol/contract.UniV4PositionHelper.md)

An oracle for a Uniswap V4 LP token.

This oracle is used to get the price of a Uniswap V4 LP token in RZR and USD.


## State Variables
### appOracle

```solidity
IAppOracle public appOracle
```


### asset
The asset


```solidity
IERC20Metadata public immutable asset
```


### name

```solidity
string public name
```


### symbol

```solidity
string public symbol
```


### positionManager

```solidity
IERC721 public positionManager
```


### poolManager

```solidity
address public poolManager
```


### tokenId

```solidity
uint256 public tokenId
```


### weth

```solidity
address public immutable weth = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2
```


## Functions
### constructor


```solidity
constructor(
    string memory _name,
    string memory _symbol,
    address _positionManager,
    address _poolManager,
    uint256 _tokenId,
    IAppOracle _appOracle
) ;
```

### decimals


```solidity
function decimals() external pure override returns (uint8);
```

### totalSupply


```solidity
function totalSupply() external pure override returns (uint256);
```

### balanceOf


```solidity
function balanceOf(address who) external view override returns (uint256);
```

### allowance


```solidity
function allowance(address, address) external pure override returns (uint256);
```

### transfer


```solidity
function transfer(address, uint256) external pure override returns (bool);
```

### transferFrom


```solidity
function transferFrom(address, address, uint256) external pure override returns (bool);
```

### approve


```solidity
function approve(address, uint256) external pure override returns (bool);
```

### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256)
    public
    view
    override
    returns (uint256 rzrAssets, uint256 usdAssets, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAssets`|`uint256`|The amount of RZR assets|
|`usdAssets`|`uint256`|The amount of USD assets|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


