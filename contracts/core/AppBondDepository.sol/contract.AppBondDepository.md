# AppBondDepository
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/core/AppBondDepository.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ERC721EnumerableUpgradeable, ReentrancyGuardUpgradeable, [IAppBondDepository](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppBondDepository.sol/interface.IAppBondDepository.md)

**Author:**
RZR Protocol

Implementation of the bond depository system that allows users to purchase bonds with quote tokens

This contract handles bond creation, management, and NFT-based bond positions


## State Variables
### BASIS_POINTS

```solidity
uint256 public immutable BASIS_POINTS = 10000
```


### _bonds

```solidity
Bond[] private _bonds
```


### _positions

```solidity
mapping(uint256 => BondPosition) private _positions
```


### staking
Gets the staking contract address


```solidity
IAppStaking public override staking
```


### app
Gets the main app contract address


```solidity
IApp public override app
```


### treasury
Gets the treasury contract address


```solidity
IAppTreasury public override treasury
```


### lastId
Gets the last used bond ID


```solidity
uint256 public override lastId = 1
```


### blacklisted
Gets whether a bond is blacklisted


```solidity
mapping(uint256 => bool) public override blacklisted
```


### loyaltyList
Gets the loyalty list contract address


```solidity
ILoyaltyList public override loyaltyList
```


## Functions
### initialize

Initializes the bond depository contract


```solidity
function initialize(address _app, address _staking, address _treasury, address _authority, address _loyaltyList)
    public
    override
    reinitializer(4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_app`|`address`|The address of the RZR token|
|`_staking`|`address`|The address of the staking contract|
|`_treasury`|`address`|The address of the treasury contract|
|`_authority`|`address`|The address of the authority contract|
|`_loyaltyList`|`address`||


### bonds

Gets a bond by its index


```solidity
function bonds(uint256 index) external view override returns (Bond memory bond);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`index`|`uint256`|The index of the bond|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`bond`|`Bond`|The bond details|


### positions

Gets a bond position by its token ID


```solidity
function positions(uint256 tokenId) external view override returns (BondPosition memory position);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the bond position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`position`|`BondPosition`|The bond position details|


### create

Creates a new bond offering


```solidity
function create(
    IERC20 _quoteToken,
    uint256 _capacity,
    uint256 _initialPrice,
    uint256 _finalPrice,
    uint256 _minPrice,
    uint256 _duration,
    uint256 _vestingPeriod,
    uint256 _stakingLockPeriod,
    bool _isLoyaltyBond
) external override onlyBondManager returns (uint256 id_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_quoteToken`|`IERC20`|The token to accept as payment|
|`_capacity`|`uint256`|The maximum capacity of the bond|
|`_initialPrice`|`uint256`|The starting price of the bond|
|`_finalPrice`|`uint256`|The ending price of the bond|
|`_minPrice`|`uint256`||
|`_duration`|`uint256`|The duration of the bond in seconds|
|`_vestingPeriod`|`uint256`|The vesting period of the bond in seconds|
|`_stakingLockPeriod`|`uint256`|The staking lock period of the bond in seconds|
|`_isLoyaltyBond`|`bool`|Whether the bond is a loyalty bond|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`id_`|`uint256`|The unique identifier of the created bond|


### deposit

Deposits quote tokens to purchase a bond


```solidity
function deposit(uint256 _id, uint256 _amount, uint256 _maxPrice, uint256 _minPayout, address _user)
    external
    override
    nonReentrant
    returns (uint256 payout_, uint256 tokenId_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to purchase|
|`_amount`|`uint256`|The amount of quote tokens to deposit|
|`_maxPrice`|`uint256`|The maximum price willing to pay|
|`_minPayout`|`uint256`|The minimum payout expected|
|`_user`|`address`|The address of the user making the deposit|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`payout_`|`uint256`|The amount of RZR tokens received|
|`tokenId_`|`uint256`|The ID of the created bond position NFT|


### claim

Claims vested tokens from a bond position


```solidity
function claim(uint256 _tokenId) external override nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|


### stake

Stakes a bond position


```solidity
function stake(uint256 _tokenId, uint256 _declaredValue) external override nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|
|`_declaredValue`|`uint256`|The declared value for staking|


### updateBondPrice

Updates the price of a bond


```solidity
function updateBondPrice(uint256 _id, uint256 _initialPrice, uint256 _finalPrice) external onlyBondManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to update|
|`_initialPrice`|`uint256`|The new initial price of the bond|
|`_finalPrice`|`uint256`|The new final price of the bond|


### updateBondEndDate

Updates the end time of a bond


```solidity
function updateBondEndDate(uint256 _id, uint256 _endTime) external onlyBondManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to update|
|`_endTime`|`uint256`|The new end time of the bond|


### completeBondVesting

Completes the vesting period of a bond position


```solidity
function completeBondVesting(uint256 _tokenId) external onlyBondManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|


### _currentPrice

Calculates the current price of a bond based on time elapsed


```solidity
function _currentPrice(uint256 _id) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current price in quote token|


### _claimableAmount

Calculates the amount of tokens that can be claimed from a bond position


```solidity
function _claimableAmount(uint256 _tokenId) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of tokens that can be claimed|


### disable

Disables a bond, preventing further deposits


```solidity
function disable(uint256 _id) external onlyBondManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to disable|


### isLive

Checks if a bond is currently live


```solidity
function isLive(uint256 _id) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the bond is live, false otherwise|


### currentPrice

Gets the current price of a bond


```solidity
function currentPrice(uint256 _id) external view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The current price of the bond|


### claimableAmount

Gets the amount of tokens claimable from a bond position


```solidity
function claimableAmount(uint256 _tokenId) external view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The amount of tokens that can be claimed|


### getBond

Gets the details of a bond


```solidity
function getBond(uint256 _id) external view override returns (Bond memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Bond`|Bond The bond details|


### bondLength

Gets the total number of bonds


```solidity
function bondLength() external view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The number of bonds|


### toggleBlacklist

Toggles the blacklist status of a bond


```solidity
function toggleBlacklist(uint256 _id) external onlyGuardian;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond|


### calculatePayoutAndProfit

Calculates the payout and profit for a given token, price, and amount


```solidity
function calculatePayoutAndProfit(IERC20 _token, uint256 _price, uint256 _amount)
    external
    view
    returns (uint256 payout, uint256 profit);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`IERC20`|The token to calculate the payout and profit for|
|`_price`|`uint256`|The price of the token|
|`_amount`|`uint256`|The amount of tokens to calculate the payout and profit for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`payout`|`uint256`|The payout amount|
|`profit`|`uint256`|The profit amount|


### _baseURI

Returns the base URI for the NFT metadata


```solidity
function _baseURI() internal view virtual override returns (string memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`string`|The base URI string|


### _calculatePayoutAndProfit


```solidity
function _calculatePayoutAndProfit(IERC20 _token, uint256 _price, uint256 _amount)
    internal
    view
    returns (uint256 payout, uint256 profit);
```

