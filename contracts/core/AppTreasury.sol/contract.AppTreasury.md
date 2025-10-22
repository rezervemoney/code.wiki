# AppTreasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/core/AppTreasury.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [IAppTreasury](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppTreasury.sol/interface.IAppTreasury.md), ReentrancyGuardUpgradeable


## State Variables
### _totalReservesUsd

```solidity
uint256 private _totalReservesUsd
```


### _totalReservesRzr

```solidity
uint256 private _totalReservesRzr
```


### _tokens

```solidity
EnumerableSet.AddressSet private _tokens
```


### app
Gets the app


```solidity
IApp public override app
```


### appOracle
Gets the app oracle


```solidity
IAppOracle public appOracle
```


### reserveFee
Gets the reserve fee


```solidity
uint256 public reserveFee
```


### revenueDestination
used for revenue calculations


```solidity
address public revenueDestination
```


### rateProviders

```solidity
mapping(address asset => address rateProvider) public rateProviders
```


### rateSnapshots

```solidity
mapping(address asset => uint256 rateSnapshot) public rateSnapshots
```


## Functions
### initialize


```solidity
function initialize(address _app, address _appOracle, address _authority) public reinitializer(14);
```

### setReserveFee

Sets the reserve fee


```solidity
function setReserveFee(uint256 _reserveFee) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_reserveFee`|`uint256`|The new reserve fee|


### deposit

allow approved address to deposit an asset for app


```solidity
function deposit(uint256 _amount, address _token, uint256 _profit)
    external
    override
    nonReentrant
    whenNotPaused
    onlyReserveDepositor
    returns (uint256 send_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|uint256 amount of token to deposit|
|`_token`|`address`|address of token to deposit|
|`_profit`|`uint256`|uint256 amount of profit to mint|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`send_`|`uint256`|uint256 amount of app minted|


### registerRateProvider

Registers a rate provider for an asset


```solidity
function registerRateProvider(address _asset, address _rateProvider) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The asset to register the rate provider for|
|`_rateProvider`|`address`|The rate provider to register|


### setRevenueDestination


```solidity
function setRevenueDestination(address _revenueDestination) external onlyGovernor;
```

### manage

allow approved address to manage the reserves of the treasury


```solidity
function manage(address _token, uint256 _amount, address _recipient)
    external
    override
    nonReentrant
    whenNotPaused
    onlyReserveManager
    returns (uint256 rzrValue, uint256 usdValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|address of the token to manage|
|`_amount`|`uint256`|amount of the token to manage|
|`_recipient`|`address`|address of the recipient|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrValue`|`uint256`|rzrValue_ amount of app that was managed in RZR terms|
|`usdValue`|`uint256`|usdValue_ amount of app that was managed in USD terms|


### syncReserves

Syncs the reserves of the treasury


```solidity
function syncReserves() external onlyBridge returns (uint256 usdReserves, uint256 rzrReserves);
```

### collectRevenue

Collects the revenue for an asset


```solidity
function collectRevenue(address _asset) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The asset to collect the revenue for|


### collectRevenueMultiple

Collects the revenue for multiple assets


```solidity
function collectRevenueMultiple(address[] calldata _assets) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_assets`|`address[]`|The assets to collect the revenue for|


### enable

allow approved address to enable a token as a reserve


```solidity
function enable(address _address) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|address to enable|


### disable

allow approved address to disable a token as a reserve


```solidity
function disable(address _toDisable) external onlyGuardianOrGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_toDisable`|`address`||


### tokenValueE18

Returns the value of a token in RZR, 18 decimals


```solidity
function tokenValueE18(address _token, uint256 _amount)
    public
    view
    override
    returns (uint256 rzrValue, uint256 usdValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token|
|`_amount`|`uint256`|The amount of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrValue`|`uint256`|rzrValue_ The value of the token in RZR|
|`usdValue`|`uint256`|usdValue_ The value of the token in USD|


### tokenValueE18


```solidity
function tokenValueE18(address _token) public view override returns (uint256 rzrValue, uint256 usdValue);
```

### totalReservesUsd

Returns the total reserves of the treasury in USD terms (including credit and debit)

This is the total USD reserves of the treasury, including credit and debit


```solidity
function totalReservesUsd() public view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|totalReserves_ The total reserves of the treasury in USD terms|


### totalReservesRzr

Returns the total reserves of the treasury in RZR terms (including credit and debit)

This is the total RZR reserves of the treasury, including credit and debit


```solidity
function totalReservesRzr() public view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|totalReserves_ The total reserves of the treasury in RZR terms|


### calculateReserves

Calculates the total reserves of the treasury in RZR terms (including credit and debit)


```solidity
function calculateReserves() public view override returns (uint256 usdReserves, uint256 rzrReserves);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`usdReserves`|`uint256`|usdReserves_ The total reserves of the treasury in USD terms|
|`rzrReserves`|`uint256`|rzrReserves_ The total reserves of the treasury in RZR terms|


### tokens

Gets the tokens enabled in the treasury


```solidity
function tokens() public view returns (address[] memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address[]`|tokens_ The tokens|


### tokenAt

Gets the token at a given index in the enabled tokens array


```solidity
function tokenAt(uint256 _index) public view returns (address);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_index`|`uint256`|The index of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|token_ The token at the given index|


### enabledTokensLength

Gets the number of enabled tokens


```solidity
function enabledTokensLength() public view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|length_ The number of enabled tokens|


### enabledTokens

Gets the enabled tokens


```solidity
function enabledTokens(address _token) public view override returns (bool);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|enabledTokens_ The enabled tokens|


### _updateReserves


```solidity
function _updateReserves() internal;
```

### _collectRevenue


```solidity
function _collectRevenue(address _asset) internal;
```

### execute


```solidity
function execute(address _to, uint256 _value, bytes calldata _data) external onlyGovernor;
```

