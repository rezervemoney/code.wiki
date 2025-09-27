# USDBond
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7ca82c12d6bab65a3aba9cc5a63c734b02bc25b9/contracts/core/usdr/USDBond.sol)

**Inherits:**
ERC4626Upgradeable, [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

A token that is locked for a period of time


## State Variables
### unlockTime
The time at which the token is unlocked


```solidity
uint256 public unlockTime;
```


### maxSupply
The max supply of the token

*maxSupply is set to 1e18 by default*


```solidity
uint256 public maxSupply;
```


## Functions
### initialize

Constructor


```solidity
function initialize(
    address _authority,
    string memory _name,
    string memory _symbol,
    IERC20 _underlying,
    uint256 _unlockTime,
    uint256 _maxSupply
) external initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_name`|`string`|The name of the token|
|`_symbol`|`string`|The symbol of the token|
|`_underlying`|`IERC20`|The underlying token|
|`_unlockTime`|`uint256`|The time at which the token is unlocked|
|`_maxSupply`|`uint256`||


### setMaxSupply

Set the max supply of the token

*This function is only callable by the guardian or governor*

*If the max supply is less than the current max supply, the function is only callable by the guardian or governor*

*If the max supply is greater than the current max supply, the function is only callable by the governor*


```solidity
function setMaxSupply(uint256 _maxSupply) public;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_maxSupply`|`uint256`|The new max supply|


### maxDeposit

Returns the maximum amount of the underlying asset that can be deposited into the Vault for the receiver,
through a deposit call.

*
- MUST return a limited value if receiver is subject to some deposit limit.
- MUST return 2 ** 256 - 1 if there is no limit on the maximum amount of assets that may be deposited.
- MUST NOT revert.*


```solidity
function maxDeposit(address) public view override returns (uint256);
```

### maxMint

Returns the maximum amount of the Vault shares that can be minted for the receiver, through a mint call.

*
- MUST return a limited value if receiver is subject to some mint limit.
- MUST return 2 ** 256 - 1 if there is no limit on the maximum amount of shares that may be minted.
- MUST NOT revert.*


```solidity
function maxMint(address) public view override returns (uint256);
```

### previewRedeem

Allows an on-chain or off-chain user to simulate the effects of their redeemption at the current block,
given current on-chain conditions.

*
- MUST return as close to and no more than the exact amount of assets that would be withdrawn in a redeem call
in the same transaction. I.e. redeem should return the same or more assets as previewRedeem if called in the
same transaction.
- MUST NOT account for redemption limits like those returned from maxRedeem and should always act as though the
redemption would be accepted, regardless if the user has enough shares, etc.
- MUST be inclusive of withdrawal fees. Integrators should be aware of the existence of withdrawal fees.
- MUST NOT revert.
NOTE: any unfavorable discrepancy between convertToAssets and previewRedeem SHOULD be considered slippage in
share price or some other type of condition, meaning the depositor will lose assets by redeeming.*


```solidity
function previewRedeem(uint256 shares) public view override returns (uint256 assets);
```

### previewWithdraw

Allows an on-chain or off-chain user to simulate the effects of their withdrawal at the current block,
given current on-chain conditions.

*
- MUST return as close to and no fewer than the exact amount of Vault shares that would be burned in a withdraw
call in the same transaction. I.e. withdraw should return the same or fewer shares as previewWithdraw if
called
in the same transaction.
- MUST NOT account for withdrawal limits like those returned from maxWithdraw and should always act as though
the withdrawal would be accepted, regardless if the user has enough shares, etc.
- MUST be inclusive of withdrawal fees. Integrators should be aware of the existence of withdrawal fees.
- MUST NOT revert.
NOTE: any unfavorable discrepancy between convertToShares and previewWithdraw SHOULD be considered slippage in
share price or some other type of condition, meaning the depositor will lose assets by depositing.*


```solidity
function previewWithdraw(uint256 assets) public view override returns (uint256 shares);
```

### maxWithdraw

Returns the maximum amount of the underlying asset that can be withdrawn from the owner balance in the
Vault, through a withdraw call.

*
- MUST return a limited value if owner is subject to some withdrawal limit or timelock.
- MUST NOT revert.*


```solidity
function maxWithdraw(address owner) public view override returns (uint256);
```

### maxRedeem

Returns the maximum amount of Vault shares that can be redeemed from the owner balance in the Vault,
through a redeem call.

*
- MUST return a limited value if owner is subject to some withdrawal limit or timelock.
- MUST return balanceOf(owner) if owner is not subject to any withdrawal limit or timelock.
- MUST NOT revert.*


```solidity
function maxRedeem(address owner) public view override returns (uint256);
```

### execute

Execute a function

*This function is only callable by the governor*


```solidity
function execute(address _to, bytes calldata _data) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_to`|`address`|The address of the function to execute|
|`_data`|`bytes`|The data to execute|


## Events
### MaxSupplySet
Event emitted when the max supply is set


```solidity
event MaxSupplySet(uint256 maxSupply);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`maxSupply`|`uint256`|The new max supply|

## Errors
### MaxSupplyExceeded
Error emitted when the max supply is exceeded


```solidity
error MaxSupplyExceeded(uint256 totalAssets, uint256 maxSupply);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`totalAssets`|`uint256`|The total assets|
|`maxSupply`|`uint256`|The max supply|

