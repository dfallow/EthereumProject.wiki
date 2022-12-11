# Project Overview
Creating solutions for the secure transfer and management of medical data using the Ethereum Blockchain to manage ownership of digital twins and patient data. This project aims at creating the framework for the following processes:

1. Doctors can register patients and assign medical machines to them
2. The machine produces data files which are first stored on IPFS
3. NFTs are created for both medical data and machine on the Blockchain

## IPFS

IPFS is a peer-to-peer hypermedia protocol, which we are using to store data because it is secure.

Files uploaded to IPFS are assigned a cryptographic hash value, which is unique to that file. If the same file is again uploaded the returned has value will be the same, as the contents of the file are identical. If the data stored is modified in any way the hash value will be altered, making data tampering very difficult. Hence these cryptographic hashes create security for our data. Another benefit of IPFS is that having access to the hash value allows a user to view only that file (or directory) associated with the hash, it does not allow the user to view any other files that are stored in the system, essentially restricting their access to files they do not own.

To install IPFS, enter these commands:
```
wget https://dist.ipfs.tech/kubo/v0.17.0/kubo_v0.17.0_linux-amd64.tar.gz
tar -xvzf kubo_v0.17.0_linux-amd64.tar.gz

cd kubo
sudo bash install.sh
```

To start IPFS:
```
ipfs init
ipfs daemon
```

## Smart Contracts
A smart contract is a program that is deployed to the Ethereum blockchain and gets automatically executed as code on a the blockchain. 
Our contracts follow [OpenZeppelin ERC721 Non-Fungible Token Standard](https://eips.ethereum.org/EIPS/eip-721). This ensures that the minted tokens represent a unique set of data.

The project uses 4 contracts:

 - Machine contract
 - Data contract
 - Prescription contract
 - Patient contract
 
### Machine contract
This contract is used to register new medical machines. 
The contract is deployed to the blockchain by the machine manufacturer who then also registers the machines by minting machine non-fungible tokens (NFTs). Once the machines are provided to hospitals/doctors, their ownership can be transferred to a particular doctor. That doctor then has the right to transfer machine ownership further.
Currently, the information that is stored about a machine is any file related to the machine (e.g. photo, certificate, etc.). That file is stored on IPFS and the link to the IPFS file location is set as an NFT token URI. 

### Data contract
This contract is used to save machine-produced medical data on the blockchain by minting that data to NFTs. The contract is deployed once by the patient. Data NFTs are minted by the patient as well, which ensures that the patient has full control of the data. The doctor that is associated with the patient also has the possibility to view data, however, only the patient can transfer data token ownership to a third party.

Data NFT minting process:

 1. Each data file is uploaded to IPFS which returns a content identifier (CID) by which the file can be located on IPFS.
 2. CID together with additional information (machine token ID, prescription token ID) is added to a metadata JSON file that is uploaded to IPFS again. 
 3. The returned metadata IPFS CID is then formatted into a URL
 4. The metadata URL is then set as data NFT URI and is only visible to the patient and the doctor. If the patient has transferred NFT ownership to a third party, they can also see the URI.

### Prescription contract
This contract is used to issue new prescriptions to doctor's patients. The contract is deployed by the doctor once per patient. Prescription NFTs are minted and owned by the doctor.
In this project, a prescription is simply some file with prescription information that is stored on IPFS. By issuing a new prescription, a doctor is able to reference a machine token (that they own). This means that once the prescription is minted into an NFT, the machine token ownership can be transferred to the patient that the machine is prescribed to. The patient is then able to use that machine and have it produce data. 

### Patient contract
The patient contract serves as a doctor's patient registry. This contract currently is deployed to the blockchain once per doctor by the doctor. The contract stores information about the patient:

 - patient account address
 - patient data contract address
 - patient prescription contract address

This information allows us to ensure that we do not deploy multiple data and prescription contracts for the same doctor-patient pair. 
This contract currently doesn't mint any NFTs, however, it is a viable and easy-to-implement option if needed, since the contract follows ERC721 standard.

### Summary
| Contract type | Contract deployment                     | Contract ownership            | NFTs                                                                                                                                                     | Data access                                                                                                                                                                                              |
|---------------|-----------------------------------------|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Machine       | Deployed once per machine manufacturer  | Owned by machine manufacturer | Minted by the manufacturer. Ownership transferred to the doctor. Once a new prescription is issued, machine NFT ownership is transferred to the patient. | Token URI only visible to token owner.                                                                                                                                                                   |
| Data          | Deployed once per patient               | Owned by the patient          | Minted and owned by the patient. Patient has the possibility to transfer NFT ownership to a third party.                                                 | Token URI only visible to the patient that owns the contract, the doctor associated with the patient. In cases where NFT ownership was transferred to a third party, they also have access to token URI. |
| Prescription  | Deployed once per patient by the doctor | Owned by the doctor           | Minted and owned by the doctor. Ownership can be transferred to another doctor.                                                                          | Token URI visible to the doctor and the patient to which the prescription was issued.                                                                                                                    |
| Patient       | Deployed once per doctor by the doctor  | Owned by the doctor           | Not minted.                                                                                                                                              | Data (in a form of an array stored on the contract) can be only accessed by the doctor.                                                                                                                  |