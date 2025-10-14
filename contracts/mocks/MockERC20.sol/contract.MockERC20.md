# MockERC20
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/mocks/MockERC20.sol)

**Inherits:**
ERC20


## State Variables
### decimals_

```solidity
uint8 public decimals_ = 18;
```


## Functions
### constructor


```solidity
constructor(string memory _name, string memory _symbol) ERC20(_name, _symbol);
```

### mint


```solidity
function mint(address to, uint256 value) public virtual;
```

### setDecimals


```solidity
function setDecimals(uint8 _decimals) public virtual;
```

### decimals


```solidity
function decimals() public view override returns (uint8);
```

### burn


```solidity
function burn(address from, uint256 value) public virtual;
```

