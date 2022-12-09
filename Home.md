Welcome to the EthereumProject wiki!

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