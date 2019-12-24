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

![113](https://user-images.githubusercontent.com/54795179/71425140-1fe6d380-26a2-11ea-82b3-3f05580797d8.png)

Click “detail” on the right side, copy the save BYTECODE。

![114](https://user-images.githubusercontent.com/54795179/71425170-63414200-26a2-11ea-98a0-b7b923cd59e2.png)

# Create contract

Open ESTX Core wallet, go to “Smart Contracts” =》 “Create”, paste the BYTECODE.

![115](https://user-images.githubusercontent.com/54795179/71425269-1dd14480-26a3-11ea-8520-bd224b9fec75.png)

Click “Create” button, save the SenderAddress and ContractAddress for future using.

![115](https://user-images.githubusercontent.com/54795179/71425269-1dd14480-26a3-11ea-8520-bd224b9fec75.png)

Wait some time until the transaction get confirmed, and the contract is created successfully.

# Wallet usage

In ESTX Core wallet, go to “SRC Token” page and click “Add Token” button, input your SenderAddress, and choose SenderAddress as your Token Address, click “Confirm” button to get this done.

![116](https://user-images.githubusercontent.com/54795179/71425319-c089c300-26a3-11ea-9361-be50ac63ecc2.png)

If you cannot find the SenderAddress in the Token Address combobox, please send some ESTX coins to the SenderAddress and try again.

# Receive and send tokens

In “SRC Token” page, click to choose your token，the you can click the “Send” and “Receive” button below to receive and send tokens.

# IMPORTANT to know

A small amount of ESTX coins is needed to pay for the token sending gas fee, please ensure you have enough ESTX in the token binding address.
