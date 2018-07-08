
## query

* blockchain, bitcoin, explorer

## article

* https://medium.com/@kaikun213/simple-ethereum-blockchain-explorer-part-1-f0cbd659eb0f

## link

### all

* https://www.cryptocompare.com/
  * walletのレビューとかもあって良い
* https://coinmarketcap.com/
* https://www.coingecko.com/en

### ethereum

* https://etherscan.io/
* https://www.etherchain.org/
  * https://github.com/gobitfly/etherchain-light
  * docker対応、良さげ
  * https://light.etherchain.org/
  * https://github.com/gobitfly/erc20-explorer
  * https://gnt.etherchain.org/

* https://ethplorer.io/
  * https://github.com/EverexIO/Ethplorer


* https://github.com/sthnaqvi/explorer
* https://github.com/etherparty/explorer

* https://github.com/carsenk/explorer
  * これはきちんと動く
  * `geth --rpc --rpcaddr localhost --rpcport 8545 --rpcapi "web3,eth" --rpccorsdomain "http://localhost:8000"`
  * rpccorsdomain設定必要
  * parity, ganache-cliでの利用も検討
  * いや、連携はできてなかった

* https://github.com/ethnamed/eth-explorer
  * よさそう？
  * 動くね
  * "rpcUrl" : "http://127.0.0.1:8545" に設定必要だけど
  * `ganache-cli --port=8545`
  * `geth --rpc --rpccorsdomain "http://127.0.0.1:8000"`
  * OK, done
  * 実際にtrffleで試してみる
  * truffle migrateの結果把握できる
  * ソース把握するのもいいかもしれない
  * 動くけど、reactとか使ってないので逆にわかりにくいｗ

### bitcoin