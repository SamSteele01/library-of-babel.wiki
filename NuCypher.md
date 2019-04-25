https://nucypher.readthedocs.io/en/latest/guides/installation_guide.html

https://pyumbral.readthedocs.io/en/latest/using_pyumbral.html#generate-an-umbral-key-pair

### Instructions for running a container connected to devnet:

clone project @ `https://github.com/nucypher/nucypher`

cd to dev/docker 

docker-compose up --build

docker-compose run -p 10151:10151 nucypher-dev bash

nucypher ursula run --dev --federated-only --network devnet --teacher-uri 18.222.119.242:9151

open a tab in the browser `https://127.0.0.1:10151/status`

### Steps

content uploader ( Alice[n] ) creates an account. see `/examples/heartbeat_demo/alicia.py` Should save config to a db.

Alice[n] can then upload content. Each upload creates a label, then a pubkey, then encrypts the content ( Enrico ) and uploads it to the storage ( AWS, IPFS, Swarm, ... )

A buyer ( Bob ) also needs keys. Should require an account. Could also create at purchasing. 

F.E. 'purchase' -> metamask or fortmatic -> writes to contract state and returns tx. UI changes.

F.E. 'download' { buyer_pubkey, contentID } -> server checks the contract then pulls Alice[n] policy, 