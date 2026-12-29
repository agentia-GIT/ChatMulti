# ChatMulti — manuel d'utilisation (version 1.8.0)

ChatMulti est un chat IA **gratuit et sans inscription**. Il tourne sur votre PC (adresse `http://127.0.0.1:<port>`), garde tout en fichiers JSON dans le dossier `data` à côté du programme, et choisit pour vous la meilleure IA disponible.

## 1. Démarrer
1. **Extrayez le ZIP** (clic droit › *Extraire tout*). Ne lancez pas l'exe depuis l'intérieur du ZIP.
2. Double-cliquez sur `ChatMulti.exe` (ou `Lancer ChatMulti.bat`). Une console s'ouvre et le navigateur démarre. **Fermer la console arrête ChatMulti.**
3. Si rien ne se lance : `Diagnostic ChatMulti.bat` débloque le fichier, affiche le code de sortie et le journal d'erreur. SmartScreen peut demander *Informations complémentaires › Exécuter quand même* (exécutable non signé).

## 2. Les modes (boutons en haut)
| Bouton | Ce qu'il fait | Coût |
|---|---|---|
| **Auto** | Détecte le type de question et choisit l'IA la plus adaptée, avec bascule automatique. | 1 requête |
| **Multi** | Pose la même question à plusieurs IA en parallèle, puis une IA compare et synthétise. | 2 à 4 requêtes + synthèse |
| **Hybride** | Découpe la question en parties ; chaque partie va à l'IA ou au chat web le plus compétent ; une IA assemble. | 1 requête par partie + assemblage |
| **Raisonnement** | Équipe A analyse → B propose 1 à 3 solutions (IA différentes) → C vérifie (autre IA que B) → D synthèse. | 4 à 6 requêtes, plus lent |

Passez la souris sur un bouton pour une description complète. Le menu déroulant reste disponible pour **forcer une IA** précise. Le choix est mémorisé.

## 3. Ajouter des IA
**Paramètres › Fournisseurs IA** : ajoutez une IA compatible OpenAI (URL, modèle, clé si besoin). Pour importer en une fois : **Importer** et choisir `fournisseurs-ia-gratuits.txt` (format de `modele-import.txt`). Les clés restent sur votre PC et ne sont jamais renvoyées au navigateur.

## 4. Chats web (Hybride, Raisonnement)
**Paramètres › Chats web** : adresses de chats gratuits (DuckDuckGo AI, ChatGPT, Mistral, Gemini, Copilot, Perplexity…) avec un profil de compétences. ChatMulti les pilote dans un navigateur dédié (Edge/Chrome installé, ou **Chrome portable** téléchargé automatiquement si aucun). Importez `profils-chats-web.txt` pour des profils prêts à l'emploi.
- Si un site demande une **connexion ou un CAPTCHA**, la fenêtre s'affiche et ChatMulti **attend que vous le fassiez** ; il ne contourne jamais ces contrôles.
- Un chat web peut changer son interface : s'il ne répond plus, ajustez ses sélecteurs dans sa fiche ou désactivez-le.

## 5. Mode Raisonnement : réglages
**Paramètres › Routage › Mode Raisonnement** : nombre de pistes (1 à 3), chats web autorisés ou non, et **consigne de chaque agent** (A, B, C, D). Champ vide = consigne par défaut. Chaque étape reçoit le travail des précédentes et les résultats Web auto.

## 6. Recherche web (Web auto)
Wikipédia, DuckDuckGo, **Reddit** (discussions et avis ; sous-reddit facultatif ; Reddit ayant fermé son accès anonyme, la recherche passe par DuckDuckGo limité à reddit.com : titres, liens et extraits, pas le fil complet), SearXNG optionnel (voir ci-dessous). Réglage : automatique, toujours ou jamais. Les extraits sont cités `[1] [2]`.

### SearXNG et bouton « Web » (barre du haut)
Le bouton **🔎 Web : Classique / SearXNG** bascule la recherche web : *Classique* = Wikipédia, DuckDuckGo, Reddit et les autres sources activées ; *SearXNG* = le métamoteur SearXNG seul (DuckDuckGo, Brave, Yahoo, Mwmbl, Wikipédia agrégés). S'il est arrêté ou ne renvoie rien, la recherche classique prend le relais automatiquement. Pastille : verte = en marche, grise = à télécharger / prêt / en cours, rouge = injoignable.
**Aucune installation** : au premier clic sur « SearXNG », ChatMulti propose de télécharger le moteur (≈ 22 Mo, une seule fois, depuis le registre npm, vérifié par empreinte SHA-512). C'est un exécutable tiers (SearXNG compilé, AGPL). Il démarre ensuite **tout seul à la première recherche** et **se ferme avec ChatMulti** ; il n'écoute que sur ce PC (127.0.0.1). Le premier démarrage est plus long (décompression dans `%LOCALAPPDATA%\searxng-js`). Paramètres › Sources › SearXNG : état, démarrer / arrêter, supprimer le moteur téléchargé, ou passer en « Instance externe » (URL d'un SearXNG existant, JSON activé).

## 7. Conversations et fichiers
Recherche plein texte, renommer, épingler, exporter (Markdown/JSON), importer, supprimer. Demandez un fichier (xlsx, docx, pdf, csv, etc.) dans votre message : il est généré et proposé au téléchargement.

## 8. Sauvegarde et mise à jour
- **Sauvegarde** : copiez le dossier `data` (à côté de l'exe).
- **Mise à jour** : **Paramètres › Mises à jour** → *Rechercher* → *Télécharger* → *Installer et redémarrer*. Rien n'est installé sans votre clic ; vos conversations et réglages (dossier `data`) ne sont pas touchés ; l'ancien exe reste dans `ChatMulti.previous.exe` (pour revenir en arrière, remplacez `ChatMulti.exe` par ce fichier ChatMulti fermé). Un point ● sur le bouton Paramètres signale une nouvelle version. La recherche automatique au lancement est désactivable.
- **Mise à jour manuelle** : extrayez le ZIP d'une version dans un nouveau dossier, puis copiez-y votre dossier `data`.

## 9. Confidentialité et sécurité
Le serveur n'écoute que `127.0.0.1` (contrôles Host/Origin). Aucune télémétrie. Les IA et sites que vous configurez reçoivent vos questions. Les chats web sont pilotés uniquement par une connexion locale.

## 10. Limites connues
- Version Windows non signée ; certains antivirus la signalent.
- Les chats web dépendent de la structure des sites : peuvent nécessiter un réglage.
- Les modes Hybride et Raisonnement consomment plus de quotas gratuits.
- La mise à jour utilise l'API GitHub anonyme (limitée par heure et par adresse IP) et ne passe pas par un proxy d'entreprise configuré dans Windows.
