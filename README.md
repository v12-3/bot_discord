# Bot Discord

Bot Discord du projet **v12-3**.

---

## Accès rapide

### Cloner le repo

```bash
git clone git@github.com:v12-3/bot_discord.git
cd bot_discord
```

> Nécessite une clé SSH configurée sur GitHub. [Guide SSH GitHub](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh)

Ou via HTTPS :

```bash
git clone https://github.com/v12-3/bot_discord.git
cd bot_discord
```

---

## Prérequis

- [Node.js](https://nodejs.org/) v18+ (ou Python 3.10+ selon le stack)
- Un compte [Discord Developer Portal](https://discord.com/developers/applications)
- Un token de bot Discord

---

## Installation

```bash
# Installer les dépendances
npm install

# Copier le fichier de configuration
cp .env.example .env
```

Remplir `.env` avec vos valeurs :

```env
DISCORD_TOKEN=votre_token_ici
CLIENT_ID=votre_client_id_ici
GUILD_ID=votre_guild_id_ici  # optionnel, pour tests en serveur spécifique
```

---

## Lancer le bot

```bash
# Démarrage
npm start

# Mode développement (auto-reload)
npm run dev
```

---

## Ajouter le bot à un serveur Discord

1. Aller sur [Discord Developer Portal](https://discord.com/developers/applications)
2. Sélectionner votre application
3. **OAuth2 > URL Generator**
4. Cocher les scopes : `bot`, `applications.commands`
5. Cocher les permissions nécessaires (ex: `Send Messages`, `Read Messages`)
6. Copier l'URL générée et l'ouvrir dans un navigateur
7. Sélectionner le serveur cible et autoriser

---

## Déployer les commandes slash

```bash
npm run deploy
```

---

## Structure du projet

```
bot_discord/
├── commands/       # Commandes slash
├── events/         # Gestionnaires d'événements Discord
├── .env.example    # Template de configuration
└── index.js        # Point d'entrée
```

---

## Contribuer

1. Fork le repo
2. Créer une branche : `git checkout -b feature/ma-feature`
3. Commit : `git commit -m "feat: description"`
4. Push : `git push origin feature/ma-feature`
5. Ouvrir une Pull Request

---

## Licence

MIT
