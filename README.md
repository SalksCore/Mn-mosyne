<!-- Écrit par scripts/readme.mjs (dépôt SalksCore/SalksCore) : modifier scripts/readmes/mnemosyne.md puis relancer. -->

<p><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/banner-light.svg"><img src="docs/readme/banner-dark.svg" width="100%" alt="Mnémosyne : PRONOTE, dans tes messages Discord. Le brief du matin, les alertes en direct, le sac du lendemain, l’heure de départ."></picture></p>
<p align="center">
<picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/badge-agpl-3-0-light.svg"><img src="docs/readme/badge-agpl-3-0-dark.svg" height="28" alt="AGPL-3.0"></picture>
<picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/badge-node-20-11-light.svg"><img src="docs/readme/badge-node-20-11-dark.svg" height="28" alt="Node 20.11+"></picture>
<picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/badge-pronote-2026-light.svg"><img src="docs/readme/badge-pronote-2026-dark.svg" height="28" alt="PRONOTE 2026"></picture>
<picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/badge-gtfs-gtfs-rt-light.svg"><img src="docs/readme/badge-gtfs-gtfs-rt-dark.svg" height="28" alt="GTFS + GTFS-RT"></picture>
<picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/badge-docker-light.svg"><img src="docs/readme/badge-docker-dark.svg" height="28" alt="Docker"></picture>
</p>
<p align="center">
<a href="#installation"><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/btn-installer-light.svg"><img src="docs/readme/btn-installer-dark.svg" height="46" alt="Installer"></picture></a>&nbsp;
<a href="https://mnemo.salks.me"><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/btn-le-site-light.svg"><img src="docs/readme/btn-le-site-dark.svg" height="46" alt="Le site"></picture></a>&nbsp;
<a href="https://github.com/SalksCore/Mn-mosyne/issues"><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/btn-signaler-un-bug-light.svg"><img src="docs/readme/btn-signaler-un-bug-dark.svg" height="46" alt="Signaler un bug"></picture></a>
</p>

## Ce qu'elle fait

<p><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/features-light.svg"><img src="docs/readme/features-dark.svg" width="100%" alt="Brief du matin : L’emploi du temps du jour en une image. En temps réel : Notes, devoirs, salles, cours annulés. Le sac : Ton matériel matière par matière. L’heure de départ : Bus, tram, train, avec les retards"></picture></p>

| | |
|---|---|
| **Le brief du matin** | À l'heure choisie, l'emploi du temps du jour en image : salles, profs absents, cours annulés, évaluations, devoirs. Le soir, celui du lendemain. |
| **Tout, en temps réel** | Une note, un devoir, une salle qui change, un message : une alerte, une seule, au bon moment. La nuit, les alertes attendent ton réveil. |
| **Le sac du lendemain** | Ton matériel par matière, validé avec des boutons. |
| **L'heure de départ** | Bus, tram, métro, car, train : quand quitter la maison d'après ton premier cours, avec les retards et un plan B. |
| **Un panneau pour tout** | Connexion PRONOTE, transports, alertes, horaires, sac, apparence : tout se règle en ligne. |
| **En message privé** | Installée sur ton propre compte Discord, sans serveur. |

<table><tr><td width="50%"><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/panneau-accueil-light.png"><img src="docs/readme/panneau-accueil-dark.png" alt="Le panneau : accueil"></picture></td><td width="50%"><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/panneau-pronote-light.png"><img src="docs/readme/panneau-pronote-dark.png" alt="Le panneau : connexion PRONOTE"></picture></td></tr></table>

## Installation

### Ce qu'il te faut

- **Node.js 20.11** ou plus récent (ou Docker).
- Un compte Discord et ton compte PRONOTE (identifiants ou ENT).

### 1. Récupérer et lancer

```bash
git clone https://github.com/SalksCore/Mn-mosyne.git mnemosyne
cd mnemosyne
npm install
npm start
```

La console affiche un lien personnel :

```
▸ Panneau Mnémosyne : http://localhost:8787/entrer/…
```

### 2. Se laisser guider par le panneau

<p><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/steps-light.svg"><img src="docs/readme/steps-dark.svg" width="100%" alt="Discord : Crée ton bot, colle son token, ajoute-le à ton compte. PRONOTE : Ton établissement, puis identifiants ou QR code. Profil : Prénom, fuseau, heures des briefs. Alertes : Ce qui te prévient, heures calmes. Trajets : Ton réseau, tes arrêts, ta marche"></picture></p>

### 3. Activer les messages

En message privé avec ton bot : **`/setup`**. C'est toi qui recevras les notifications.

> Le lien du panneau vaut 15 minutes et ne sert qu'une fois ; le navigateur reste ensuite connecté 30 jours. Pour revenir : **`/settings`** sur Discord.

### Sur un serveur (Docker)

```bash
cp .env.example .env            # PUBLIC_URL=https://mnemo.exemple.fr
docker compose up -d --build
docker compose logs -f          # pour récupérer le lien du panneau
```

Les données vivent dans `./data`. Place le panneau derrière un proxy HTTPS (Caddy, Nginx, Traefik) si tu l'ouvres sur Internet.

### Sur Pterodactyl

Egg Node.js, fichier principal `index.js`, image Debian Node 22. Guide pas à pas : [docs/PTERODACTYL.md](docs/PTERODACTYL.md).

### Variables d'environnement

Toutes facultatives : le panneau suffit.

| Variable | Rôle | Défaut |
|---|---|---|
| `DISCORD_TOKEN` | Token du bot (sinon saisi dans le panneau) | |
| `CLIENT_ID` | Identifiant de l'application | détecté |
| `WEB_PORT` / `WEB_HOST` | Écoute du panneau | `8787` / `0.0.0.0` |
| `PUBLIC_URL` | Adresse du panneau dans les liens Discord | `http://localhost:8787` |
| `DATA_DIR` | Dossier des données | `./data` |

## Commandes Discord

| Commande | Rôle |
|---|---|
| `/setup` · `/settings` | Première configuration, ouvrir le panneau |
| `/brief` | Le récapitulatif de la journée, tout de suite |
| `/edt jour` · `/edt semaine` | L'emploi du temps en image |
| `/notes` · `/devoirs` · `/absences` · `/messages` | Le reste de PRONOTE |
| `/sac voir · ajouter · retirer · preparer` | Le matériel, matière par matière |
| `/transport maintenant · planb · info` | Prochain départ, itinéraires de repli, perturbations |

## PRONOTE

Mnémosyne se connecte comme l'application mobile officielle, avec [pawnote-lts](https://github.com/LiterateInk/Pawnote.js). Elle gère la connexion PRONOTE 2026, la double authentification (code PIN, nouveau mot de passe) et met la synchronisation en pause 30 minutes si PRONOTE bloque l'adresse IP.

Avec un **ENT** (EduConnect, Skolengo, Mon Bureau Numérique…), utilise le **QR code** : Mnémosyne ne voit jamais tes identifiants ENT.

## Transports en commun

Aucun code propre à un réseau : Mnémosyne lit les standards ouverts **GTFS** (horaires) et **GTFS-RT** (retards, suppressions). Tous les réseaux français du [Point d'Accès National](https://transport.data.gouv.fr) sont dans le panneau, avec leur logo. Ailleurs, colle l'adresse d'un GTFS.

L'heure de départ part de ton premier cours, retire ta marge et ta marche, puis retient le **dernier** passage qui te fait arriver à l'heure.

## Vie privée

Mnémosyne tourne chez toi. Ton mot de passe PRONOTE n'est jamais enregistré : seul un jeton de reconnexion est gardé, dans `data/`, sur ton installation. Le bot parle à PRONOTE, à Discord et, si tu actives les trajets, aux flux de ton réseau. Rien d'autre.

## Développement

```bash
npm run preview             # le panneau seul, avec des données fictives
npm run preview -- --vide   # le parcours de première configuration
npm run typecheck && npm test
```

```
src/
├── pronote/      connexion, lecture, comparaison
├── notify/       alertes, heures calmes, briefs, sac
├── transport/    catalogue national, GTFS, GTFS-RT, calcul de trajet
├── render/       images envoyées sur Discord
├── commands/     commandes Discord
└── web/          serveur et API du panneau
web/              le panneau : HTML, CSS et JS, sans étape de build
```

## Dépannage

| Symptôme | Piste |
|---|---|
| Lien du panneau expiré | `/settings` sur Discord, ou redémarre le bot |
| « Identifiant ou mot de passe incorrect » avec un ENT | Utilise le QR code |
| « Adresse IP suspendue » | Patiente 30 minutes ; espace les vérifications |
| Pas de notification | Lance `/setup` en message privé |

## Contribuer et licence

Les contributions sont bienvenues : voir [CONTRIBUTING.md](CONTRIBUTING.md). Mnémosyne est sous [GNU AGPL-3.0](LICENSE). Elle n'est affiliée ni à Index Éducation, éditeur de PRONOTE, ni à Discord.

<p><a href="https://salks.me"><picture><source media="(prefers-color-scheme: light)" srcset="docs/readme/footer-light.svg"><img src="docs/readme/footer-dark.svg" width="100%" alt="Conçu, développé et maintenu par Salks. Hermès  ·  Mnémosyne  ·  Calliope  ·  MySchool"></picture></a></p>
