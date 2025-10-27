# IAppBondDepository
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/interfaces/IAppBondDepository.sol)

**Inherits:**
IERC721Enumerable

Interface for managing bond depository operations, including bond creation, deposits, claims, and staking

This interface extends IERC721Enumerable to provide NFT functionality for bond positions


## Functions
### initialize

Initializes the bond depository contract


```solidity
function initialize(address _app, address _staking, address _treasury, address _authority, address _loyaltyList)
    external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_app`|`address`|The address of the RZR token|
|`_staking`|`address`|The address of the staking contract|
|`_treasury`|`address`|The address of the treasury contract|
|`_authority`|`address`|The address of the authority contract|
|`_loyaltyList`|`address`||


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
) external returns (uint256 id_);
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


### updateBondPrice

Updates the price of a bond


```solidity
function updateBondPrice(uint256 _id, uint256 _initialPrice, uint256 _finalPrice) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to update|
|`_initialPrice`|`uint256`|The new initial price of the bond|
|`_finalPrice`|`uint256`|The new final price of the bond|


### completeBondVesting

Completes the vesting period of a bond position


```solidity
function completeBondVesting(uint256 _tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|


### updateBondEndDate

Updates the end time of a bond


```solidity
function updateBondEndDate(uint256 _id, uint256 _endTime) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to update|
|`_endTime`|`uint256`|The new end time of the bond|


### deposit

Deposits quote tokens to purchase a bond


```solidity
function deposit(uint256 _id, uint256 _amount, uint256 _maxPrice, uint256 _minPayout, address _user)
    external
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
function claim(uint256 _tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|


### stake

Stakes a bond position


```solidity
function stake(uint256 _tokenId, uint256 _declaredValue) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenId`|`uint256`|The ID of the bond position NFT|
|`_declaredValue`|`uint256`|The declared value for staking|


### isLive

Checks if a bond is currently live


```solidity
function isLive(uint256 _id) external view returns (bool);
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
function currentPrice(uint256 _id) external view returns (uint256);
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
function claimableAmount(uint256 _tokenId) external view returns (uint256);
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
function getBond(uint256 _id) external view returns (Bond memory);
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
function bondLength() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The number of bonds|


### bonds

Gets a bond by its index


```solidity
function bonds(uint256 index) external view returns (Bond memory bond);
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
function positions(uint256 tokenId) external view returns (BondPosition memory position);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the bond position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`position`|`BondPosition`|The bond position details|


### loyaltyList

Gets the loyalty list contract address


```solidity
function loyaltyList() external view returns (ILoyaltyList);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`ILoyaltyList`|ILoyaltyList The loyalty list contract interface|


### staking

Gets the staking contract address


```solidity
function staking() external view returns (IAppStaking);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IAppStaking`|IAppStaking The staking contract interface|


### app

Gets the main app contract address


```solidity
function app() external view returns (IApp);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IApp`|IApp The app contract interface|


### treasury

Gets the treasury contract address


```solidity
function treasury() external view returns (IAppTreasury);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IAppTreasury`|IAppTreasury The treasury contract interface|


### lastId

Gets the last used bond ID


```solidity
function lastId() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The last used bond ID|


### blacklisted

Gets whether a bond is blacklisted


```solidity
function blacklisted(uint256 _id) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the bond is blacklisted, false otherwise|


### toggleBlacklist

Toggles the blacklist status of a bond


```solidity
function toggleBlacklist(uint256 _id) external;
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


## Events
### CreateBond
Emitted when a new bond is created


```solidity
event CreateBond(uint256 indexed id, address indexed quoteToken, uint256 initialPrice, uint256 capacity);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|
|`quoteToken`|`address`|The address of the token used for payment|
|`initialPrice`|`uint256`|The starting price of the bond|
|`capacity`|`uint256`|The maximum capacity of the bond|

### CloseBond
Emitted when a bond is closed


```solidity
event CloseBond(uint256 indexed id);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|

### BondCreated
Emitted when a bond position is created


```solidity
event BondCreated(uint256 indexed id, uint256 amount, uint256 price);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|
|`amount`|`uint256`|The amount of tokens in the bond|
|`price`|`uint256`|The price at which the bond was created|

### Claimed
Emitted when tokens are claimed from a bond position


```solidity
event Claimed(uint256 indexed id, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond position|
|`amount`|`uint256`|The amount of tokens claimed|

### Staked
Emitted when a bond position is staked


```solidity
event Staked(uint256 indexed id, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond position|
|`amount`|`uint256`|The amount of tokens staked|

### DisableBond
Emitted when a bond is disabled


```solidity
event DisableBond(uint256 indexed id);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|

### Blacklisted
Emitted when a bond is blacklisted


```solidity
event Blacklisted(uint256 indexed id, bool blacklisted);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|
|`blacklisted`|`bool`|Whether the bond is blacklisted|

### UpdateBondPrice
Emitted when a bond is updated


```solidity
event UpdateBondPrice(uint256 indexed id, uint256 initialPrice, uint256 finalPrice);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|
|`initialPrice`|`uint256`|The new initial price of the bond|
|`finalPrice`|`uint256`|The new final price of the bond|

### CompleteBondVesting
Emitted when a bond position vesting is completed


```solidity
event CompleteBondVesting(uint256 indexed id);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond position|

### UpdateBondEndDate
Emitted when a bond end time is updated


```solidity
event UpdateBondEndDate(uint256 indexed id, uint256 endTime);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The unique identifier of the bond|
|`endTime`|`uint256`|The new end time of the bond|

## Structs
### Bond
Represents a bond offering


```solidity
struct Bond {
    bool enabled;
    uint256 capacity; // capacity remaining
    IERC20 quoteToken; // token to accept as payment
    uint256 totalDebt; // total debt from bond
    uint256 maxPayout; // max tokens in/out
    uint256 sold; // RZR tokens out
    uint256 purchased; // quote tokens in
    uint256 startTime; // when the bond starts
    uint256 endTime; // when the bond ends
    uint256 minPrice;
    uint256 initialPrice; // starting price in quote token
    uint256 finalPrice; // ending price in quote token
    uint256 vestingPeriod;
    uint256 stakingLockPeriod;
    bool isLoyaltyBond;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`enabled`|`bool`|Whether the bond is currently enabled|
|`capacity`|`uint256`|The remaining capacity of the bond|
|`quoteToken`|`IERC20`|The token accepted as payment|
|`totalDebt`|`uint256`|The total debt from the bond|
|`maxPayout`|`uint256`|The maximum tokens that can be paid out|
|`sold`|`uint256`|The amount of RZR tokens sold|
|`purchased`|`uint256`|The amount of quote tokens received|
|`startTime`|`uint256`|The timestamp when the bond starts|
|`endTime`|`uint256`|The timestamp when the bond ends|
|`minPrice`|`uint256`||
|`initialPrice`|`uint256`|The starting price in quote token|
|`finalPrice`|`uint256`|The ending price in quote token|
|`vestingPeriod`|`uint256`||
|`stakingLockPeriod`|`uint256`||
|`isLoyaltyBond`|`bool`||

### BondPosition
Represents a user's bond position


```solidity
struct BondPosition {
    uint256 bondId;
    uint256 amount; // amount of RZR tokens
    uint256 quoteAmount; // amount of quote tokens paid
    uint256 startTime; // when the bond was purchased
    uint256 lastClaimTime; // last time tokens were claimed
    uint256 claimedAmount; // amount of tokens already claimed
    uint256 vestingPeriod; // vesting period of the bond
    bool isStaked; // whether the position is staked
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`bondId`|`uint256`|The ID of the associated bond|
|`amount`|`uint256`|The amount of RZR tokens in the position|
|`quoteAmount`|`uint256`|The amount of quote tokens paid|
|`startTime`|`uint256`|The timestamp when the position was created|
|`lastClaimTime`|`uint256`|The timestamp of the last claim|
|`claimedAmount`|`uint256`|The amount of tokens already claimed|
|`vestingPeriod`|`uint256`||
|`isStaked`|`bool`|Whether the position is currently staked|

