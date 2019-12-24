# About SRC20
SRC20 is the implementation of a standard API for tokens within smart contracts on ESTX，basically it is the same as ERC20.

Methods and Events：

`function name() constant returns (string name)`

`function symbol() constant returns (string symbol)`

`function decimals() constant returns (uint8 decimals)`

`function totalSupply() constant returns (uint256 totalSupply)`

`function balanceOf(address _owner) constant returns (uint256 balance)`

`function transfer(address _to, uint256 _value) returns (bool success)`

`function transferFrom(address _from, address _to, uint256 _value) returns (bool success)`

`function approve(address _spender, uint256 _value) returns (bool success)`

`function allowance(address _owner, address _spender) constant returns (uint256 remaining)`

`event Transfer(address indexed _from, address indexed _to, uint256 _value)`

`event Approval(address indexed _owner, address indexed _spender, uint256 _value)`

# Implementation
One example offeres：SRC20Token, you can use this code to publish your token on ESTX.

In ,[SRC20token.sol](https://github.com/estxcoin/estcore/wiki/SRCToken.sol)、change name、symbol and total supply to your own preference.

![111](https://user-images.githubusercontent.com/54795179/71424846-eb254d00-269e-11ea-9928-ed4bbc5a236f.png)

# Deployment

Download the latest estxCore wallet from https://github.com/estxcoin/resources/releases.

Once finish，you should withdraw some ESTX coins to your wallet to pay for the gas fee.

Click Request payment to get your receive address.

![112](https://user-images.githubusercontent.com/54795179/71424912-b5349880-269f-11ea-8cc8-1bcc4d809996.png)

# Compile the code

Open https://ethereum.github.io/browser-solidity/ in your browser.

Click the “+” button on the top-right side，create new files SafeMath.sol and SRC20Token.sol, copy & paste your code here.

![113](https://user-images.githubusercontent.com/54795179/71425087-b49d0180-26a1-11ea-8344-9fb1e1156fe0.png)
