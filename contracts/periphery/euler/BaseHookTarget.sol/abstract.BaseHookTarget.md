# BaseHookTarget
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/74fcb7c1a91758c9904b48216e5d7163a5901d10/contracts/periphery/euler/BaseHookTarget.sol)

**Inherits:**
IHookTarget

**Author:**
Euler Labs (https://www.eulerlabs.com/)

Base contract for hook targets associated with the vaults deployed by the EVK factory.

**Note:**
security-contact: security@euler.xyz


## State Variables
### eVaultFactory
The EVault factory contract.


```solidity
GenericFactory public immutable eVaultFactory;
```


## Functions
### constructor

Constructor


```solidity
constructor(address _eVaultFactory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eVaultFactory`|`address`|The address of the EVault factory contract which deployed the vaults associated with this hook target.|


### isHookTarget

If given contract is a hook target, it is expected to return the bytes4 magic value that is the selector
of this function

*This function returns the expected magic value only if the caller is a proxy deployed by the recognized
EVault factory.*


```solidity
function isHookTarget() external view override returns (bytes4);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes4`|The bytes4 magic value (0x87439e04) that is the selector of this function|


### _msgSender

Retrieves the message sender in the context of the calling vault.

*If the caller is a vault deployed by the recognized EVault factory, this function extracts the target
contract address from the calldata. Otherwise, it returns the original caller.*


```solidity
function _msgSender() internal view virtual returns (address msgSender);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`msgSender`|`address`|The address of the message sender.|


