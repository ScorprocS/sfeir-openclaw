# sfeir-ai-openclaw

## Setup
```console
chown -R 775 ./openclaw

cp .env.exemple .env

nano .env

docker compose run --rm openclaw-gateway openclaw onboard

docker compose up -d

```


## view logs
```console
docker compose logs -f openclaw-gateway
```
http://localhost:18789/#token=${OPENCLAW_GATEWAY_TOKEN}



## Chat
### Chat local
docker exec -it openclaw-gateway openclaw chat
### connecter à google chat ou telegram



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
