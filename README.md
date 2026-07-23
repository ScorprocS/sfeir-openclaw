# sfeir-ai-openclaw
## KEY
### Claude 
https://platform.claude.com/docs/en/get-api-key
### Gemini
https://ai.google.dev/gemini-api/docs/api-key
### BRAVE API KEY 
https://app.tavily.com/home

## Setup
```console
chown -R 775 ./openclaw

cp .env.exemple .env

nano .env



docker compose run --rm openclaw-gateway openclaw onboard

docker compose up -d


docker exec -it openclaw-gateway node dist/index.js onboard 
```


## view logs
```console
docker compose logs -f openclaw-gateway

docker compose exec openclaw-gateway openclaw gateway status
```
http://localhost:18789/#token=${OPENCLAW_GATEWAY_TOKEN}



## Chat
### Chat local
docker exec -it openclaw-gateway openclaw chat
### connecter à google chat ou telegram



## Agents
### Add agents
docker exec -it openclaw-gateway openclaw agents add agent_name

## Subject
### Delivery
Agent analyse: Analyse la US, comprends le besoin et génère les specs
Outils: JIRA
Agent dev: Produit le code, exécute les tests puis créer la PR
Outils: Github
Agent review: Revoit la PR et fais des remarques qui seront corrigés par le dev
Outils: Github
Agent doc: génère une documentation 
Outils: Confluence

### Veille & Contenu
Agents de collecte et trie: surveille des flux, aggrège les sources, mets à jour le calendrier des publications
Outils: Recherche Web, Flux RSS
Agents de publication: synthétise et plublie la newsletter du jour.
Outils: Mail
### Investigation d'incident
Agent Agrégateur: collecte les stack traces, filtre et retrace la chronologie
Outils: ELK, prometheus
Agent d'Investigation: Croise les logs et le code
Outils: Github, Recherche web
Agent Fixer: génère un rapport et fais une PR
Outils: Github

### Vulnerability check & fix
Agent veilleur: surveille les alertes CVE
Outils: Analyse(Owasp / trivy / snyk), OpenCVE notification via Webhook ou Mail
Agent analyse d’impact: évalue l’exposition
Outils: Recherche web, Github
Agent patcher: met à jour la dépendance et fait une PR puis notifie le dev.
Outils: Github, Gmail


### Tri de candidatures et préparation d'entretiens
Agent Filtre: Analyse et filtre les CV reçu en fonction des exigences
Outils: Dossier de CV
Agent Vérificateur: croise les informations des CV avec Linkedin, portfolio …
Outils: Recherche web, Dossier CV
Agent Intervieweur: Génère des questions et prépare l’entretien 
Outils: Google Docs


## Troobleshooting
### http://localhost:18789/ innaccessible 
vérifier openclaw.json     "bind": "lan",

 "gateway": {
    "mode": "local",
    "auth": {
      "mode": "token",
      "token": "your-generated-secure-token-here"
    },
    "port": 18789,
    "bind": "lan",
    "tailscale": {
      "mode": "off",
      "resetOnExit": false
    },
    "controlUi": {
      "allowInsecureAuth": true
    },

    chmod -R 700 openclaw/

    docker exec -it openclaw-gateway chmod -R 700 /home/node/.openclaw
    docker exec -it openclaw-gateway chmod -R 700 /home/node/.openclaw/agents/main/agent

     docker exec -it openclaw-gateway openclaw doctor --fix

     
     icacls "D:\projets\sfeir-openclaw\openclaw" /reset /T
     takeown /F "D:\projets\sfeir-openclaw\openclaw" /R /A /D Y
icacls "D:\projets\sfeir-openclaw\openclaw" /inheritance:r /T
icacls "D:\projets\sfeir-openclaw\openclaw" /grant:r "%USERNAME%":(OI)(CI)F /T


si ca marche toujours pas utiliser les volumes
docker volume rm sfeir-openclaw_openclaw_config

docker cp openclaw-gateway:/home/node/.openclaw/openclaw.json ./openclaw.json
docker cp ./openclaw.json openclaw-gateway:/home/node/.openclaw/openclaw.json