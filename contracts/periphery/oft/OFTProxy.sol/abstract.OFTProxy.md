# OFTProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/periphery/oft/OFTProxy.sol)

**Inherits:**
[OFTCoreProxy](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/oft/OFTCoreProxy.sol/abstract.OFTCoreProxy.md), ERC20Upgradeable

OFT is an ERC-20 token that extends the functionality of the OFTCore contract.


## Functions
### __OFTProxy_init

Constructor for the OFT contract.


```solidity
function __OFTProxy_init(string memory _name, string memory _symbol, address _lzEndpoint, address _delegate)
    internal
    onlyInitializing;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_name`|`string`|The name of the OFT.|
|`_symbol`|`string`|The symbol of the OFT.|
|`_lzEndpoint`|`address`|The LayerZero endpoint address.|
|`_delegate`|`address`|The delegate capable of making OApp configurations inside of the endpoint.|


### token

Retrieves the address of the underlying ERC20 implementation.

In the case of OFT, address(this) and erc20 are the same contract.


```solidity
function token() public view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the OFT token.|


### approvalRequired

Indicates whether the OFT contract requires approval of the 'token()' to send.

In the case of OFT where the contract IS the token, approval is NOT required.


```solidity
function approvalRequired() external pure virtual returns (bool);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|requiresApproval Needs approval of the underlying token implementation.|


### _debit

Burns tokens from the sender's specified balance.


```solidity
function _debit(address _from, uint256 _amountLD, uint256 _minAmountLD, uint32 _dstEid)
    internal
    virtual
    override
    returns (uint256 amountSentLD, uint256 amountReceivedLD);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_from`|`address`|The address to debit the tokens from.|
|`_amountLD`|`uint256`|The amount of tokens to send in local decimals.|
|`_minAmountLD`|`uint256`|The minimum amount to send in local decimals.|
|`_dstEid`|`uint32`|The destination chain ID.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amountSentLD`|`uint256`|The amount sent in local decimals.|
|`amountReceivedLD`|`uint256`|The amount received in local decimals on the remote.|


### _credit

Credits tokens to the specified address.

_srcEid The source chain ID.


```solidity
function _credit(
    address _to,
    uint256 _amountLD,
    uint32 /*_srcEid*/
)
    internal
    virtual
    override
    returns (uint256 amountReceivedLD);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_to`|`address`|The address to credit the tokens to.|
|`_amountLD`|`uint256`|The amount of tokens to credit in local decimals.|
|`<none>`|`uint32`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amountReceivedLD`|`uint256`|The amount of tokens ACTUALLY received in local decimals.|


