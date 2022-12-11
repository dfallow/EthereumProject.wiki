Applications that show individual sections of functionality. Each application uses Tkinter for a functional UI that is used for deploy contracts, store data, mint NFTs, or retrieved transaction history from the blockchain.

### Setup

* run the command
```
sudo python3 setup.py install
```
* All dapps are located in /EthereumProject/dapps/
* Dapp functionality is contained within a library located in /EthereumProject/library/

### Dapp 1 - registerMachine.py

<img src="https://github.com/dfallow/EthereumProject/blob/main/Screenshots/Daap1.png" width="400" height="250">

1. Run File
   - Console will show a list of account addresses to use (they are the same as the ones in Ganache workspace)
2. Deploy/Transfer Contract
   - Input account address for the manufacturer -> they deploy the contract on the blockchain
   - Deploy contract before continuing
   - After that transferring of contract ownership is done using the same input field
3. Register Machine -> Create/Mint Machine NFT
   - Enter path to the file you are associating the machine with
   - Click "Register Machine"
	   - This will upload machine file to IPFS and mint an NFT associated to it to the blockchain
   - Information shows on right side and in console
4. Transfer Token/NFT ownership
   - Enter account address of the new NFT owner
   - Enter Token ID
   - Click "Transfer Token"

### Dapp 2 - createPrescription.py

<img src="https://github.com/dfallow/EthereumProject/blob/main/Screenshots/Daap2.png" width="400" height="250">

1. Run the file
   - Console will show a list of account addresses to use
2. Deploy Contract
   - Enter Patient Account address  -> Deploys/Owns the contract
   - Enter Doctor Account address -> Associated with the Contract/Patient
   - Click "Deploy Contract"
3. Create Prescription NFT
   - Enter path to the file containing prescription information
   - Enter Machine Token ID -> The machine NFT that the prescription is registered to
   - Click "Create Prescription"
	   - This will upload prescription file to IPFS and mint an NFT associated to it to the blockchain


### Dapp 3 - uploadMachineFiles.py

<img src="https://github.com/dfallow/EthereumProject/blob/main/Screenshots/Daap3.png" width="400" height="250">

1. Run the file
   - Console will show a list of account addresses to use
2. Deploy Contract
   - Enter Patient Account address -> Deploys/Owns their own contract/files
   - Enter Doctor Account address -> Associated with Patient
3. Upload Files
   - Enter Machine Hash -> Reference to file location on IPFS (CID)
   - Enter Machine Token ID -> The machine which produces these files
   - Enter Prescription Token ID -> The Prescription NFT that is associated with the Machine producing the data files
   - Enter path to directory containing files to upload (e.g. ../path/to/dir/ )
   - Click "Upload Files"
	   - This will upload files to IPFS and mint NFTs for each of them
4. Transfer Contract ownership
   - Enter account address to transfer the ownership of contract to
5. Transfer NFT ownership
   - Enter the account address of the new owner
   - Enter a select number of NFT Token IDs to transfer to the account (e.g. 1,3,6 )  
   - Click "Transfer NFTs"
   

### Dapp 4 - addNewPatient.py

<img src="https://github.com/dfallow/EthereumProject/blob/main/Screenshots/Daap4.png" width="200" height="300">

1. Run the file
   - Console will show a list of account addresses to use
2. Deploy Contract
   - Enter Doctor Account address -> Deploys/owns Contract
   - Click "Deploy Contract"
3. Add Patient
   - Enter Patient Account address -> Patient is associated with this Doctor
   - Click "Add New Patient"
	   - This will check whether patient account address is already registered
		   - If yes, it will return data contract and prescription contract addresses on the blockchain associated with this patient
		   - If no, new data and prescription contracts will be deployed to the blockchain and their addresses will be returned

### Dapp 5 - getContractNFTs.py

<img src="https://github.com/dfallow/EthereumProject/blob/main/Screenshots/Daap5.png" width="400" height="250">

1. Run the file
2. Select contract type
3. Click "Get Contract History"
4. History for that contract appears in the text box