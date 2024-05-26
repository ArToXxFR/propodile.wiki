# Mise en production

## Déployer en production

### Prérequis

- Docker (19.03.0+)

Après l'installation et la configuration de docker, il est d'abord nécessaire de cloner le projet sur le serveur de production :

```bash
git clone git@github.com:ArToXxFR/propodile.git
cd propodile/
```

Copier ensuite le fichier `.env.example` en `.env`

```bash
cp .env.example .env
```

Modifier le fichier .env avec les informations de production

Example :

```.env
APP_DOMAIN=propodile.cuny.engineer

DB_USERNAME=lola
DB_PASSWORD=ROFJ17u70hIOGn7 #Le mot de passe est à titre d'exemple
```

Il est également nécessaire de configurer le serveur de mail pour pouvoir inviter des gens au projet ou demander à rejoindre un projet

```env
MAIL_MAILER=mailjet
MAIL_USERNAME=****
MAIL_PASSWORD=****
MAIL_FROM_ADDRESS=noreply@cuny.engineer
MAIL_FROM_NAME=Propodile

MAILJET_APIKEY=****
MAILJET_APISECRET=****
```

Lancer ensuite les conteneurs docker pour la production

```bash
docker compose up --build -d
```

Après quelques minutes, tous les conteneurs devraient être lancés, et disponible à l'adresse suivante :

- https://propodile.cuny.engineer

## Pour la suite

Après la première mise en production, il est possible d'effectuer les mises à jour du site simplement

Lancer la commande suivante et pour récupérer les dernières mises à jour

```bash
git pull origin main
```

Puis relancer le conteneur du Propodile pour avoir les dernières modifications

```bash
docker compose down propodile
docker compose up propodile --build -d
```

Après quelques minutes, le conteneur devrait être lancé, et disponible à l'adresse suivante :

- https://propodile.cuny.engineer