# MockPermissionedERC20
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/mocks/MockPermissionedERC20.sol)

**Inherits:**
ERC20, [IPermissionedERC20](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IPermissionedERC20.sol/interface.IPermissionedERC20.md)

A mock permissioned ERC20 token for testing


## State Variables
### authorizedMinters

```solidity
mapping(address => bool) public authorizedMinters
```


### authorizedBurners

```solidity
mapping(address => bool) public authorizedBurners
```


## Functions
### constructor


```solidity
constructor(string memory name, string memory symbol) ERC20(name, symbol);
```

### addMinter

Add an authorized minter


```solidity
function addMinter(address minter) external;
```

### addBurner

Add an authorized burner


```solidity
function addBurner(address burner) external;
```

### removeMinter

Remove an authorized minter


```solidity
function removeMinter(address minter) external;
```

### removeBurner

Remove an authorized burner


```solidity
function removeBurner(address burner) external;
```

### mint

Mint tokens (only authorized minters)


```solidity
function mint(address to, uint256 amount) external override;
```

### burn

Burn tokens (only authorized burners)


```solidity
function burn(address from, uint256 amount) external override;
```

### transferPermissioned

Transfer tokens with permission (only authorized contracts)


```solidity
function transferPermissioned(address from, address to, uint256 amount) external override;
```

