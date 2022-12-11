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

[Dapp functions](https://github.com/dfallow/EthereumProject/wiki/Dapps#dapp-1---registermachinepy)
- Register a machine(for manufacturer)
- Patient Registration
- Issue prescriptions
- Store machine data

### Blockchain Explorer

<img width="400" height="250" src="https://user-images.githubusercontent.com/70948419/206907198-0e8f8965-4282-4847-aa0f-87a0a4b67261.png">

1. Display all the valid transaction history on the blockchain
  - Each row will show the transaction hash, event, block number, age, sender and receiver
  - Click the transaction hash to view the transaction details

<img width="400" height="250" src="https://user-images.githubusercontent.com/70948419/206907602-babe65bc-953b-4a6d-ae76-82aeca2da3b4.png">

2. Display all the information of a single transaction
  - Provide all the details of this single transaction
  - Click the contract address to view all the transaction history of the contract address

### Check Your NFT

<img width="450" height="250" src="https://user-images.githubusercontent.com/70948419/206909151-da905cd7-164e-4020-8997-899b8b4ec255.png">

1. Login
  - Login with different account to view the own tokens and account's activity from different perspective

<img width="450" height="250" src="https://user-images.githubusercontent.com/70948419/206909234-76331097-6467-4553-8c48-1a1248ec6cdf.png">


2. Collection
  - View all the tokens that current user owns
  - Click the token to view the information and activity of the selected token

<img width="450" height="250" src="https://user-images.githubusercontent.com/70948419/206909237-c6c678a2-35ec-49d9-8917-215b37750d81.png">


3. Activity
  - View all the activity(Mint, Transfer) related to the user

<img width="450" height="250" src="https://user-images.githubusercontent.com/70948419/206909242-69655411-dc4d-42c7-bb9e-631d5f0d9345.png">

4. Token details
 - View all the information related the token, such as owner address, token id and previous transaction history

