https://nucypher.readthedocs.io/en/latest/guides/installation_guide.html

https://pyumbral.readthedocs.io/en/latest/using_pyumbral.html#generate-an-umbral-key-pair

Instructions:
clone project @ `https://github.com/nucypher/nucypher`
cd to dev/docker 
docker-compose up --build
docker-compose run -p 10151:10151 nucypher-dev bash
nucypher ursula run --dev --federated-only --network devnet --teacher-uri 18.222.119.242:9151
open a tab in the browser `https://127.0.0.1:10151/status`