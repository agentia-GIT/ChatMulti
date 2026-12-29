# Journal des modifications — ChatMulti

Format : `## [X.Y.Z] — date`. X = changement majeur, Y = nouvelle fonction, Z = correction.
La version courante est définie dans `lib/version.js` (et `package.json`), affichée en haut à gauche de l'application et sur `/api/version`.

> Les entrées **1.0.0 à 1.4.0** ont été **reconstituées après coup** à partir de l'historique des demandes : la gestion de version n'existait pas avant la 1.5.0, les numéros intermédiaires n'ont jamais été publiés.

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
