# Protection des données massives 

Nicolas H ; O A ; E W

## Installation (WSL / Linux)

```bash
sudo apt update && sudo apt install -y python3-venv unzip
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name projet-cyber --display-name "Python (projet-cyber)"
```

## Il faut installer soit même le dataset et le dézipper via le lien du sujet : 

Le jeu de données et l'article asso cié sont accessibles à l'adresse :
https://ieee-dataport.org/open-access/hardware-loop-water-distribution-testbed-wdt-dataset-cyber-physical-security-testing
ou
https://filesender.renater.fr/?s=download&token=ec927446-99a3-4a67-a63f-a55b1e7de877
