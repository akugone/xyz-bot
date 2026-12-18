# Fiche de reprise — xyz deployer alert bot (Hyperliquid HIP-3 → Telegram)

> ⛔ **PROJET ARRÊTÉ le 18 décembre 2026.** Le bot ne tourne plus : services arrêtés, puis code, base
> de données (dont l'historique des 321 alertes, sans sauvegarde) et utilisateur système supprimés du
> VPS, qui sert maintenant à autre chose. La communauté a été prévenue. Le code reste complet dans ce
> dépôt : pour relancer le bot, il faut le redéployer de zéro (§2 et §10).

> **À quoi sert ce fichier.** C'est une fiche autonome pour reprendre le projet dans un nouveau
> compte Claude, sans rien perdre du contexte accumulé. Donne-la telle quelle à Claude (Claude Code
> ou claude.ai) au début de la première session, avec le dépôt cloné à côté.
> État figé au **18 décembre 2026**, dernier commit `25fd43f` (9 nov. 2026), branche `main`, à jour avec `origin`.

---

## 0. Prompt de reprise (à coller tel quel dans le nouveau compte)

```
Je reprends un projet existant : "xyz deployer alert bot", un bot Telegram en Python qui surveille
la configuration du perp DEX "xyz" (trade.xyz) déployé sur Hyperliquid via HIP-3 et publie chaque
changement (OI caps, margin mode, levier, nouveaux marchés, delist/relist, growth mode, funding
multiplier) dans un canal Telegram public. Il a tourné en production du 21 juin au 18 décembre 2026
sur un VPS OVH (systemd + Postgres local), avec une page de statut publique. Il a été ARRÊTÉ et
retiré du serveur le 18 décembre 2026 : il n'existe plus aucune instance en service. Le relancer
signifie le redéployer de zéro (xyz-bot/deploy/DEPLOY.md) avec un nouveau .env.

Le dépôt est public : https://github.com/akugone/xyz-bot. Lis d'abord REPRISE-PROJET.md (cette
fiche), puis xyz-bot/CLAUDE.md, HANDOVER.md et ROADMAP.md. Attention : HANDOVER.md et ROADMAP.md
sont en retard sur le code (voir §7 de la fiche) ; la fiche fait foi.

Conventions : code et docs en anglais, échanges avec moi en français. Commits au format
conventional commits (feat/fix/docs/style/test(scope): ...). Jamais de secret commité.
Le bot est strictement read-only : aucune signature, aucun ordre de trading.
```

---

## 1. Le projet en une minute

| | |
|---|---|
| **Quoi** | Bot Telegram qui notifie en quasi temps réel les **changements de configuration** du DEX `xyz` (trade.xyz) sur Hyperliquid |
| **Pour qui** | Demande de l'équipe **trade.xyz**. Public cible : **retail + groupes Telegram communautaires** (pas les market makers, qui ont déjà leur infra) |
| **Cas d'usage phare** | Les traders « snipent » les hausses d'**OI cap** (ex. MRVL après l'annonce d'un partenariat NVDA) |
| **Principe** | Polling de l'API publique `POST https://api.hyperliquid.xyz/info` (`dex="xyz"`) toutes les 5 s → snapshot par coin → **diff** avec le snapshot précédent (Postgres) → alerte Telegram, **une seule fois par changement** |
| **Ce que ce n'est PAS** | Pas de lecture de smart contract EVM, pas de signature, pas de trading. Read-only |
| **Statut** | ⛔ **Arrêté le 18 déc. 2026** après six mois de production stable (du 21 juin au 18 déc., 321 alertes publiées). M1–M5 faits (M5 partiel). Dernière modif de code : 4 sept. 2026 |
| **Dépôt** | https://github.com/akugone/xyz-bot (**public**, compte GitHub perso `akugone`, 46 commits, tous de toi) |

### Pourquoi un diff de snapshots ?
Le deployer HIP-3 (`0x88806a71D74ad0a510b350545C9aE490912F0888`, mainnet) **n'est pas un contrat
avec une ABI** : il signe des actions L1 (`PerpDeployAction`) traitées par HyperCore. Il n'existe ni
flux d'événements ni WebSocket pour ces changements. On photographie donc l'état et on compare.
Avantage : c'est indépendant de l'adresse qui signe, donc les changements signés par des
**sub-deployers** sont captés aussi.

---

## 2. Ce qui tournait en production (jusqu'au 18 décembre 2026)

> **Démantelé le 18 déc. 2026.** Les services `xyz-bot` et `xyz-bot-web` ont été arrêtés et leurs unités
> systemd supprimées. Ont aussi été supprimés : `/opt/xyz-bot` (code + `.env`), la base `xyzbot`, les rôles
> `xyzbot` / `xyzbot_ro` et l'utilisateur système `xyzbot`. Postgres 16 reste installé sur le VPS (vide).
> Le VPS lui-même est conservé pour d'autres projets (il fait aussi tourner `whale-sonar`, sans lien avec ce bot).
> Le tableau ci-dessous décrit l'installation telle qu'elle était : c'est la cible à reproduire pour un redéploiement.
>
> Historique d'hébergement : un premier VPS (Hostinger) a servi en juin. Le bot a ensuite migré le 20 juillet
> sur un VPS OVH. L'IP visible dans l'historique git (commit `0c73f67`) est celle du **premier** serveur, plus valable.

| Élément | Détail |
|---|---|
| **Serveur** | VPS **OVH**, Ubuntu 24.04. IP volontairement **retirée des docs** (`<VPS_IP>`) avant de rendre le dépôt public |
| **Accès** | `ssh root@<VPS_IP>`, **clé SSH uniquement** (mot de passe désactivé via `/etc/ssh/sshd_config.d/00-disable-password.conf`) |
| **Code sur le VPS** | `/opt/xyz-bot` (venv `.venv`, secrets dans `.env` en `chmod 600`), utilisateur système `xyzbot` (nologin) |
| **Services systemd** | `xyz-bot` (daemon) + `xyz-bot-web` (page de statut), `active` + `enabled`, `Restart=always`, durcis (`NoNewPrivileges`, `ProtectSystem`, `SystemCallFilter`…) |
| **Base de données** | Postgres 16 local, base `xyzbot`. Rôle `xyzbot` (lecture/écriture, daemon) + rôle `xyzbot_ro` (lecture seule, page web) |
| **Canal Telegram** | **« XYZ Deployer Alerts »** (canal **public**), alimenté par le bot **`@tradexyz_alerts_bot`** (admin du canal) |
| **Alertes ops** | API down / recovered → chat Telegram **privé** admin (`TELEGRAM_ADMIN_CHAT_ID`), jamais dans le canal public |
| **Page de statut** | `http://<VPS_IP>:8080/` (HTML, refresh 30 s, alertes paginées 20/page) et `/status.json` (contrat de monitoring) |
| **Monitoring externe** | **BetterStack** interroge `/status.json` → page publique https://xyzbot.betteruptime.com/ + alerte si le VPS tombe |
| **Déploiement actuel** | Par `rsync` depuis le Mac (option B de `DEPLOY.md`), pas de `git pull` sur le VPS |

### Pour relancer le bot
Suivre `xyz-bot/deploy/DEPLOY.md` de bout en bout sur un serveur Ubuntu : paquets, rôles Postgres, utilisateur
`xyzbot`, code, `.env`, services systemd. Il faut un **nouveau `.env`** : le token Telegram et les mots de passe
de prod ont été supprimés avec le serveur. Récupère le token dans @BotFather, ou crée un nouveau bot s'il a été
révoqué. Au premier cycle, le bot refait un seed silencieux : pas de rafale d'alertes. L'historique des alertes
repart de zéro.

### Commande de mise à jour, une fois redéployé (depuis le Mac, à la racine du dépôt)
```bash
rsync -az --delete --exclude .venv --exclude .env --exclude __pycache__ --exclude .pytest_cache \
  xyz-bot/ root@<VPS_IP>:/opt/xyz-bot/
ssh root@<VPS_IP> 'chown -R xyzbot:xyzbot /opt/xyz-bot && systemctl restart xyz-bot xyz-bot-web'
```
Si `requirements.txt` a changé : `ssh root@<VPS_IP> '/opt/xyz-bot/.venv/bin/pip install -r /opt/xyz-bot/requirements.txt && systemctl restart xyz-bot xyz-bot-web'`.
Toute l'exploitation courante (logs, requêtes SQL, reset de baseline, dépannage) est dans `xyz-bot/deploy/OPS.md`.

---

## 3. Architecture du code

Stack : **Python 3.11+** (venv local en 3.14), `httpx` (async), `asyncpg`, `python-dotenv`, `aiohttp`
(page de statut), `Pillow` (cartes image). Tests : `pytest`, `pytest-cov`.

```
xyz/                              ← racine du dépôt
├── README.md                     vue d'ensemble + index des docs
├── HANDOVER.md                   statut, décisions, découvertes, questions ouvertes (EN RETARD, cf. §7)
├── ROADMAP.md                    fait / à faire / backlog + analyse rate limits (EN RETARD, cf. §7)
├── STATUS-PAGE.md                la page de statut publique
├── xyz-deployer-bot-SPEC.md      spec complète (contexte, endpoints, modèle de données)
├── learning/                     notes d'étude Hyperliquid / HIP-3 / trade.xyz (concepts + étude du deployer)
└── xyz-bot/                      l'application
    ├── CLAUDE.md                 contexte projet lu automatiquement par Claude Code
    ├── .env.example              toutes les variables (le vrai .env n'est PAS dans git)
    ├── assets/fonts/             Geist + Geist Mono (polices de la marque trade.xyz, licence OFL)
    ├── assets/logos/             pack statique de logos {SYMBOL}.png (~70)
    ├── scripts/fetch_logos.py    construit/rafraîchit le pack de logos (FMP + Wikidata), à la main
    ├── db/schema.sql             market_state, dex_state, bot_status, events
    ├── deploy/                   2 unités systemd + DEPLOY.md (1er déploiement) + OPS.md (exploitation)
    ├── src/
    │   ├── config.py             chargement des variables d'env
    │   ├── hl_client.py          client API info Hyperliquid (meta, perpDexLimits, perpDexs)
    │   ├── snapshot.py           normalisation état → CoinState par coin
    │   ├── events.py             moteur de diff → Event typés + dedup_key (logique pure)
    │   ├── db.py                 persistance Postgres (asyncpg)
    │   ├── messages.py           Event → pièces (emoji, label, sujet, détail) + texte plat
    │   ├── cards.py              Event → carte PNG (tuile logo + texte)
    │   ├── telegram.py           envoi send() / send_photo(), mode dry-run
    │   ├── web.py                page de statut (aiohttp, rôle DB read-only, cache ~3 s)
    │   └── main.py               boucle daemon
    └── tests/                    90 tests verts + 8 tests DB (skippés sans Postgres de test)
```

### Boucle (`main.run_loop`, daemon, pas un cron)
1. **fetch** en parallèle : `meta`, `perpDexLimits` (dex `xyz`) et `perpDexs` (pour le funding multiplier)
2. **normalize** → `Snapshot` (par coin : `max_leverage`, `margin_mode`, `margin_table_id`, `oi_cap`,
   `is_listed`, `is_halted`, `funding_mult`, `growth_mode` ; + `total_oi_cap` au niveau du dex).
   Les prix (`oraclePx`/`markPx`) sont **exclus** (bruit toutes les ~3 s)
3. **diff** contre le snapshot précédent chargé depuis Postgres
4. **notify** : `record_new_events` (INSERT … ON CONFLICT DO NOTHING sur `dedup_key`) → seuls les
   nouveaux événements partent sur Telegram en **carte image** (`sendPhoto`) avec le texte en légende
5. **persist** le nouveau snapshot + heartbeat (`bot_status`) pour la page de statut
6. attente du poll (5 s) ou d'un **backoff exponentiel** (plafond 60 s) en cas d'erreur

Comportements clés :
- **Seed silencieux** : base vide → on enregistre la baseline sans alerter. Les alertes commencent au 2e cycle.
- **`dedup_key` = sha256(dex|coin|type|new_value)** → pas de doublon, même après un redémarrage.
- **Alerte ops « API down »** après `API_DOWN_THRESHOLD` (3) erreurs consécutives, puis « recovered », sur transition uniquement.
- **Arrêt propre** sur SIGTERM (ferme HTTP, notifier et pool Postgres).
- **Envoi des cartes** : repli sur texte **uniquement si le rendu de la carte échoue**, jamais si l'envoi échoue
  (sinon double post, cf. bug corrigé le 4 sept.). Timeout du client Telegram : 30 s.
- Sans `PG_DSN` → état en mémoire (perdu au redémarrage). Sans token/chat_id → dry-run forcé.

### Types d'événements (`events.py`) et rendu (`messages.py`)

| `event_type` | Source API | Message affiché |
|---|---|---|
| `oi_cap_change` | `perpDexLimits.coinToOiCap` | 🟢 OI cap changed · `5,000,000 → 25,000,000 USDC` |
| `total_oi_cap_change` | `perpDexLimits.totalOiCap` | 🟢 Dex-wide OI cap |
| `margin_mode_change` | `meta.universe[].marginMode` | ⚙️ Margin mode (+ « cross enabled » si → `normal`) |
| `leverage_change` | `meta.universe[].maxLeverage` | 📈 Max leverage |
| `growth_mode_change` | `meta.universe[].growthMode` | 🌱 Growth mode (vrai flip True↔False seulement) |
| `funding_mult_change` | `perpDexs[].assetToFundingMultiplier` | 💸 Funding multiplier (ignore les bords `None`) |
| `new_market` | nouvelle entrée dans `meta.universe[]` | 🆕 New market listed · `leverage 10x · strictIsolated · OI cap 0 USDC` |
| `delisted` | `isDelisted` False→True | 🗑️ Market delisted |
| `relisted` | `isDelisted` True→False | ✅ **Market unhalted** (libellé choisi : vocabulaire interne trade.xyz) |
| `halt` / `unhalt` | `isHalted` (lu défensivement) | ⛔ / ✅, **provisoire**, jamais observé |

Séparateur dans les messages : point médian `·` (pas de tiret cadratin), choix délibéré.

---

## 4. Découvertes techniques à ne pas réapprendre

- **`marginMode` n'apparaît que pour les marchés isolés** (`strictIsolated` / `noCross`). Pour un marché
  cross, le champ **disparaît**. Normalisé `absent → "normal"` (`snapshot._margin_mode`), verrouillé par un test.
  Les transitions sont à sens unique : `strictIsolated → noCross → normal`.
- **Delist / relist = flip de `isDelisted`.** Un marché « relisté » existe déjà dans l'univers, donc
  `new_market` ne se déclenche pas : d'où l'événement `relisted` (découvert sur ZHIPU le 22 juin).
- **Côté on-chain, le « relisted » correspond à `haltTrading{isHalted:false}`**, et trade.xyz parle en interne
  d'« unhalted ». Autrement dit, ce que l'API expose via `isDelisted` sert aussi de mécanisme de
  halt/unhalt. C'est pour ça que le libellé est passé à « Market unhalted » (6 août). **Cela répond en grande
  partie à la question ouverte sur les halts** (cf. §6), mais les docs ne l'ont pas encore intégré.
- **Marché fraîchement (re)listé sans activité** (observé sur `xyz:STRC` le 23 juin) : présent dans l'univers,
  oracle et carnet actifs, mais `openInterest: 0` et `dayNtlVlm: 0` → l'UI trade.xyz affiche « No data here ».
  Impossible pour l'instant de le distinguer d'un halt sans flag explicite.
- **Rate limits Hyperliquid** : 1200 de poids / minute / IP ; `meta`, `perpDexLimits` et `perpDexs` = 20 chacun.
  Depuis l'ajout de `perpDexs` (juillet) : **3 appels = 60 de poids par cycle → 720/min à 5 s (60 %)**.
  ⚠️ À 3 s on serait à 1200/min = 100 % : **le plancher réel est maintenant ~4 s**, pas 3 s comme l'écrit ROADMAP.md.
- **Latence < 1 s inatteignable sur l'API publique.** Il faudrait un nœud Hyperliquid privé ou du streaming gRPC
  (Quicknode, Dwellir…), donc une autre architecture. Hors périmètre (public retail).
- **Logos** : seuls les actions/ETF ont un vrai logo (FMP pour les US, Wikidata P154 sinon). Matières premières,
  forex et indices (GOLD, CL, EUR, SP500…) gardent volontairement une **tuile de catégorie colorée** : une API de
  logos boursiers mappe mal ces tickers (GOLD → Barrick, CL → Colgate). Chaque nouveau logo est **vérifié à la main**.
  Restent en tuile, faute de logo fiable : SOXL, XBI, MAGS, BMNR, BOT, DRAM, KORU, KSTR, QNT, SHAZ, SKHY, CXMT,
  GIGADEV et les produits maison XYZ100, H100, VOL, PURRDAT.
- **Ordre de grandeur** (juin 2026) : ~93 marchés, OI cap total du dex 7 000 000 000.

---

## 5. Décisions prises (et pourquoi)

- **Hébergement : VPS OVH** (le code reste agnostique de l'hébergeur).
- **Diffusion : un seul canal Telegram broadcast**, tous les marchés, pas de commandes ni de filtrage par
  utilisateur (outil public/retail). Le filtrage par utilisateur reste une extension possible.
- **Périmètre : le dex `xyz` uniquement**, filtré par `dex="xyz"` (pas par adresse de deployer).
- **Surveillance par diff d'état** → couvre aussi les sub-deployers.
- **Un message par événement** (pas de regroupement), à confirmer avec trade.xyz.
- **Messages publics en anglais** (audience internationale).
- **Alertes en carte image** avec la police de la marque (Geist / Geist Mono), le texte en légende pour rester
  copiable et alimenter l'aperçu de notification.
- **Moindre privilège** : page web sur rôle Postgres read-only, service séparé (si la page tombe, le bot continue).
- **Dépôt rendu public** début novembre 2026, IP de prod retirée des docs au préalable.

---

## 6. Ce qui restait à faire (backlog consolidé, gelé à l'arrêt du projet)

> Plus rien n'est en cours. Cette liste sert uniquement si le projet est relancé un jour.

### À trancher avec l'équipe trade.xyz
- [ ] **Mécanisme de halt** : confirmer que halt/unhalt passe bien par `isDelisted` (cf. §4). Si oui :
      renommer/fusionner `delisted` → « Market halted » pour la symétrie avec « Market unhalted », et décider
      du sort des événements provisoires `halt`/`unhalt` (`isHalted`).
- [ ] **Distinguer « (re)listing frais sans volume » et « vrai halt »** (cas STRC), pour éviter les faux positifs.
- [ ] **Regroupement** : un message par événement ou un message groupé quand une action touche plusieurs coins ?
- [ ] **Latence attendue** : retail 2–5 s (design actuel) suffit-il ?
- [ ] **Passage en cross après listing** : possible ou figé ? (le diff le détecte de toute façon)

### Technique, moyen terme
- [ ] **Domaine + HTTPS** pour la page de statut (Caddy, TLS auto) → `https://status.<domaine>` ; règle aussi le
      problème de l'IP qui change si le VPS est recréé.
- [ ] **Page de statut** : afficher les marchés qui sont à leur OI cap.
- [ ] **Sauvegardes** : dump quotidien de la table `events` (la baseline se reconstruit, pas l'historique).
- [ ] **Logos** : ajouter les nouveaux marchés au fil de l'eau (`python -m scripts.fetch_logos` depuis `xyz-bot/`,
      puis vérifier chaque logo).

### Long terme / options (M6)
- [ ] Signal **pré-hausse d'OI** : `perpsAtOpenInterestCap` / `metaAndAssetCtxs` (OI réel vs cap).
- [ ] **Multi-dex** (le code filtre déjà par `dex`).
- [ ] **Second canal / verbosité** : canal MM vs public, filtrage par type d'événement.
- [x] ~~Funding multiplier~~ : **fait** le 8 juillet (ROADMAP.md le liste encore comme option).

---

## 7. Écarts entre la doc et le code (à corriger en priorité)

HANDOVER.md et ROADMAP.md n'ont pas été mis à jour depuis fin juin, alors que le code a évolué jusqu'en septembre :

| Doc | Ce qu'elle dit | Réalité |
|---|---|---|
| HANDOVER.md §5 (Log) | s'arrête au 22 juin | manquent : cartes logo (25 juin), pagination de la page de statut (30 juin), funding multiplier (8 juil.), libellé « Market unhalted » (6 août), ajouts de logos (août–sept.), correctif des doublons `send_photo` (4 sept.), passage du dépôt en public (9 nov.) |
| ROADMAP.md, Long terme | « Funding multiplier : populate funding_mult… if useful » | fait (`funding_mult_change`) |
| ROADMAP.md, Rate limits | « 2 requêtes/cycle = 40 » ; « ne pas descendre sous ~3 s » | 3 requêtes/cycle = 60 → plancher ~4 s |
| HANDOVER.md §4 | halts « pas encore détectables » | partiellement résolu via `isDelisted` / `haltTrading` (cf. §4) |
| README / HANDOVER | « 75 tests » | 90 tests passent + 8 skippés (DB) |
| STATUS-PAGE.md | « Sources in the (private) GitHub repo » | le dépôt est **public** |
| DEPLOY.md, option A | décrit un deploy key pour un dépôt privé | inutile maintenant que le dépôt est public (un `git clone https://…` suffit) |

Première tâche suggérée dans le nouveau compte : « Mets à jour HANDOVER.md et ROADMAP.md à partir de la §7 de REPRISE-PROJET.md. »

---

## 8. Variables d'environnement (`xyz-bot/.env`, jamais commité)

| Variable | Rôle | Défaut |
|---|---|---|
| `HL_API_URL` | endpoint info Hyperliquid | `https://api.hyperliquid.xyz/info` |
| `DEX_NAME` | dex surveillé | `xyz` |
| `POLL_INTERVAL_SEC` | intervalle de poll | `5` (ne pas descendre sous ~4) |
| `ERROR_BACKOFF_MAX_SEC` | plafond du backoff | `60` |
| `HEARTBEAT_INTERVAL_SEC` | ligne de log « alive » | `3600` |
| `PG_DSN` | Postgres lecture/écriture (daemon) | (vide = mémoire) |
| `WEB_PG_DSN` | Postgres read-only (page) | retombe sur `PG_DSN` |
| `TELEGRAM_BOT_TOKEN` | token BotFather de `@tradexyz_alerts_bot` | **secret** |
| `TELEGRAM_CHAT_ID` | id du canal public | |
| `TELEGRAM_ADMIN_CHAT_ID` | chat privé des alertes ops | (vide = logs) |
| `TELEGRAM_DRY_RUN` | logger au lieu d'envoyer | forcé si token/chat vide |
| `API_DOWN_THRESHOLD` | erreurs avant alerte ops | `3` |
| `WEB_HOST` / `WEB_PORT` | page de statut | `0.0.0.0` / `8080` |
| `TELEGRAM_CHANNEL_URL` / `UPTIME_URL` | liens en en-tête de la page | optionnels |

Les vraies valeurs existent à deux endroits : `/opt/xyz-bot/.env` sur le VPS (la référence) et
`xyz-bot/.env` sur ton Mac actuel. **Elles ne sont pas dans cette fiche, et ne doivent pas y être.**

---

## 9. Dev local (sur une nouvelle machine)

```bash
git clone https://github.com/akugone/xyz-bot.git xyz && cd xyz/xyz-bot
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env           # laisser TELEGRAM_* vides → dry-run
python -m pytest tests/ -q     # attendu : 90 passed, 8 skipped
python -m src.main             # daemon (sans PG_DSN : état en mémoire)
python -m src.web              # page de statut
```
Tests DB : créer une base `xyzbot_test` et définir `TEST_PG_DSN` (sinon ils sont skippés).

---

## 10. Arrêt du projet (18 décembre 2026)

**Fait :**
- [x] Communauté prévenue de l'arrêt (par toi).
- [x] Services `xyz-bot` + `xyz-bot-web` arrêtés, désactivés, unités systemd supprimées. Page de statut (port 8080) hors ligne.
- [x] Base `xyzbot` supprimée **sans sauvegarde** (321 alertes du 22 juin au 17 déc. 2026), rôles `xyzbot` / `xyzbot_ro` supprimés.
- [x] `/opt/xyz-bot` supprimé (code + `.env` de prod) ; utilisateur système `xyzbot` supprimé.
- [x] VPS conservé pour d'autres usages : Postgres 16 toujours installé (vide), `whale-sonar` et l'utilisateur `ubuntu` intacts.

**Reste à faire de ton côté (hors serveur) :**
- [ ] **BetterStack** : mettre en pause ou supprimer le moniteur et la page https://xyzbot.betteruptime.com/,
      sinon il signale le bot « down » en continu.
- [ ] **Token Telegram** : le révoquer dans @BotFather (`/revoke`), voire supprimer `@tradexyz_alerts_bot` (`/deletebot`).
      Il traîne encore dans `xyz-bot/.env` sur l'ancien Mac : supprime ce fichier avant de rendre la machine.
- [ ] **Canal « XYZ Deployer Alerts »** : le laisser en archive, l'épingler avec un message d'arrêt, ou le supprimer.
- [ ] **Dépôt GitHub** : éventuellement l'archiver (Settings → Archive this repository) pour signaler qu'il n'est plus maintenu.

---

## 11. Contexte Claude utile

- `xyz-bot/CLAUDE.md` est versionné dans le dépôt : Claude Code le relit automatiquement, rien à migrer.
- Aucune mémoire Claude n'était enregistrée pour ce projet. Cette fiche en tient lieu.
- Les skills de ton compte iExec (copil-slides, reactivity-report, builders-support-review…) sont sans rapport avec ce projet.
- Ta session actuelle expose aussi un serveur MCP nommé `xyz` avec des outils de **trading** (place_order, transfer…).
  Il n'est **pas** utilisé par le bot, qui reste read-only. Si tu veux le garder, recopie sa config depuis tes
  réglages Claude actuels ; sinon, ignore-le.
- Façon de travailler observée : jalons M0→M6, commits atomiques en conventional commits, tests ajoutés avec
  chaque fonctionnalité ou correctif, validation en prod par test contrôlé (falsifier la baseline → vérifier
  l'alerte → auto-réparation sans doublon), docs tenues à jour avec une seule source de vérité par sujet.
