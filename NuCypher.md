https://nucypher.readthedocs.io/en/latest/guides/installation_guide.html

https://pyumbral.readthedocs.io/en/latest/using_pyumbral.html#generate-an-umbral-key-pair

### Instructions for running a container connected to devnet:

clone project @ `https://github.com/nucypher/nucypher`

cd to dev/docker 

docker-compose up --build

docker-compose run -p 10151:10151 nucypher-dev bash

nucypher ursula run --dev --federated-only --network devnet --teacher-uri 18.222.119.242:9151

open a tab in the browser `https://127.0.0.1:10151/status`

## Steps

### Upload

Input label and optionally hash. Upload content file and convert to buffer.

Alice.derive_policy_pubkey(label[_hash]) => policy_encrypting_pubkey  one label per content item.

content Uploader creates an account - save eth address to a db.

An Uploader can then upload content to the FE, which sends to the server and then encrypts the content. Enrico(policy_pubkey, message) => { message_kit, signature } 

upload it to the storage ( AWS, IPFS, Swarm, ... ) 

IPFS.add(message_kit) => IPFS_hash 

Input price in Eth. ( Could later take input as USD and convert, or use Oracle in contract )

IPFS_hash, label, eth_address, price, and timestamp should be sent to the server and stored in the DB.

IPFS_hash, label, eth_address, and price should be sent to the contract.



### Purchase and Download

A buyer ( Bob ) also needs keys. UmbralPrivateKey.gen_key() x 2 = [ encrypting, signing ]

Check db with eth address and gen_key if none found. Save to db. Return to FE just for demo display

Purchase button sends { value: price } to contract function. This maps msg.sender to label and returns tx.

Tx to the FE fires requestPolicyFromServer(eth_address, label) => returns { treasure_map, policy_encrypting_pubkey, alice_signing_pubkey, label } 

To do this the server checks the contract(eth_address, label) => {true}, and checks the DB(eth_address) => { encrypting_key, signing_key }, then sends Alice.grant(encrypting_key, signing_key, label, m, n, exp_date) => returns request to FE.

Bob.join_policy(alice_signing_pubkey, label) - needed?

get content from IPFS => data_source

Bob.retrieve(label, message_kit, data_source, alice_verifying_key) - from NuCypher code

* signature = datasource_signing_pubkey
Bob.retrieve(label, message_kit, datasource_signing_pubkey, alice_signing_pubkey, policy_encrypting_pubkey) - from NuCypher docs

not sure which is correct