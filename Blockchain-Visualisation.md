A decentralized platform web application based on the Ethereum blockchain, a block explorer of the Ethereum blockchain, and it contains the same functions as in the Dapp. By using programmed smart contracts, it ensures privacy(personal medical data) and there is no cheating on the platform, third party is restricted from viewing the content of the NFT tokens.

Besides, it allows users to check on their own NFT tokens, and easily search and browse the transactions and blocks. It can provide information about each transaction, such as the hash, timestamp, transaction event and token ownership. Additionally, it will display the addresses of both the sender and receiver in each transaction, which secures authenticity on the blockchain.

### Setup and Installation

To install IPFS, enter these commands:
```
wget https://dist.ipfs.tech/kubo/v0.17.0/kubo_v0.17.0_linux-amd64.tar.gz
tar -xvzf kubo_v0.17.0_linux-amd64.tar.gz

cd kubo
sudo bash install.sh
```
[Download Ganache](https://trufflesuite.com/ganache/) by clicking the Download button, or browse all [Ganache Releases](https://github.com/trufflesuite/ganache-ui/releases) to choose the version and appropriate binary for your OS:
- Windows: Ganache-*.appx
- Mac: Ganache-*.dmg
- Linux: ganache-*.AppImage

To start IPFS:
```
ipfs init
ipfs daemon
```
To start Ganache, create a workspace

<img src="https://trufflesuite.com/img/docs/ganache/ganache-home-empty.png" width="400" height="250">

### Run application
To start application:
```
python3 EthereumProject/App/connection/connection.py
```
### Main page
<img width="400" height="250" alt="螢幕截圖 2022-12-11 下午2 21 18" src="https://user-images.githubusercontent.com/70948419/206906752-6e8652bd-643c-42ce-9dfa-b78f598ee205.png">





