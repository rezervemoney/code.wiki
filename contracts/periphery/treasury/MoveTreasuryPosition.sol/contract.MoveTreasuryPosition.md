# MoveTreasuryPosition
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4d4c0b2ef7baba2bd023a0b55e1e26aba311ac06/contracts/periphery/treasury/MoveTreasuryPosition.sol)

**Author:**
RZR Protocol


## State Variables
### treasury

```solidity
address public treasury = address(0xe22e10f8246dF1f0845eE3E9f2F0318bd60EFC85);
```


### rzr

```solidity
IERC20 public rzr = IERC20(0xb4444468e444f89e1c2CAc2F1D3ee7e336cBD1f5);
```


### usdc

```solidity
IERC20 public usdc = IERC20(0x29219dd400f2Bf60E5a23d13Be72B486D4038894);
```


### safe

```solidity
address public safe = address(0x0E43DF9F40Cc6eEd3eC70ea41D6F34329fE75986);
```


### safePosition

```solidity
address public safePosition = address(0x0e43dF9f40cC6EeD3eC70eA41D6F34329FE75987);
```


### POOL

```solidity
IAavePool public immutable POOL = IAavePool(address(0x5362dBb1e601abF3a4c14c22ffEdA64042E5eAA3));
```


### evc

```solidity
IEVC public immutable evc = IEVC(0x4860C903f6Ad709c3eDA46D3D502943f184D4315);
```


### borrowVaultUsdc

```solidity
IEVault public immutable borrowVaultUsdc = IEVault(0x9CcF74E64922D8a48b87AA4200b7c27B2B1D860a);
```


### collateralVaultRzr

```solidity
IEVault public immutable collateralVaultRzr = IEVault(0x8c7a2C0729aFB927DA27D4C9aa172bc5A5FB12Bb);
```


### permit2

```solidity
IPermit2 public immutable permit2 = IPermit2(0xB952578f3520EE8Ea45b7914994dcf4702cEe578);
```


### usdcDebt

```solidity
IERC20 public immutable usdcDebt = IERC20(0x128aF623F7483B006FDfC7CC66BafCfde9121F9c);
```


### who

```solidity
address public who;
```


## Functions
### constructor


```solidity
constructor();
```

### executeOperation


```solidity
function executeOperation(address asset, uint256 amount, uint256 premium, address initiator, bytes calldata)
    external
    returns (bool);
```

### moveTreasuryPosition


```solidity
function moveTreasuryPosition() public;
```

### receive


```solidity
receive() external payable;
```

