# Vikunja pour Liberty Paris RP

Le fichier `compose.yaml` déploie l’image Docker officielle de [Vikunja 2.9.1](https://github.com/go-vikunja/vikunja/releases/tag/v2.9.1). Pour déployer des modifications apportées au code du fork, il faudra construire une image à partir de ce code et la référencer dans Compose. Deux volumes Docker conservent la base SQLite et les pièces jointes. Le service `init` donne à Vikunja les droits d’écriture sur les volumes au démarrage.

## Sur Coolify

1. Créer une application GitHub depuis `Liberty-Paris-RolePlay/libertyparis-rp-vikunja`, branche `main`, avec le build pack **Docker Compose** et le fichier `/compose.yaml`.
2. Dans **Domains**, attribuer le domaine HTTPS au service `vikunja` en ajoutant `:3456` pour indiquer le port interne au proxy. Par exemple, si le DNS `vikunja.libertyparis-rp.fr` pointe vers le proxy Coolify, saisir `https://vikunja.libertyparis-rp.fr:3456`.
3. Renseigner `VIKUNJA_SERVICE_PUBLICURL` avec l’URL publique exacte, par exemple `https://vikunja.libertyparis-rp.fr/`. Renseigner `VIKUNJA_SERVICE_SECRET` avec une valeur aléatoire dédiée, par exemple générée par `openssl rand -hex 32`. Conserver cette valeur entre les déploiements pour que les sessions restent valides.
4. Déployer, puis ouvrir le domaine HTTPS et vérifier que `/api/v1/info` répond.

[Docker Compose sur Coolify](https://coolify.io/docs/applications/builds/docker-compose) · [Configuration de Vikunja](https://vikunja.io/docs/config-options/)

## En local

Copier `.env.example` vers `.env` et renseigner `VIKUNJA_SERVICE_SECRET` avec un secret aléatoire propre à cette instance. Lancer ensuite la pile avec le port publié uniquement sur la boucle locale.

```sh
docker compose -f compose.yaml -f compose.local.yaml up -d --wait
```

Ouvrir <http://127.0.0.1:3456/>.

## Créer un compte

Les inscriptions publiques sont désactivées. Depuis le répertoire du déploiement, créer chaque compte avec la commande ci-dessous. Vikunja demande le mot de passe de façon interactive.

```sh
docker compose exec vikunja /app/vikunja/vikunja user create --username NOM --email ADRESSE
```

Sur l’hôte Coolify, depuis son terminal serveur, remplacer `CONTENEUR_VIKUNJA` par le nom du conteneur affiché par `docker ps`.

```sh
docker exec -it CONTENEUR_VIKUNJA /app/vikunja/vikunja user create --username NOM --email ADRESSE
```
