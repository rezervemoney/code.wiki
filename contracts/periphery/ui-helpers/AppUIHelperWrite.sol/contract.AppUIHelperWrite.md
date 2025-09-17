# AppUIHelperWrite
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/684d533d5e2d9d7fd83925283648c8a02aa3225f/contracts/periphery/ui-helpers/AppUIHelperWrite.sol)

**Inherits:**
[AppUIHelperBase](/contracts/periphery/ui-helpers/AppUIHelperBase.sol/abstract.AppUIHelperBase.md)

**Author:**
RZR Protocol


## Functions
### constructor


```solidity
constructor(InitParams memory params) AppUIHelperBase(params);
```

### claimAllRewards

Claim all rewards for a staking position


```solidity
function claimAllRewards(address user) external returns (uint256 amount);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of rewards claimed|


### claimAllInterestAndMerklRewards

Claim all rewards for a convertible position


```solidity
function claimAllInterestAndMerklRewards(address user, bool unwrap4626, bytes memory merkleProofs)
    external
    returns (uint256 amount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The user to claim rewards for|
|`unwrap4626`|`bool`||
|`merkleProofs`|`bytes`|The merkle proofs for the rewards|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of rewards claimed|


### zapAndBuyConvertible

Zaps and buys a bond


```solidity
function zapAndBuyConvertible(OdosParams memory odosParams, ConvertibleParams memory convertibleParams)
    external
    payable
    returns (
        uint256 tokenId,
        uint256 conversionPrice,
        uint256 conversionAmount,
        uint256 fixedInterestRate,
        uint256 fixedInterestRateAmount,
        uint256 stakingPower
    );
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|
|`convertibleParams`|`ConvertibleParams`|The parameters for the convertible|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the created convertible position NFT|
|`conversionPrice`|`uint256`|The price of the convertible|
|`conversionAmount`|`uint256`|The amount of RZR tokens convertible|
|`fixedInterestRate`|`uint256`|The fixed interest rate per second|
|`fixedInterestRateAmount`|`uint256`|The fixed interest rate amount|
|`stakingPower`|`uint256`||


### zapIntoBond

Zaps and deposits into a bond


```solidity
function zapIntoBond(
    OdosParams memory odosParams,
    bytes8 referralCode,
    IERC20 zapAsset,
    IERC4626 bond,
    uint256 minPayout
) external payable returns (uint256 payout);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|
|`referralCode`|`bytes8`||
|`zapAsset`|`IERC20`|The asset to zap into the bond|
|`bond`|`IERC4626`|The bond to deposit into|
|`minPayout`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`payout`|`uint256`|The amount of payout tokens received|


### zapIntoLST

Zaps and deposits into the LST


```solidity
function zapIntoLST(OdosParams memory odosParams, bytes8 referralCode, address destination, uint256 minMinted)
    external
    payable
    returns (uint256 minted);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|
|`referralCode`|`bytes8`|The referral code to use|
|`destination`|`address`|The destination address|
|`minMinted`|`uint256`|The minimum amount of tokens minted|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`minted`|`uint256`|The amount of tokens minted|


### zapAndStake

Zaps and stakes the given token amount


```solidity
function zapAndStake(OdosParams memory odosParams, StakeParams memory stakeParams, uint256 minStaked)
    external
    payable
    returns (uint256 tokenId, uint256 taxPaid, uint256 amountStaked, uint256 amountDeclared);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|
|`stakeParams`|`StakeParams`|The parameters for the stake|
|`minStaked`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the created stake position NFT|
|`taxPaid`|`uint256`|The amount of tax paid|
|`amountStaked`|`uint256`|The amount of app tokens staked|
|`amountDeclared`|`uint256`|The amount of app tokens declared|


### zapAndStakeAsPercentage

Zaps and stakes the given token amount as a percentage of the app token balance


```solidity
function zapAndStakeAsPercentage(OdosParams memory odosParams, StakeParams memory stakeParams, uint256 minStaked)
    external
    payable
    returns (uint256 tokenId, uint256 taxPaid, uint256 amountStaked, uint256 amountDeclared);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|
|`stakeParams`|`StakeParams`|The parameters for the stake|
|`minStaked`|`uint256`|The minimum amount of app tokens staked|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The ID of the created stake position NFT|
|`taxPaid`|`uint256`|The amount of tax paid|
|`amountStaked`|`uint256`|The amount of app tokens staked|
|`amountDeclared`|`uint256`|The amount of app tokens declared|


### estimateZapOutput

Estimates the output of a zap

*This function does not perform the zap, it only estimates the output. Use as a static call.*


```solidity
function estimateZapOutput(OdosParams memory odosParams, address tokenOut) external payable returns (uint256 output_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|
|`tokenOut`|`address`|The token to estimate the output for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`output_`|`uint256`|The estimated output|


### estimateBondOutput

Estimates the output of a bond

*This function does not perform the bond, it only estimates the output. Use as a static call.*


```solidity
function estimateBondOutput(address tokenIn, uint256 amountIn, uint256 bondId)
    external
    view
    returns (uint256 output_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenIn`|`address`|The token to estimate the output for|
|`amountIn`|`uint256`|The amount of token to estimate the output for|
|`bondId`|`uint256`|The ID of the bond to estimate the output for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`output_`|`uint256`|The estimated output|


### _purgeAll

Purges all tokens from the contract


```solidity
function _purgeAll(OdosParams memory odosParams) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|


### _purge

Purges the given token


```solidity
function _purge(address token) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token to purge|


### _performZap

Prepares the zap for the given token and odos data


```solidity
function _performZap(OdosParams memory odosParams) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`odosParams`|`OdosParams`|The parameters for the zap|


### receive


```solidity
receive() external payable;
```

## Structs
### OdosParams

```solidity
struct OdosParams {
    address tokenIn;
    uint256 tokenAmountIn;
    address odosTokenIn;
    uint256 odosTokenAmountIn;
    bytes odosData;
}
```

### ConvertibleParams

```solidity
struct ConvertibleParams {
    uint256 amount;
    uint256 lockDuration;
    bool stakeInto4626;
}
```

### StakeParams

```solidity
struct StakeParams {
    uint256 amountDeclared;
    uint256 amountDeclaredAsPercentage;
    bytes8 referralCode;
}
```

