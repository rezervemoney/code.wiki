# MockERC20
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/mocks/MockERC20.sol)

**Inherits:**
ERC20


## State Variables
### decimals_

```solidity
uint8 public decimals_ = 18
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

