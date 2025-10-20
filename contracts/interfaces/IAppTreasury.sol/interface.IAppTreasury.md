# IAppTreasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/interfaces/IAppTreasury.sol)


## Functions
### app

Gets the app


```solidity
function app() external view returns (IApp app_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`app_`|`IApp`|The app|


### deposit

allow approved address to deposit an asset for app


```solidity
function deposit(uint256 _amount, address _token, uint256 _profit) external returns (uint256 send_);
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


### tokenValueE18

Returns the value of a token in RZR, 18 decimals


```solidity
function tokenValueE18(address _token, uint256 _amount) external view returns (uint256 rzrValue_, uint256 usdValue_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token|
|`_amount`|`uint256`|The amount of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrValue_`|`uint256`|The value of the token in RZR|
|`usdValue_`|`uint256`|The value of the token in USD|


### tokenValueE18

Returns the value of a token in RZR, 18 decimals


```solidity
function tokenValueE18(address _token) external view returns (uint256 rzrValue_, uint256 usdValue_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrValue_`|`uint256`|The value of the token in RZR|
|`usdValue_`|`uint256`|The value of the token in USD|


### manage

allow approved address to manage the reserves of the treasury


```solidity
function manage(address _token, uint256 _amount, address _recipient)
    external
    returns (uint256 rzrValue_, uint256 usdValue_);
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
|`rzrValue_`|`uint256`|amount of app that was managed in RZR terms|
|`usdValue_`|`uint256`|amount of app that was managed in USD terms|


### enable

allow approved address to enable a token as a reserve


```solidity
function enable(address _address) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|address to enable|


### disable

allow approved address to disable a token as a reserve


```solidity
function disable(address _address) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|address to disable|


### totalReservesUsd

Returns the total reserves of the treasury in USD terms (including credit and debit)

This is the total USD reserves of the treasury, including credit and debit


```solidity
function totalReservesUsd() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|totalReserves_ The total reserves of the treasury in USD terms|


### totalReservesRzr

Returns the total reserves of the treasury in RZR terms (including credit and debit)

This is the total RZR reserves of the treasury, including credit and debit


```solidity
function totalReservesRzr() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|totalReserves_ The total reserves of the treasury in RZR terms|


### setReserveFee

Sets the reserve fee


```solidity
function setReserveFee(uint256 _reserveFee) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_reserveFee`|`uint256`|The new reserve fee|


### syncReserves

Syncs the reserves of the treasury


```solidity
function syncReserves() external returns (uint256 usdReserves, uint256 rzrReserves);
```

### calculateReserves

Calculates the total reserves of the treasury in RZR terms (including credit and debit)


```solidity
function calculateReserves() external view returns (uint256 usdReserves_, uint256 rzrReserves_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`usdReserves_`|`uint256`|The total reserves of the treasury in USD terms|
|`rzrReserves_`|`uint256`|The total reserves of the treasury in RZR terms|


### reserveFee

Gets the reserve fee


```solidity
function reserveFee() external view returns (uint256 reserveFee_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`reserveFee_`|`uint256`|The reserve fee|


### appOracle

Gets the app oracle


```solidity
function appOracle() external view returns (IAppOracle appOracle_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`appOracle_`|`IAppOracle`|The app oracle|


### enabledTokens

Gets the enabled tokens


```solidity
function enabledTokens(address _token) external view returns (bool enabledTokens_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`enabledTokens_`|`bool`|The enabled tokens|


### tokens

Gets the tokens enabled in the treasury


```solidity
function tokens() external view returns (address[] memory tokens_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokens_`|`address[]`|The tokens|


### tokenAt

Gets the token at a given index in the enabled tokens array


```solidity
function tokenAt(uint256 _index) external view returns (address token_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_index`|`uint256`|The index of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`token_`|`address`|The token at the given index|


### enabledTokensLength

Gets the number of enabled tokens


```solidity
function enabledTokensLength() external view returns (uint256 length_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`length_`|`uint256`|The number of enabled tokens|


### registerRateProvider

Registers a rate provider for an asset


```solidity
function registerRateProvider(address _asset, address _rateProvider) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The asset to register the rate provider for|
|`_rateProvider`|`address`|The rate provider to register|


### setRevenueDestination

Sets the revenue destination


```solidity
function setRevenueDestination(address _revenueDestination) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_revenueDestination`|`address`|The revenue destination|


### collectRevenue

Collects the revenue for an asset


```solidity
function collectRevenue(address _asset) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The asset to collect the revenue for|


### collectRevenueMultiple

Collects the revenue for multiple assets


```solidity
function collectRevenueMultiple(address[] calldata _assets) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_assets`|`address[]`|The assets to collect the revenue for|


### revenueDestination

Gets the revenue destination


```solidity
function revenueDestination() external view returns (address revenueDestination_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`revenueDestination_`|`address`|The revenue destination|


### rateProviders

Gets the rate provider for an asset


```solidity
function rateProviders(address _asset) external view returns (address rateProvider_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The asset to get the rate provider for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rateProvider_`|`address`|The rate provider|


### rateSnapshots

Gets the rate snapshot for an asset


```solidity
function rateSnapshots(address _asset) external view returns (uint256 rateSnapshot_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The asset to get the rate snapshot for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rateSnapshot_`|`uint256`|The rate snapshot|


## Events
### Deposit

```solidity
event Deposit(address indexed token, uint256 amount, uint256 usdValue, uint256 rzrValue);
```

### Withdrawal

```solidity
event Withdrawal(address indexed token, uint256 amount, uint256 usdValue, uint256 rzrValue);
```

### Managed

```solidity
event Managed(address indexed token, uint256 amount);
```

### ReservesAudited

```solidity
event ReservesAudited(uint256 indexed totalReserves, uint256 indexed totalReservesWithCredit);
```

### Minted

```solidity
event Minted(address indexed caller, address indexed recipient, uint256 amount);
```

### TokenEnabled

```solidity
event TokenEnabled(address addr, bool result);
```

### ReserveFeeSet

```solidity
event ReserveFeeSet(uint256 newFee, uint256 oldFee);
```

### RateProviderRegistered

```solidity
event RateProviderRegistered(address indexed asset, address indexed rateProvider, uint256 indexed rateSnapshot);
```

### RevenueDestinationSet

```solidity
event RevenueDestinationSet(address indexed revenueDestination);
```

### RevenueCollected

```solidity
event RevenueCollected(
    address indexed asset, uint256 revenue, uint256 revenueToProtocol, uint256 revenueToTreasury
);
```

