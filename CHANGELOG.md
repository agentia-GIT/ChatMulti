# Journal des modifications — ChatMulti

Format : `## [X.Y.Z] — date`. X = changement majeur, Y = nouvelle fonction, Z = correction.
La version courante est définie dans `lib/version.js` (et `package.json`), affichée en haut à gauche de l'application et sur `/api/version`.

> Les entrées **1.0.0 à 1.4.0** ont été **reconstituées après coup** à partir de l'historique des demandes : la gestion de version n'existait pas avant la 1.5.0, les numéros intermédiaires n'ont jamais été publiés.

## [1.8.0] — 2026-12-29
### Ajouté
- **Moteur SearXNG intégré, sans Docker ni Python ni installation** : ChatMulti lance lui-même SearXNG **en arrière-plan à l'usage** (première recherche en mode SearXNG) et le **ferme à la fermeture de l'application** — y compris si ChatMulti est tué brutalement (le moteur se ferme quand son entrée standard se ferme). Écoute uniquement sur `127.0.0.1`, port libre, secret aléatoire à chaque démarrage, moteurs DuckDuckGo / Brave / Yahoo / Mwmbl / Wikipédia (Google, Bing et Qwant désactivés).
- **Téléchargement unique, sur demande et vérifié** : un clic sur « 🔎 Web : SearXNG » (ou Paramètres › Sources › SearXNG › « Télécharger le moteur ») propose ≈ 22 Mo, avec confirmation. L'exécutable tiers (SearXNG compilé, licence AGPL, projet `@searxng-js` : https://github.com/AkaraChen/searxng) vient de `registry.npmjs.org` ; version **0.1.3** et empreinte **SHA-512** figées dans l'application : archive rejetée si une seule différence. Jamais de téléchargement sans votre accord. Suppression possible à tout moment.
- Carte SearXNG des Paramètres : choix « Moteur intégré / Instance externe (URL) », état (en marche, arrêté, téléchargement avec progression), boutons Télécharger / Démarrer / Arrêter / Supprimer. Le bouton du haut affiche la progression du téléchargement.
### Modifié
- SearXNG est préréglé sur le **moteur intégré** (au lieu de `http://127.0.0.1:8080` / Docker). Une ancienne préconfiguration Docker non modifiée est convertie une seule fois ; une URL que vous avez saisie est conservée (instance externe). Les fichiers Docker restent dans `extras/SearXNG` des sources mais ne sont plus dans le ZIP.
### Tests
- 85 tests automatiques (10 nouveaux : lecture tar, téléchargement refusé sans accord / à empreinte fausse, extraction, démarrage, recherche, arrêt et relance, fermeture avec ChatMulti y compris arrêt brutal, suppression, adresses autorisées). Interface contrôlée dans un navigateur de test (confirmation, progression, démarrage, arrêt).
- **Non vérifié** : le **vrai** exécutable SearXNG n'a **jamais été lancé** (ni sous Linux, ni sous Windows) : les tests utilisent un faux exécutable qui reproduit le protocole documenté par le paquet (variables `SEARXNG_*`, `/healthz`, arrêt à la fermeture de l'entrée standard). Les noms de moteurs du fichier de réglages, la durée du premier démarrage (décompression dans `%LOCALAPPDATA%\searxng-js`), l'antivirus / SmartScreen face à un exécutable non signé et les résultats réels des moteurs restent à constater sur votre PC. Si un moteur répond par un blocage (captcha), la recherche classique prend le relais.

## [1.7.0] — 2026-12-29
### Ajouté
- **Bouton « 🔎 Web : Classique / SearXNG » dans la barre du haut** (à côté des modes) : un clic bascule la recherche web entre la **recherche classique** (Wikipédia, DuckDuckGo, Reddit… sans SearXNG) et **SearXNG seul** (votre métamoteur local). Info-bulle détaillée, choix mémorisé, valable pour tous les modes (Auto, Multi, Hybride, Raisonnement). Pastille de couleur : verte = SearXNG joignable, rouge = injoignable ou non configuré, grise = vérification en cours.
- **Repli automatique** : en mode SearXNG, si l'instance est arrêtée ou ne renvoie rien, la recherche classique prend le relais pour la question en cours, et l'application le signale (message + rapport des sources).
- **SearXNG préconfiguré et activé** sur `http://127.0.0.1:8080` (une seule fois ; une URL que vous avez déjà saisie n'est jamais écrasée). Test de connexion dédié (`/api/searxng/status`) avec messages d'erreur clairs (instance arrêtée, JSON non activé, réponse non JSON).
- **Installation de SearXNG en un clic** : dossier `SearXNG\` dans le ZIP (`Installer SearXNG.bat`, `docker-compose.yml`, `config\settings.yml`) — nécessite Docker Desktop ; instance liée à `127.0.0.1` uniquement, secret généré localement, format JSON activé.
- Paramètres › Routage : réglage « Moteur de recherche web par défaut » (Classique / SearXNG).
### Tests
- 75 tests automatiques (6 nouveaux : résolution classique/SearXNG, état SearXNG, chat selon le mode, repli, Hybride/Raisonnement, préconfiguration unique). Interface contrôlée dans un navigateur de test.
- **Non vérifié** : les fichiers Docker/SearXNG n'ont jamais été exécutés (pas de Docker dans l'environnement de développement) ; l'exe Windows n'a pas été lancé sous Windows.

## [1.6.1] — 2026-12-29
### Corrigé
- **Source Reddit** : « Reddit refuse la recherche anonyme (HTTP 403) ». Reddit a fermé en 2026 son accès anonyme (`.json` en 403, flux RSS arrêtés, old.reddit derrière une connexion) ; l'ancienne méthode ne pouvait plus fonctionner et ChatMulti ne cherche pas à contourner ce blocage. La source interroge désormais Reddit **via une recherche DuckDuckGo limitée à reddit.com** (`site:reddit.com`, ou `site:reddit.com/r/<sous-reddit>`) : titres, liens et extraits des discussions indexées, sans le contenu complet des fils. Domaine contrôlé strictement (reddit.com et sous-domaines), doublons retirés. Si DuckDuckGo demande une vérification, l'erreur est explicite et les autres sources continuent de répondre.
### Tests
- 69 tests automatiques. **Non vérifié** : la recherche réelle via DuckDuckGo depuis votre PC (testée avec un faux DuckDuckGo).

## [1.6.0] — 2026-12-29
### Ajouté
- **Mises à jour** (Paramètres › Mises à jour) : recherche de la dernière version publiée sur https://github.com/agentia-GIT/ChatMulti, notes de version filtrées, téléchargement vérifié (empreinte publiée par GitHub, contrôle du ZIP et de l'exe), installation sur clic pour `ChatMulti.exe` sous Windows (l'ancien exe est gardé sous le nom `ChatMulti.previous.exe`, le dossier `data` n'est jamais touché). Recherche automatique au lancement (désactivable) ; point ● sur le bouton Paramètres quand une version est disponible.
- **Source Reddit** (discussions, avis, retours d'expérience ; méthode remplacée en 1.6.1) : sous-reddit facultatif. Ajoutée une seule fois aux réglages existants (si vous la supprimez, elle ne revient pas) ; importable (`type: reddit`, `subreddit: …`).
### Modifié
- Écran d'accueil : retrait de la liste de pastilles des fournisseurs IA (un avertissement n'apparaît que si aucune IA n'est activée).
### Tests
- 69 tests automatiques (Reddit, mises à jour avec faux GitHub). **Non testé sous Windows** : l'installation automatique de l'exe (script `.bat` de remplacement) n'a pas pu être exécutée ; la recherche réelle sur GitHub et Reddit depuis l'application n'a pas été éprouvée de bout en bout (format de l'API GitHub et empreinte vérifiés à la main sur le dépôt).

## [1.5.0] — 2026-12-29
### Ajouté
- **Mode Raisonnement** (équipe d'agents) : A analyse le problème → B propose 1 à 3 solutions en parallèle sur des IA différentes → C vérifie et optimise avec une IA différente de celles de B → D rédige la synthèse finale (affichée en direct). Exécutants : IA à API et/ou chats web ; Web auto consulté une seule fois et partagé. Secours à chaque étape (une IA en échec est remplacée ; si A échoue on continue sans analyse ; si D échoue on renvoie la vérification ou la meilleure solution).
- **Réglages du mode Raisonnement** (Paramètres › Routage) : nombre de pistes (1 à 3), autoriser ou non les chats web, consigne personnalisée de chaque agent A/B/C/D.
- **4 boutons de mode** dans la barre du haut (Multi, Hybride, Auto, Raisonnement), synchronisés avec le menu déroulant, chacun avec une **info-bulle complète** (action, usage idéal, coût).
- **Gestion des versions** : numéro affiché dans l'interface, route `/api/version`, ce journal, `MANUEL.md`, script `tools/release.js` qui produit `releases/ChatMulti-vX.Y.Z.zip`.
### Corrigé
- Les réglages du mode Raisonnement sont conservés et validés (bornes, longueur) à l'enregistrement.
### Tests
- 60 tests automatiques (dont Raisonnement et version). **Non testé sous Windows** : l'exécutable `.exe` n'a été construit et lancé qu'en version Linux dans l'environnement de développement ; les vrais sites de chat web (ChatGPT, Gemini, etc.) et le téléchargement réel du Chrome portable n'ont pas été éprouvés.

## [1.4.0] — 2026-12-17 (reconstituée)
- Retrait de OpenUncensored des chats web par défaut (chat non entièrement gratuit : clé API payante) ; règle de migration qui le retire des réglages existants.

## [1.3.0] — 2026-12-16 (reconstituée)
- **Chrome portable** (Chrome for Testing) : téléchargé au lancement s'il n'y a aucun navigateur, recherche de mise à jour dans les Paramètres, détection par le registre Windows.

## [1.2.0] — 2026-12-16 (reconstituée)
- **Mode Hybride** : question découpée en parties, chaque partie confiée à l'IA ou au chat web le plus compétent, en parallèle, assemblage par une IA, sans copier-coller. Pilotage des chats web par un navigateur dédié (protocole CDP, sans dépendance) ; attente de l'utilisateur en cas de connexion ou de CAPTCHA (jamais contourné). Suppression des 4 cartes de suggestions de l'accueil.

## [1.1.0] — 2026-12-15 (reconstituée)
- Panneau des fournisseurs avec crédits et requêtes (globaux et restants), génération de fichiers dans tous les formats, import des fournisseurs gratuits (`fournisseurs-ia-gratuits.txt`) et des profils de chats web (`profils-chats-web.txt`).

## [1.0.0] — 2026-12-14 (reconstituée)
- Première version : chat IA gratuit sans inscription, historique JSON plat, routage intelligent avec bascule, recherche multi-sources (Wikipédia, DuckDuckGo, SearXNG), mode Multi, exécutable Windows unique.
