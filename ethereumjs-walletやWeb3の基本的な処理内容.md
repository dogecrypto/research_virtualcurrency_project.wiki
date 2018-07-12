## 概要

ethereumjs-walletやweb3の基本処理まとめ

* ERC20で基本的に利用する機能を紹介

### 利用するライブラリ

* https://github.com/ethereumjs/ethereumjs-wallet.git
* https://github.com/MetaMask/provider-engine
* https://github.com/ethereum/web3.js/

## 基本処理

### 各種インポート

事前準備

```javascript
import EthereumJsWallet from 'ethereumjs-wallet';
import Web3 from 'web3';
import ProviderEngine from 'web3-provider-engine';
import WalletSubprovider from 'web3-provider-engine/subproviders/wallet';
import ProviderSubprovider from 'web3-provider-engine/subproviders/provider';
```


### Walletの作成

Walletの作成とWallet関連の情報取得方法

```javascript

// wallet作成
const wallet = EthereumJsWallet.generate();

// walletのアドレス取得
wallet.getAddressString()

// walletのプライベートキー取得
wallet.getPrivateKey()

```

### Walletのインポート

private keyからのWalletのインポート

```javascript
const wallet = EthereumJsWallet.fromPrivateKey(Buffer.from(privateKey, 'hex'));
```

## ERC20関連処理

### ABI

* ERC20の各種処理をjsから呼び出すにはERC20のABIを利用する必要あり、ABIの内容は以下のようこんな感じ。

* 直接インポートする方法もあり

import { erc20Abi } from './erc20Abi';

```

```

### Web3インスタンスの作成方法

#### 利用するNetwork取得方法

* INFURAのAPI_KEYを取得して利用したほうがいいが、設定していなくても動く

```javascript
  static getWeb3HTTPProvider(network, INFURA_API_KEY = '') {
    switch (network) {
      case 'ropsten':
        return new Web3.providers.HttpProvider(
          `https://ropsten.infura.io/${INFURA_API_KEY}`,
        );
      case 'kovan':
        return new Web3.providers.HttpProvider(
          `https://kovan.infura.io/${INFURA_API_KEY}`,
        );
      case 'rinkeby':
        return new Web3.providers.HttpProvider(
          `https://rinkeby.infura.io/${INFURA_API_KEY}`,
        );
      default:
        return new Web3.providers.HttpProvider(
          `https://mainnet.infura.io/${INFURA_API_KEY}`,
        );
    }
  }
```

#### Web3インスタンスの作成

privatekey, networkからWeb3インスタンスを作成する方法

```javascript

  static getWeb3Instance(privatekey, network) {
    const wallet = this.getWallet();

    const engine = new ProviderEngine();

    engine.addProvider(new WalletSubprovider(EthereumJsWallet.fromPrivateKey(Buffer.from(privateKey, 'hex')), {}));
    engine.addProvider(new ProviderSubprovider(this.getWeb3HTTPProvider(network)));

    engine.start();

    const web3 = new Web3(engine);

    web3.eth.defaultAccount = wallet.getAddressString();

    return web3;
  }

```


### バランス取得

Ethereum

```javascript
  static getEthBalance(adress) {

    const web3 = new Web3(this.getWeb3HTTPProvider());

    return new Promise((resolve, reject) => {
      web3.eth.getBalance(address, (error, weiBalance) => {
        if (error) {
          reject(error);
        }

        const balance = weiBalance / Math.pow(10, 18);

        AnalyticsUtils.trackEvent('Get ETH balance', {
          balance,
        });

        resolve(balance);
      });
    });
  }
```

ERC20

```javascript
  static getERC20Balance(address, decimals) {
    const web3 = new Web3(this.getWeb3HTTPProvider());

    return new Promise((resolve, reject) => {
      web3.eth
        .contract(erc20Abi)
        .at(address)
        .balanceOf(walletAddress, (error, decimalsBalance) => {
          if (error) {
            reject(error);
          }

          const balance = decimalsBalance / Math.pow(10, decimals);

          resolve(balance);
        });
    });
  }
```

### シンボル取得

Ethereum

```javascript

```

ERC20


### それ以外のERC20関連処理

* 大体似てるので省略

## 外部APIの利用

* Etheploreを利用したトランザクション処理の取得

### link


* https://github.com/ELTCOIN/eltwallet
* https://github.com/ELTCOIN/eltwallet/blob/master/src/utils/wallet.js
  