# IAccessControlEnumerable
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/interfaces/IAccessControlEnumerable.sol)

External interface of AccessControlEnumerable declared to support ERC165 detection.


## Functions
### getRoleMember

Returns one of the accounts that have `role`. `index` must be a
value between 0 and [getRoleMemberCount](//home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAccessControlEnumerable.sol/interface.IAccessControlEnumerable.md#getrolemembercount), non-inclusive.
Role bearers are not sorted in any particular way, and their ordering may
change at any point.
WARNING: When using [getRoleMember](//home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAccessControlEnumerable.sol/interface.IAccessControlEnumerable.md#getrolemember) and [getRoleMemberCount](//home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAccessControlEnumerable.sol/interface.IAccessControlEnumerable.md#getrolemembercount), make sure
you perform all queries on the same block. See the following
for more information.


```solidity
function getRoleMember(bytes32 role, uint256 index) external view returns (address);
```

### getRoleMemberCount

Returns the number of accounts that have `role`. Can be used
together with [getRoleMember](//home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAccessControlEnumerable.sol/interface.IAccessControlEnumerable.md#getrolemember) to enumerate all bearers of a role.


```solidity
function getRoleMemberCount(bytes32 role) external view returns (uint256);
```

