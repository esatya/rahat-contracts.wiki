This custom ERC20 tokens can be used by agency to create their own tokens for projects.
# Setup
This contract extends three standard contracts
- ERC20
- ERC20Snapshot
- ERC20Burnable

# Features
These are the important features added to default ERC20 contract

**Mint Token**
```sol
function mintERC20(address _address, uint256 _amount)
```

**Add Owner**

Adds owner who can mint new tokens. Usually wallet address from agency organization
```sol
function addOwner(address _account)
```

**Burn Token**


*for more documentation on ERC20, please visit [ERC20 - OpenZeppelin Docs](https://docs.openzeppelin.com/contracts/4.x/erc20)*