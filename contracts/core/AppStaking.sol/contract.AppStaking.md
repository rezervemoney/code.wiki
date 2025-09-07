# AppStaking
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/da1b534cc12699fb2f4ebd81479a94a4b02102a1/contracts/core/AppStaking.sol)

**Inherits:**
[IAppStaking](/contracts/interfaces/IAppStaking.sol/interface.IAppStaking.md), [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ERC721EnumerableUpgradeable, ReentrancyGuardUpgradeable

Implementation of the staking system that allows users to stake RZR tokens and earn rewards

*This contract handles staking positions as NFTs, with harberger tax and reward distribution*


## State Variables
### EPOCH_DURATION

```solidity
uint256 public immutable EPOCH_DURATION = 23.5 hours;
```


### appToken

```solidity
IERC20 public override appToken;
```


### trackingToken

```solidity
IPermissionedERC20 public trackingToken;
```


### lastId

```solidity
uint256 public lastId;
```


### periodFinish
Gets the current reward rate


```solidity
uint256 public periodFinish;
```


### rewardRate
Gets the current reward rate


```solidity
uint256 public rewardRate;
```


### lastUpdateTime
Gets the last time rewards were applicable


```solidity
uint256 public lastUpdateTime;
```


### rewardPerTokenStored
Gets the current reward per token rate


```solidity
uint256 public rewardPerTokenStored;
```


### totalStaked
Gets the total amount of tokens staked


```solidity
uint256 public override totalStaked;
```


### burner
Gets the address of the burner contract


```solidity
address public override burner;
```


### _positions

```solidity
mapping(uint256 => Position) private _positions;
```


### _variables

```solidity
Variables private _variables;
```


## Functions
### initialize

Initializes the staking contract


```solidity
function initialize(address _appToken, address _trackingToken, address _authority, address _burner)
    public
    reinitializer(3);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_appToken`|`address`|The address of the dre token|
|`_trackingToken`|`address`|The address of the tracking token|
|`_authority`|`address`|The address of the authority contract|
|`_burner`|`address`|The address of the burner contract|


### variables

Gets the variables


```solidity
function variables() external view override returns (Variables memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Variables`|The variables|


### positions

Gets the details of a staking position


```solidity
function positions(uint256 tokenId) external view override returns (Position memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Position`|The position details|


### setVariables

Sets the variables


```solidity
function setVariables(Variables memory variables_) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`variables_`|`Variables`||


### getStakingRatio

Returns the current demand ratio as basis points (0…BASIS_POINTS)


```solidity
function getStakingRatio() public view returns (uint256);
```

### getDepositFee

Returns the current deposit fee in basis points (0…maxDepositFee)


```solidity
function getDepositFee() public view returns (uint256);
```

### getBuyCooldownEnd

Gets the buy cooldown end timestamp for a position


```solidity
function getBuyCooldownEnd(uint256 tokenId) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The timestamp when buy cooldown ends, or 0 if not in cooldown|


### lastTimeRewardApplicable

Gets the last time rewards were applicable


```solidity
function lastTimeRewardApplicable() public view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The timestamp of the last reward application|


### rewardPerToken

Gets the current reward per token rate


```solidity
function rewardPerToken() public view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The reward per token rate|


### notifyRewardAmount

Notifies the contract of new rewards to be distributed


```solidity
function notifyRewardAmount(uint256 reward) external override onlyPolicy;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`reward`|`uint256`|The amount of rewards to be distributed|


### createPosition

Creates a new staking position


```solidity
function createPosition(address to, uint256 amount, uint256 declaredValue, uint256 minLockDuration)
    external
    override
    nonReentrant
    returns (uint256 tokenId, uint256 taxPaid);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`||
|`amount`|`uint256`||
|`declaredValue`|`uint256`||
|`minLockDuration`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the created position NFT|
|`taxPaid`|`uint256`|The amount of tax paid for the position|


### startUnstaking

Starts the unstaking process for a position


```solidity
function startUnstaking(uint256 tokenId) external override nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|


### completeUnstaking

Completes the unstaking process for a position


```solidity
function completeUnstaking(uint256 tokenId) external override nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|


### updateWithdrawCooldown


```solidity
function updateWithdrawCooldown(uint256 tokenId, uint256 newCooldownEnd) external onlyGovernor;
```

### getUpfrontTaxCredit


```solidity
function getUpfrontTaxCredit(uint256 tokenId) external view returns (uint256);
```

### buyPosition

Buys a staking position


```solidity
function buyPosition(uint256 tokenId) external override nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT to buy|


### claimRewards

Claims rewards from a staking position


```solidity
function claimRewards(uint256 tokenId) external override nonReentrant returns (uint256 reward);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`reward`|`uint256`|The amount of rewards claimed|


### earned

Gets the earned rewards for a specific position


```solidity
function earned(uint256 tokenId) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of rewards earned|


### increaseAmount

Increases the amount of tokens staked in a position


```solidity
function increaseAmount(uint256 tokenId, uint256 additionalAmount, uint256 addtionalDeclaredValue)
    external
    override
    nonReentrant
    returns (uint256 depositFee);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|
|`additionalAmount`|`uint256`|The additional amount of tokens to stake|
|`addtionalDeclaredValue`|`uint256`|The additional declared value|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`depositFee`|`uint256`|taxPaid The amount of tax paid for the additional amount|


### cancelUnstaking

Cancels the unstaking process for a position


```solidity
function cancelUnstaking(uint256 tokenId) external override nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position NFT|


### splitPosition

Splits a position into two positions, sending the new position to a specified address


```solidity
function splitPosition(uint256 tokenId, uint256 splitRatio, address to)
    external
    override
    nonReentrant
    returns (uint256 newTokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the position to split|
|`splitRatio`|`uint256`|The ratio to split the position|
|`to`|`address`|The address to receive the new position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`newTokenId`|`uint256`|The ID of the newly created position|


### mergePositions

Merges two positions owned by the caller into a single position.


```solidity
function mergePositions(uint256 tokenId1, uint256 tokenId2)
    external
    override
    nonReentrant
    returns (uint256 mergedTokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId1`|`uint256`|The ID of the first position NFT (this one will survive).|
|`tokenId2`|`uint256`|The ID of the second position NFT (this one will be burned).|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`mergedTokenId`|`uint256`|The ID of the resulting merged position (equals tokenId1)|


### collectStreamingTax

Collects streaming tax from a position


```solidity
function collectStreamingTax(uint256 id) external override nonReentrant returns (uint256 tax, uint256 credit);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tax`|`uint256`|The amount of tax collected|
|`credit`|`uint256`|The amount of credit used|


### calculateStreamingTax

Calculates the streaming tax owed for a position


```solidity
function calculateStreamingTax(uint256 id) external view override returns (uint256 tax);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`id`|`uint256`|The ID of the position NFT|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tax`|`uint256`|The amount of tax owed|


### setUpfrontTaxCredit

Sets upfront tax credit for a position (governor only)


```solidity
function setUpfrontTaxCredit(uint256 tokenId, uint256 creditAmount) external override onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|
|`creditAmount`|`uint256`|The amount of upfront tax credit to set|


### overwriteVariables


```solidity
function overwriteVariables(
    uint256 _periodFinish,
    uint256 _rewardRate,
    uint256 _lastUpdateTime,
    uint256 _rewardPerTokenStored,
    uint256 _totalStaked
) external onlyGovernor;
```

### updateLastTaxDate


```solidity
function updateLastTaxDate(uint256[] memory tokenIds) external onlyGovernor;
```

### execute

Executes a call to an address with a value and data


```solidity
function execute(address _to, uint256 _value, bytes calldata _data) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_to`|`address`|The address to call|
|`_value`|`uint256`|The value to send|
|`_data`|`bytes`|The data to send|


### _cancelUnstaking

Cancels the unstaking process and resets cooldown _variables


```solidity
function _cancelUnstaking(uint256 tokenId) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|


### _claimRewards

Claims rewards for a position


```solidity
function _claimRewards(uint256 tokenId) internal returns (uint256 reward);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`reward`|`uint256`|The amount of rewards claimed|


### _update

Hooks into ERC721 transfers/mints/burns to keep trackingToken in sync.

*When a position NFT moves between addresses, burn tracking tokens from the sender and mint to the receiver
equivalent to the position.amount. Mints and burns keep their existing behaviour.*


```solidity
function _update(address to, uint256 tokenId, address auth) internal override returns (address from);
```

### _chargeDepositFee

Distributes the deposit fee to the operations treasury and protocol treasury


```solidity
function _chargeDepositFee(uint256 amount) internal returns (uint256 depositFee);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of RZR to distribute|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`depositFee`|`uint256`|The total amount of deposit fee paid|


### _updateReward

Updates the reward for a position


```solidity
function _updateReward(uint256 tokenId) internal whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|


### _baseURI

Returns the base URI for the NFT metadata


```solidity
function _baseURI() internal view virtual override returns (string memory baseURI);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`baseURI`|`string`|The base URI string|


### _calculateStreamingTaxRate

Calculates the streaming tax rate based on the declared value.


```solidity
function _calculateStreamingTaxRate(uint256 declaredValue) internal view returns (uint256 taxPerSecond);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`declaredValue`|`uint256`|The declared value of the position.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`taxPerSecond`|`uint256`|The streaming tax rate per second.|


### _calculateStreamingTax

Calculates the streaming tax owed for a position


```solidity
function _calculateStreamingTax(Position storage position) internal view returns (uint256 taxAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`position`|`Position`|The position to calculate tax for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`taxAmount`|`uint256`|The amount of tax owed|


### _collectStreamingTaxInternal

Internal function to collect streaming tax from a position


```solidity
function _collectStreamingTaxInternal(uint256 tokenId, Position storage position)
    internal
    returns (uint256 taxAmount, uint256 creditUsed);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|
|`position`|`Position`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`taxAmount`|`uint256`|The amount of tax collected|
|`creditUsed`|`uint256`||


### _setUpfrontTaxCreditInternal

Internal function to set upfront tax credit for a position


```solidity
function _setUpfrontTaxCreditInternal(uint256 tokenId, uint256 creditAmount) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The position ID|
|`creditAmount`|`uint256`|The amount of upfront tax credit to set|


### _calculateUpfrontTaxCredit

Calculates the upfront tax credit based on position amount, declared value, and tax rate


```solidity
function _calculateUpfrontTaxCredit(uint256 amount, uint256 declaredValue, uint256 taxPerSecond)
    internal
    pure
    returns (uint256 creditAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The position amount|
|`declaredValue`|`uint256`|The declared value|
|`taxPerSecond`|`uint256`|The tax rate to use for calculation (in basis points)|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`creditAmount`|`uint256`|The calculated upfront tax credit|


### _setVariables


```solidity
function _setVariables(Variables memory variables_) internal;
```

### _calculateUpfrontTaxCredit

Calculates the upfront tax credit using the current harberger tax rate


```solidity
function _calculateUpfrontTaxCredit(uint256 amount, uint256 declaredValue)
    internal
    view
    returns (uint256 creditAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The position amount|
|`declaredValue`|`uint256`|The declared value|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`creditAmount`|`uint256`|The calculated upfront tax credit|


