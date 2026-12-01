# **DEEP STRIKE**

## **Cahier des Charges Fonctionnel, Technique et Organisationnel**

**Éditeur :** Studio AbyssCore (Projet académique — École .decode)  
**Référentiel de certification :** Titre RNCP42200 — Bloc 2 « Conception et développement d'une application web multijoueur »  
**Version du document :** 1.1 — Référentiel optimisé de cadrage et d'architecture  
**Date d'édition :** 1er décembre 2026  
**Dépôt de référence :** `github.com/melvinvallot/ProjetSemestriel_DeepStrike`  
---

### **SOMMAIRE**

* **Partie I — Genèse, Cadre Académique et Game Design Document**  
  * Chapitre 1 : Positionnement du studio AbyssCore et exigences du référentiel RNCP42200  
  * Chapitre 2 : Système de jeu, géométrie du plateau et règles d'engagement  
  * Chapitre 3 : Arsenal tactique, gestion des incidents et automate d'états  
* **Partie II — Spécifications Fonctionnelles, Expérience Utilisateur et Accessibilité**  
  * Chapitre 4 : Référentiel des besoins utilisateurs (20 User Stories MoSCoW)  
  * Chapitre 5 : Cinématique des parcours et diagrammes de séquence  
  * Chapitre 6 : Ergonomie des interfaces, direction artistique et Design System  
  * Chapitre 7 : Exigences d'accessibilité numérique et conformité RGAA  
* **Partie III — Architecture Logicielle des Trois Frameworks Maison**  
  * Chapitre 8 : Principe d'isolation métier et organisation du dépôt Git  
  * Chapitre 9 : Architecture Back-End PHP 8.2+ orienté objet (B1)  
  * Chapitre 10 : Architecture Front-End JavaScript ES6 natif et Virtual DOM (B3)  
  * Chapitre 11 : Architecture des feuilles de styles Dart Sass et tokens (B5)  
* **Partie IV — Persistance des Données, Contrat d'API et Choix d'Architecture**  
  * Chapitre 12 : Modélisation relationnelle (MCD/MLD 3NF), concurrence et optimisation SQL  
  * Chapitre 13 : Contrat d'interface REST OpenAPI 3 et schémas d'échange  
  * Chapitre 14 : Registre des décisions d'architecture (ADR-01 à ADR-06)  
* **Partie V — Sécurité, Conformité RGPD, Intelligence Artificielle et No-Code**  
  * Chapitre 15 : Analyse des risques et architecture de sécurité applicative  
  * Chapitre 16 : Gouvernance des données personnelles et conformité RGPD  
  * Chapitre 17 : Intégration de l'Intelligence Artificielle (B8) et encadrement méthodologique (Q3)  
  * Chapitre 18 : Écosystème No-Code, webhooks signés et supervision (B7)  
* **Partie VI — Industrialisation DevOps, Assurance Qualité et Pilotage**  
  * Chapitre 19 : Environnement conteneurisé Docker et jeux de données de démonstration  
  * Chapitre 20 : Stratégie d'assurance qualité et cahiers de recette (Q1)  
  * Chapitre 21 : Gouvernance Git, intégration continue et gestion des versions (Q2)  
  * Chapitre 22 : Planification agile, rotation des responsabilités et préparation à la soutenance  
* **Annexes Techniques**  
  * Annexe A : Glossaire unifié du projet  
  * Annexe B : Script SQL DDL complet et plans d'exécution EXPLAIN  
  * Annexe C : Cahiers de tests détaillés (PHP, JavaScript, Règles métiers et Recette E2E)

---

# **PARTIE I : GENÈSE, CADRE ACADÉMIQUE ET GAME DESIGN DOCUMENT**

## **Chapitre 1 : Positionnement du studio AbyssCore et exigences du référentiel RNCP42200**

### **1.1 Vision éditoriale et fiche d'identité du projet**

Porté par le studio académique **AbyssCore**, **Deep Strike** transpose la bataille navale classique en un jeu web compétitif en **chacun pour soi (Free-For-All)** réunissant 2 à 4 flottes simultanées (mode nominal à 3 et 4 joueurs). À plusieurs commandants, la victoire repose autant sur le ciblage tactique et la gestion de munitions spéciales limitées que sur l'arbitrage des menaces entre adversaires. Un chronomètre strict par tour garantit des parties nerveuses de 15 à 25 minutes, accessibles dès 8 ans.

## **1.2 Inscription dans le référentiel RNCP42200 Bloc 2**

Ce projet semestriel valide le Bloc 2 du titre RNCP42200 en imposant la création intégrale des trois socles techniques avant le développement métier.  
**Règle d'or de l'architecture (Isolation métier)**  
*Les trois frameworks maison — noyau Back-End PHP 8.2+, moteur Front-End JS ES6 et système de design Dart Sass — doivent demeurer strictement agnostiques du domaine métier (aucune référence aux navires, grilles ou parties de Deep Strike). Cette généricité est prouvée par le déploiement d'une seconde application autonome de moins de 300 lignes reposant sur ces mêmes socles.*

| Rubrique | Spécification de référence |
| :---- | :---- |
| **Œuvre / Studio** | Deep Strike — Studio AbyssCore (École .decode) |
| **Mode & Orientation** | Multijoueur Free-For-All (2 à 4 joueurs) — Angle A (Stratégie au tour par tour avec actions asymétriques et rejeu) |
| **Public & Durée** | Joueurs occasionnels et tacticiens dès 8 ans — 15 à 25 min (plafond réglementaire : 30 min) |
| **Stack technique** | Zéro framework tiers : PHP 8.2+ OO, JavaScript ES6 natif, Dart Sass, PostgreSQL 16 (3NF) |
| **Jalons clés** | Rendu final : mardi 19 janvier 2027 — Soutenance : mardi 26 janvier 2027 (10 min coll. \+ 20 min indiv.) |

### **1.3 Contraintes techniques et arbitrages initiaux**

1. Quorum multijoueur : Support obligatoire de 3+ joueurs humains simultanés sans rechargement de page (démontré au jalon J4 sur 3 navigateurs distincts), avec mode duel à 2 joueurs en variante.  
2. Exigences Angle A : 3+ actions tactiques distinctes, prévisualisation géométrique client revalidée côté serveur, chronomètre de tour avec action automatique et rejeu pas à pas complet.  
3. **Zéro dépendance externe :** PHP 8.2+ pur (Composer limité à l'autoload PSR-4 et aux tests), modules ES6 natifs sans bundler, et Dart Sass comme unique outil de compilation CSS.  
4. **Synchronisation sobre :** Server-Sent Events (SSE) avec repli en polling HTTP adaptatif.  
5. **Responsabilité individuelle :** Sprints de 2 semaines avec rotation des rôles ; l'échec d'un candidat sur un seul critère à l'oral individuel invalide l'ensemble du bloc.

| Référence | Domaine | Décision ou point à arbitrer | Échéance |
| :---- | :---- | :---- | :---- |
| **DEC-01** | Game Design | Mode Free-For-All (3–4 joueurs) retenu comme mode principal \+ mode duel (2 joueurs) optionnel. | Acté (01/12/2026) |
| **DEC-02** | Accessibilité | Cible abaissée à 8 ans et plus : interface épurée et règles immédiatement compréhensibles. | Acté (01/12/2026) |
| **DEC-03** | Design UI | Utilisation du plan Figma Starter ; planche graphique Spatiale programmée le 2 déc. à 14h15. | Acté (01/12/2026) |
| **DEC-04** | Gestion Git | Centralisation des commits initiaux sur `main` par Melvin Vallot avant bascule vers le flux PR. | Acté (01/12/2026) |
| **OUV-01** | Pédagogie | Validation enseignante de l'identité AbyssCore, du format 2–4 joueurs et des règles v1. | Avant le 05/12/2026 (J1) |
| **OUV-02** | Direction artistique | Arbitrage final entre l'univers « Océan — Kraken » et « Spatial » sur maquettes achevées. | Avant le 05/12/2026 (J1) |
| **OUV-03** | Base de données | Validation formelle du SGBD (PostgreSQL 16 retenu par défaut vs MariaDB 10.11) via ADR-01. | Avant le 10/12/2026 (J2) |
| **OUV-04** | Organisation | Affectation nominative des membres du groupe et validation de la matrice de rotation des rôles sur les trois sprints. | Avant le 05/12/2026 (J1) |

---

# **Chapitre 2 : Système de jeu, géométrie du plateau et règles d'engagement**

### **2.1 Boucle de jeu (Core Loop) en 4 phases**

1. **Salon et salle d'attente (**`WAITING`) : Création d'une table publique ou privée (code alphanumérique à 6 caractères) pour 2 à 4 joueurs. L'hôte lance la partie dès que tous les participants sont prêts.  
2. **Déploiement tactique (**`PLACING` — 90 s) : Placement secret des 5 navires sur la grille personnelle avec rotation possible. À l'expiration des 90 s, le serveur complète automatiquement toute flotte inachevée.  
3. **Engagement naval (**`IN_PROGRESS` — 45 s/tour) : Tour par tour cyclique tiré au sort. Le joueur actif sélectionne un adversaire en lice, choisit une capacité, prévisualise son empreinte et confirme son unique ordre (sans rejeu bonus après un coup au but).  
4. **Dénouement et rejeu (**`FINISHED`) : Fin immédiate dès qu'il ne reste qu'un seul survivant (ou au plafond de 30 min). Révélation de toutes les grilles, calcul des scores et accès au lecteur de rejeu pas à pas.

### **2.2 Plateau 12 × 12 et composition des flottes**

Chaque commandant opère sur une grille carrée de **12 × 12 cases** (colonnes `A..L`, lignes `1..12`, soit 144 cases) offrant l'espace nécessaire aux armes de zone sans allonger les parties à 4 joueurs. Chaque flotte compte **5 unités** pour **17 cases occupées** (densité initiale de **11,81 %**) :

| Code interne | Désignation (Univers Océan) | Désignation (Univers Spatial) | Longueur (cases) | Dotation |
| :---- | :---- | :---- | :---- | :---- |
| `CARRIER` | Porte-avions | Cuirassé Dreadnought | 5 cases | 1 unité |
| `BATTLESHIP` | Croiseur | Frégate lourde | 4 cases | 1 unité |
| `DESTROYER_1` | Contre-torpilleur Alpha | Destroyer d'assaut Alpha | 3 cases | 1 unité |
| `DESTROYER_2` | Contre-torpilleur Bravo | Destroyer d'assaut Bravo | 3 cases | 1 unité |
| `SUBMARINE` | Sous-marin | Corvette furtive | 2 cases | 1 unité |
| **Total flotte** | — | — | **17 cases** | **5 unités** |

### **2.3 Règles de gestion du déploiement (RG-PLA)**

* **RG-PLA-01 \[Délai\] :** Chronomètre serveur global de **90 secondes** dès l'entrée en phase `PLACING`.  
* **RG-PLA-02 \[Alignement\] :** Orientation strictly horizontale ou verticale (diagonales interdites).  
* **RG-PLA-03 \[Frontières\] :** Toutes les cases doivent appartenir aux intervalles `[A..L]` et `[1..12]`.  
* **RG-PLA-04 \[Exclusivité\] :** Aucun chevauchement autorisé entre navires d'une même flotte.  
* **RG-PLA-05 \[Adjacence\] :** Deux navires peuvent se toucher orthogonalement ou diagonalement (aucune zone tampon imposée).  
* **RG-PLA-06 \[Verrouillage\] :** Validation anticipée verrouillant la grille ; lancement immédiat dès que tous les joueurs ont validé.  
* **RG-PLA-07 \[Auto-placement\] :** Génération aléatoire valide par le serveur à l'échéance des 90 s pour les flottes incomplètes.  
* **RG-PLA-08 \[Confidentialité\] :** Coordonnées conservées exclusivement côté serveur jusqu'au naufrage complet du navire ou l'élimination du joueur.

---

# **Chapitre 3 : Arsenal tactique, gestion des incidents et automate d'états**

### **3.1 Capacités de combat et règles d'exécution (RG-TOU / RG-ACT)**

```
  1. TIR STANDARD (Illimité)       2. SONAR (2 / partie)         3. TORPILLE (1 / partie)
     Empreinte : 1 case               Empreinte : Zone 3 × 3        Empreinte : 3 cases alignées
     Effet     : Dégât direct         Effet     : Comptage privé    Effet     : Frappe multiple
     Diffusion : Publique             Diffusion : Privée (tireur)   Diffusion : Publique

         A   B   C   D                    A   B   C   D                 A   B   C   D
       ┌───┬───┬───┬───┐                ┌───┬───┬───┬───┐             ┌───┬───┬───┬───┐
     1 │   │   │   │   │              1 │ ░ │ ░ │ ░ │   │           1 │   │   │   │   │
       ├───┼───┼───┼───┤                ├───┼───┼───┼───┤             ├───┼───┼───┼───┤
     2 │   │ █ │   │   │              2 │ ░ │ 2 │ ░ │   │           2 │ █ │ █ │ █ │   │
       ├───┼───┼───┼───┤                ├───┼───┼───┼───┤             ├───┼───┼───┼───┤
     3 │   │   │   │   │              3 │ ░ │ ░ │ ░ │   │           3 │   │   │   │   │
       └───┴───┴───┴───┘                └───┴───┴───┴───┘             └───┴───┴───┴───┘
```

* **RG-TOU-01 à RG-TOU-05 \[Tour & Ciblage\] :** Ordre cyclique aléatoire ; **45 secondes** par tour pour cibler un adversaire actif et exécuter une action. Prévisualisation géométrique côté client systématiquement recalculée et validée par le serveur.  
* **RG-ACT-01 & RG-ACT-02 \[Tir standard —** `SHOT`**\] :** Munitions illimitées sur une case vierge (double tir interdit). Résultat `MISS` (dans l'eau) ou `HIT` (touché) ; lorsque toutes les cases d'un navire sont touchées, il passe à `SUNK` (coulé), sa silhouette est révélée à tous et le tireur marque **\+1 point**.  
* **RG-ACT-03 à RG-ACT-05 \[Sonar —** `SONAR`**\] : 2 charges** par partie. Sonde une zone de **3 × 3 cases** centrée sur la cible (tronquée à 6 cases sur un bord, 4 dans un angle) et renvoie un entier (`0..9`) indiquant le nombre de cases occupées par un navire (intactes ou touchées), sans infliger de dégâts. Le résultat chiffré est **strictement privé** au tireur ; les adversaires reçoivent uniquement une notification d'usage.  
* **RG-ACT-06 à RG-ACT-08 \[Torpille —** `TORPEDO`**\] : 1 charge** par partie. Frappe simultanément **3 cases consécutives** alignées horizontalement ou verticalement dans les limites du plateau (au moins 1 case doit être non explorée).

### **3.2 Incidents réseau, délais et sabordage (RG-INC)**

1. **RG-INC-01 \[Expiration du tour\] :** À `turn_deadline` (45 s), le serveur joue un **Tir standard automatique** (`is_auto = true`) sur une case vierge aléatoire d'un adversaire actif.  
2. **RG-INC-02 \[Reconnexion\] :** Fenêtre de grâce de **60 secondes** en cas de perte de connexion (le chronomètre de tour continue néanmoins de s'écouler).  
3. **RG-INC-03 & RG-INC-04 \[Sabordage\] :** Tout joueur atteignant **3 tours automatiques consécutifs** (compteur réinitialisé à chaque action manuelle) ou cliquant sur « Abandonner » est **sabordé** (`FORFEITED`) : sa flotte entière est détruite et révélée sans accorder de points de destruction aux adversaires.

### **3.3 Conditions de victoire et barème de points (RG-VIC)**

**RG-VIC-01 à RG-VIC-03 \[Victoire & Classement\] :** La partie s'achève dès qu'il ne subsiste qu'**1 survivant**. Les joueurs éliminés sont classés dans l'ordre chronologique inverse de leur élimination.  
**RG-VIC-04 \[Départage à 30 min\] :** Si la durée atteint le plafond de **30 minutes**, les survivants sont départagés selon : (1) le nombre de cases de navires encore intactes, (2) le nombre de navires adverses coulés, (3) le taux de précision global (`cases touchées / cases visées`).  
**RG-VIC-05 \[Formule de score\] :** Score \= Points de rang \+ (1 × Navires adverses coulés).

| Classement dans la partie | Points de rang attribués | Bonus par navire coulé | Score total (exemple avec 2 navires coulés) |
| :---- | :---- | :---- | :---- |
| **1er (Vainqueur)** | 10 points | \+1 point / navire | 12 points |
| **2e place** | 6 points | \+1 point / navire | 8 points |
| **3e place** | 3 points | \+1 point / navire | 5 points |
| **4e place** | 1 point | \+1 point / navire | 3 points |

## **3.4 Automate fini déterministe du cycle de vie d'une partie**

```
[Création salon] ──► [WAITING] ──(Annulation / Salon vide)──────────► [CANCELLED]
                        │
                        │ Lancement hôte (2..4 prêts)
                        ▼
                     [PLACING] (Chrono 90 s max)
                        │
                        │ Tous prêts OU expiration 90 s (auto-placement)
                        ▼
                   [IN_PROGRESS] (Tours 45 s / Plafond 30 min) ──(Abandon total)──► [ABANDONED]
                        │
                        │ 1 survivant restant OU plafond 30 min
                        ▼
                    [FINISHED] ──► Scores + Webhook HMAC + Rejeu
```

| État initial | Événement déclencheur | Conditions de garde | Traitements système exécutés | Nouvel état |
| :---- | :---- | :---- | :---- | :---- |
| *\*Initial\** | `POST /api/games` | Authentifié, `max_players` ∈ `[2..4]` | Génération code 6 car., création partie et inscription hôte | `WAITING` |
| `WAITING` | `POST /api/games/{id}/start` | Émetteur \= hôte, 2..4 joueurs prêts | Fixation `placement_deadline = T+90s`, notification SSE | `PLACING` |
| `WAITING` | Départ de tous les joueurs | `count(active_players) == 0` | Clôture définitive du salon sans attribution de points | `CANCELLED` |
| `PLACING` | Dernière flotte ou `T+90s` | Toutes les flottes conformes (auto-générées si expiration) | Tirage ordre des tours, `turn_deadline = T+45s`, `game_deadline = T+30m` | `IN_PROGRESS` |
| `IN_PROGRESS` | Action valide ou `T+45s` | `alive_players >= 2` après résolution | Écriture `moves`, mise à jour dégâts, `state_version++`, tour suivant | `IN_PROGRESS` |
| `IN_PROGRESS` | Élimination avant-dernier ou plafond 30 min | `alive_players == 1` ou `now >= game_deadline` | Calcul rangs/points, dispatch webhook `game.finished`, déblocage rejeu | `FINISHED` |
| `IN_PROGRESS` | Abandon simultané de tous les joueurs | `alive_players_count == 0` | Clôture exceptionnelle de la session sans vainqueur | `ABANDONED` |

---

# **PARTIE II : SPÉCIFICATIONS FONCTIONNELLES, EXPÉRIENCE UTILISATEUR ET ACCESSIBILITÉ**

## **Chapitre 4 : Référentiel des besoins utilisateurs (20 User Stories MoSCoW)**

### **4.1 Matrice de synthèse MoSCoW**

| Identifiant | Thème fonctionnel | Intitulé synthétique du besoin | Priorité | Sprint cible |
| :---- | :---- | :---- | :---- | :---- |
| `US-01` | Comptes & Sécurité | Inscription avec hachage sécurisé du mot de passe | **MUST** | Sprint 2 |
| `US-02` | Comptes & Sécurité | Authentification par jeton Bearer révocable et limiteur anti-bruteforce | **MUST** | Sprint 2 |
| `US-03` | Profil joueur | Consultation des statistiques et personnalisation de l'avatar | **SHOULD** | Sprint 2 |
| `US-04` | Salon multijoueur | Liste temps réel des parties ouvertes avec filtres par capacité (2/3/4) | **MUST** | Sprint 2 |
| `US-05` | Salon multijoueur | Création d'une table publique ou d'un salon privé avec code à 6 caractères | **MUST** | Sprint 2 |
| `US-06` | Salle d'attente | Suivi en direct des joueurs, statut « Prêt » et transfert automatique d'hôte | **MUST** | Sprint 2 |
| `US-07` | Phase de déploiement | Placement interactif et clavier des 5 navires sur grille 12 × 12 (rotation `R`) | **MUST** | Sprint 2 |
| `US-08` | Phase de déploiement | Auto-placement serveur aléatoire valide à l'expiration des 90 s | **MUST** | Sprint 2 |
| `US-09` | Phase de combat | Sélection par onglets de l'adversaire ciblé en mode 3 ou 4 joueurs | **MUST** | Sprint 2 |
| `US-10` | Phase de combat | Prévisualisation géométrique côté client et revalidation stricte serveur | **MUST** | Sprint 2 |
| `US-11` | Arsenal tactique | Exécution d'un Tir standard et révélation publique des navires coulés (+1 pt) | **MUST** | Sprint 2 |
| `US-12` | Arsenal tactique | Déploiement du Sonar (2/partie) avec résultat numérique privé au tireur | **MUST** | Sprint 2 |
| `US-13` | Arsenal tactique | Lancement de la Torpille (1/partie) sur 3 cases alignées | **MUST** | Sprint 2 |
| `US-14` | Cadence & Arbitrage | Chronomètre de 45 s par tour et tir automatique serveur à expiration | **MUST** | Sprint 2 |
| `US-15` | Résilience réseau | Reconnexion 60 s, abandon volontaire et sabordage au 3e tour auto | **MUST** | Sprint 2 |
| `US-16` | Dimension sociale | Messagerie instantanée de partie protégée contre les injections XSS et le spam | **SHOULD** | Sprint 2 |
| `US-17` | Fin de partie | Écran de podium, révélation complète des grilles et proposition de revanche | **MUST** | Sprint 2 |
| `US-18` | Analyse & Angle A | Lecteur de rejeu pas à pas chronologique d'une partie terminée | **MUST** | Sprint 3 |
| `US-19` | Compétition | Classement général agrégé (`v_rankings`) et historique personnel paginé | **MUST** | Sprint 3 |
| `US-20` | Conformité RGPD | Export portable JSON des données personnelles et suppression/anonymisation | **MUST** | Sprint 3 |

### **4.2 Critères d'acceptation détaillés par bloc fonctionnel**

* **Bloc A — Identités & Salon (US-01 à US-06) :**   
  * *US-01 / US-02 :* Pseudo unique (3–20 car. alphanumériques), email valide, mot de passe ≥ 8 car. haché via `password_hash` (Argon2id/Bcrypt). Jeton Bearer valable 24 h. Rejet HTTP `409` en cas de doublon et `429` après 5 échecs de connexion/minute par IP.  
  * *US-03 :* Statistiques cumulées (parties, victoires, précision, navires coulés) et mise à jour d'avatar contrôlée en taille et type MIME.  
  * *US-04 à US-06 :* Filtrage dynamique du salon sans rechargement ; génération de codes privés sans ambiguïté visuelle (ex. `K9M4X2`) ; bascule vers `PLACING` en \< 1 s au lancement ; transfert automatique du rôle d'hôte au joueur suivant si l'hôte quitte le salon.  
* **Bloc B — Déploiement & Combat (US-07 à US-16) :**   
* *US-07 / US-08 :* Retour visuel immédiat (vert/rouge) au placement souris ou clavier (`R` pour pivoter), validation serveur des 17 cases, ou complétion automatique à `placement_deadline`.  
  * *US-09 / US-10 :* Onglets nominatifs par adversaire actif (joueurs éliminés verrouillés). Survol illuminant l'empreinte exacte (1, 3×3 ou 3 alignées) ; payload minimal `{target_player_id, action_type, origin_x, origin_y, orientation}` recalculé par le serveur.  
* *US-11 à US-13 :* Mise à jour atomique des états (`MISS`, `HIT`, `SUNK`), crédit de \+1 pt par navire coulé, isolation stricte de `sonar_count` dans la réponse du tireur uniquement, et résolution simultanée des 3 cases de la Torpille.  
  * *US-14 à US-16 :* Tir auto à `turn_deadline`, incrément de `consecutive_auto_turns`, sabordage à 3 tours auto ou sur confirmation d'abandon. Chat limité à 240 caractères, échappé contre XSS et plafonné à 5 messages / 10 s.  
* **Bloc C — Dénouement, Rejeu, Classement & RGPD (US-17 à US-20) :**   
* *US-17 / US-18 :* Podium 1er–4e, grilles révélées, bouton « Rejouer avec ce groupe » créant un nouveau salon pré-lié. Lecteur de rejeu supportant avance, recul, lecture auto (1 coup/s) et saut direct au tour N.  
  * *US-19 / US-20 :* Classement paginé issu de `v_rankings`. Export JSON complet (`/api/users/me/export`) et suppression de compte (`/api/users/me`) révoquant les jetons et anonymisant l'utilisateur en « Commandant anonyme » pour préserver l'historique des adversaires.

---

# **Chapitre 5 : Cinématique des parcours et diagrammes de séquence**

### **5.1 Séquence 1 : Création de salon privé, salle d'attente et déploiement**

```
Client A (Hôte)        Client B / C           API PHP 8.2+            Base SQL (3NF)
      │                     │                      │                        │
      │── POST /api/games ────────────────────────►│                        │
      │   {max:3, private:true}                    │── INSERT games ───────►│
      │◄─ 201 Created {id:42, code:"K9M4X2"} ──────│◄─ game_id=42 ──────────│
      │                     │── POST /games/join ─►│── INSERT game_players ─►│
      │◄═ SSE: player_joined (B, C) ═══════════════│                        │
      │── PATCH /ready ─────┼── PATCH /ready ─────►│── UPDATE is_ready=1 ──►│
      │── POST /games/42/start ───────────────────►│── SET status=PLACING ─►│
      │◄═ SSE: phase_placing (deadline: T+90s) ═══►│                        │
      │── POST /fleet ──────┼── POST /fleet ──────►│── Validate 17 cells ──►│
      │                     │                      │── SET status=IN_PROG ─►│
      │◄═ SSE: game_started (turn: Client A) ═════►│                        │
```

### **5.2 Séquence 2 : Sonar privé, frappe de Torpille et élimination**

```
Client A (Actif)       Client B (Cible)       Client C (Tiers)        API PHP & SQL
      │                     │                      │                        │
      │── POST /games/42/actions (SONAR x:4, y:6) ─►│── BEGIN + FOR UPDATE ─►│
      │                     │                      │── Count 3x3 & log ────►│
      │◄─ 200 OK {sonar_count: 3, remaining: 1} ───│                        │
      │                     │◄═ SSE: move_played ══╪═ (sans sonar_count) ══►│
      │                     │                      │── POST /actions TORPEDO►│
      │                     │                      │── Last ship B SUNK ───►│
      │◄═ SSE: torpedo_hit + player_eliminated (grille complète B révélée) ═►│
```

### **5.3 Séquence 3 : Coup final, Webhook HMAC No-Code et Rejeu pas à pas**

```
Client Vainqueur        API PHP (GameEngine)        Base SQL (3NF)         Plateforme No-Code
      │── POST /actions (Dernier navire) ──►│── BEGIN + Compute ranks ────►│
      │                                     │── UPDATE status=FINISHED ───►│
      │◄─ 200 OK {finished} ────────────────│                              │
      │                                     │── POST /webhook (HMAC-SHA256)┼──► [Orchestration]
      │                                     │── Log webhook_deliveries ───►│
      │── GET /games/42/replay ────────────►│── SELECT ships & moves ─────►│
      │◄─ 200 OK {initial_fleets, ordered_moves[0..N]} ────────────────────│
```

---

# **Chapitre 6 : Ergonomie des interfaces, direction artistique et Design System**

## **6.1 Architecture ergonomique des six écrans (Mobile-First)**

L'application SPA (zéro rechargement) s'adapte du mobile compact (**390 × 844 px**) au poste de commandement desktop (**1440 × 940 px**) :

5. **Écran 1 — Authentification :** Double onglet Connexion / Inscription et sélecteur de thème (Sombre / Clair) dès l'en-tête.  
6. **Écran 2 — Salon principal (Lobby) :** Filtres rapides (2/3/4 joueurs), saisie directe de code privé, création de table et cartes des salons ouverts.  
7. **Écran 3 — Salle d'attente :** 4 emplacements joueurs, statut « Prêt », copie en un clic du code d'invitation, chat pré-partie et bouton de lancement hôte.  
8. **Écran 4 — Théâtre d'opérations (Écran de partie) :** 

```
  POSTE DE COMMANDEMENT DESKTOP (1440 × 940 px)
  ┌─────────────────────────┬───────────────────────────────────────┬─────────────────────────┐
  │ COLONNE GAUCHE (320 px) │ COLONNE CENTRALE (760 px)             │ COLONNE DROITE (320 px) │
  │                         │                                       │                         │
  │ Ma Flotte (Grille 12×12)│ Onglets Cibles : [Adv. 1] [Adv. 2]    │ Adversaires en miniature│
  │ ┌─────────────────────┐ │ Barre de statut : Tour de Vous (38s)  │ ┌──────────┬──────────┐ │
  │ │ A B C D E F G H I J │ │ ┌───────────────────────────────────┐ │ │ Adv. 2   │ Adv. 3   │ │
  │ │ 1..12 (Navires +    │ │ │                                   │ │ │ 11/17    │ ÉLIMINÉ  │ │
  │ │        Impacts)     │ │ │   GRILLE CIBLE INTERACTIVE 12×12  │ │ │          │ (Révélée)│ │
  │ └─────────────────────┘ │ │   (Prévisualisation Tir / Sonar /  │ │ └──────────┴──────────┘ │
  │                         │ │    Torpille + Retour clavier)     │ │                         │
  │ État des 5 navires :    │ │                                   │ │ Journal de bord & Chat  │
  │ ■ Porte-avions (5/5)    │ └───────────────────────────────────┘ │ ┌─────────────────────┐ │
  │ ■ Croiseur     (3/4)    │                                       │ │ [T12] Vous -> Adv1  │ │
  │ ■ C-Torpilleur (3/3)    │ Arsenal tactique :                    │ │       Torpille: 2 HIT│ │
  │ ■ C-Torpilleur (0/3) X  │ [1: Tir ∞] [2: Sonar (2)] [3: Torp(1)]│ │ [T11] Adv2 -> Vous  │ │
  │ ■ Sous-marin   (2/2)    │ [Pivoter (R)]   [CONFIRMER L'ORDRE]   │ │       Tir C4: MISS  │ │
  └─────────────────────────┴───────────────────────────────────────┴─────────────────────────┘
```

*Sur Mobile (390 × 844 px) :* La grille cible occupe la majorité de l'écran (cellules tactiles ≥ 28 × 28 px), accompagnée des onglets adversaires, de la barre d'actions tactiques et d'un tiroir inférieur rétractable (`.ds-drawer`) regroupant sa propre flotte et le journal de bord.

9. **Écran 5 — Dénouement et Rejeu :** Podium final, tableau analytique des scores, grilles révélées côte à côte et barre de transport du rejeu pas à pas.  
10. **Écran 6 — Profil et Classement :** Statistiques individuelles, historique paginé des parties, classement général et contrôles RGPD (export/suppression).

## **6.2 Direction artistique : étude comparative Océan vs Spatial**

L'équipe a engagé la conception de deux univers visuels distincts dans Figma afin de valider le meilleur compromis entre lisibilité tactique dès huit ans et identité forte pour le studio AbyssCore :

| Critère d'évaluation | Univers A : Océan & Abysses (Kraken) | Univers B : Conquête Spatiale (Nébuleuses) |
| :---- | :---- | :---- |
| **Cohérence sémantique** | Alignement direct avec **AbyssCore** et le lexique naval (porte-avions, sous-marin, sonar, torpille). | Transposition SF cohérente avec **Deep Strike** (cuirassés, frégates, sondes orbitales, salves plasma). |
| **Palette chromatique** | Bleu abysmal (`#071324`), bleu sonar (`#00E5FF`), corail alerte (`#FF4D4D`), sable doré (`#F5B041`). | Indigo cosmique (`#0B0D1E`), cyan stellaire (`#38BDF8`), magenta plasma (`#F43F5E`), ambre (`#FBBF24`). |
| **Lisibilité sur grille 12 × 12** | Contraste élevé et repères immédiats dès 8 ans. | Esthétique moderne mais risque de surcharge si l'arrière-plan nébuleux est trop dense. |
| **État d'avancement Figma** | Maquettes Desktop (1440×940) et Mobile (390×844) de l'écran de partie finalisées. | Planche finalisée pour le 2 déc. en vue de l'arbitrage J1. |

## **6.3 Inventaire des 14 composants génériques du Design System**

| Composant BEM | Rôle fonctionnel | Variantes et états supportés |
| :---- | :---- | :---- |
| `.ds-button` | Déclenchement d'action primaire ou secondaire | `--primary`, `--secondary`, `--danger`, `--ghost`, `:disabled`, `--loading` |
| `.ds-input` | Champ de saisie formulaire avec étiquette et erreur | `--text`, `--password`, `--code`, `--invalid`, message d'aide ARIA |
| `.ds-badge` | Indicateur compact de statut ou de compteur | `--info`, `--success`, `--warning`, `--danger`, `--neutral` |
| `.ds-card` | Conteneur structuré avec en-tête, corps et pied | `--elevated`, `--outlined`, `--interactive`, `--eliminated` |
| `.ds-modal` | Fenêtre de dialogue superposée avec piège à focus | `--sm`, `--md`, `--lg`, fermeture par `Échap` et clic arrière-plan |
| `.ds-tabs` | Navigation par onglets synchronisée au clavier | `--horizontal`, `--pills`, indication de notification active |
| `.ds-toast` | Notification éphémère non bloquante | `--info`, `--success`, `--warning`, `--error`, fermeture manuelle |
| `.ds-timer-bar` | Jauge temporelle animée avec seuil critique | `--normal`, `--warning` (\< 15 s), `--critical` (\< 5 s) |
| `.ds-grid-matrix` | Grille bidimensionnelle interactive à coordonnées | Taille paramétrable (`12×12`), modes sélection, survol de zone, lecture seule |
| `.ds-avatar` | Représentation visuelle d'un utilisateur | `--xs`, `--sm`, `--md`, `--lg`, indicateur de présence en ligne |
| `.ds-table` | Tableau responsive avec tri/pagination | `--striped`, `--compact`, en-têtes `scope="col"` |
| `.ds-chat-feed` | Flux chronologique de messages avec saisie intégrée | Défilement automatique intelligent, horodatage, badge système |
| `.ds-drawer` | Panneau latéral ou inférieur rétractable (mobile) | `--bottom`, `--right`, poignée tactile et bouton de bascule |
| `.ds-skeleton` | Gabarit de chargement animé avant réception API | `--text`, `--card`, `--grid` (désactivé si `prefers-reduced-motion`) |

---

# **Chapitre 7 : Exigences d'accessibilité numérique et conformité RGAA**

## **7.1 Matrice des exigences techniques RGAA**

| Thématique RGAA | Exigence appliquée dans Deep Strike | Implémentation technique |
| :---- | :---- | :---- |
| **1\. Images & Icônes** | Toute icône porteuse de sens possède une alternative textuelle ; les éléments purement décoratifs sont masqués aux technologies d'assistance. | Attribut `aria-hidden="true"` sur les SVG décoratifs ; `aria-label` explicite sur les boutons d'action et états de navires. |
| **3\. Couleurs & Contrastes** | Ratio minimal **4,5:1** (textes) et **3:1** (composants/grilles) ; aucune information par la couleur seule. | Double codage systématique : couleur \+ forme \+ symbole (`×` Touché, `•` Dans l'eau, hachures Coulé, chiffre encadré Sonar). |
| **6\. Navigation Clavier** | Parcours complet de l'application et pilotage intégral de la grille 12 × 12 sans souris. | `Roving tabindex` sur la grille (flèches directionnelles), touche `R` (pivoter), `1/2/3` (armes), `Entrée` (valider), `:focus-visible`. |
| **7\. Scripts & Composants riches** | Restitution vocale dynamique des événements de jeu et gestion stricte du focus dans les modales. | Service `A11yAnnouncer` pilotant deux régions `aria-live="polite"` (journal) et `aria-live="assertive"` (alertes chrono, résultat Sonar privé). |
| **8\. Structuration HTML** | Sémantique HTML5 rigoureuse et hiérarchie logique des titres sur chaque vue SPA. | Balises natives (`<header>`, `<main>`, `<nav>`, `<section>`, `<table>`, `<button>`), mise à jour de `document.title` à chaque route. |
| **10\. Présentation & Mouvement** | Respect des préférences système d'affichage et d'animation de l'utilisateur. | Support `@media (prefers-reduced-motion: reduce)` et mise en page fluide sans perte d'information à 200 %. |

## **7.2 Documentation utilisateur accessible (Q4)**

Afin d'accompagner les joueurs dès 8 ans et le jury lors du jeu de rôles de soutenance, l'équipe livrera une documentation utilisateur en deux formats complémentaires accessibles : une **aide interactive intégrée à l'application** (HTML sémantique structuré, navigable au clavier, schémas commentés) et un **manuel joueur téléchargeable au format PDF balisé** respectant l'ordre de lecture des lecteurs d'écran (NVDA / VoiceOver), complétés par un guide de prise en main rapide de 10 minutes.

# **PARTIE III : ARCHITECTURE LOGICIELLE DES TROIS FRAMEWORKS MAISON**

# **Chapitre 8 : Principe d'isolation métier et organisation du dépôt Git**

## **8.1 Application stricte de la règle d'or**

Les trois socles (`frameworks/php-core`, `frameworks/js-ui`, `frameworks/sass-kit`) sont développés comme des bibliothèques génériques indépendantes. Aucune classe, fonction ou feuille de style de ces répertoires ne peut importer de code métier ni utiliser le lexique du jeu. Cette isolation est vérifiée lors des revues de Pull Requests et démontrée par une **seconde mini-application autonome de moins de 300 lignes** (gestionnaire de tableau Kanban collaboratif) assemblée exclusivement à partir de ces trois frameworks.

## **8.2 Arborescence normalisée du dépôt Git**

```
  ProjetSemestriel_DeepStrike/
  ├── frameworks/                     # SOCLES GÉNÉRIQUES (Strictement agnostiques du jeu)
  │   ├── php-core/                   # Framework Back-End PHP 8.2+ (Namespace AbyssCore\Core)
  │   │   ├── Http/                   # Request, Response, JsonResponse, StreamResponse

  │   │   ├── Middleware/             # MiddlewareInterface, CorsMiddleware, RateLimitMiddleware, AuthMiddleware
  │   │   ├── Container/              # Container (Autowiring par ReflectionClass)
  │   │   ├── Middleware/             # MiddlewareInterface, CorsMiddleware, RateLimitMiddleware
  │   │   ├── Database/               # Connection, QueryBuilder, MigrationRunner, AbstractRepository
  │   │   ├── Validation/             # Validator (10 règles génériques), ValidationException
  │   │   ├── Security/               # TokenGenerator, HmacSigner, PasswordHasher
  │   │   ├── Events/                 # EventDispatcher, EventInterface, ListenerInterface
  │   │   └── Console/                # ApplicationCli, CommandInterface
  │   ├── js-ui/                      # Framework Front-End ES6 (Modules natifs sans bundler)
  │   │   ├── core/                   # Component.js, vdom.js, diff.js, renderer.js
  │   │   ├── router/                 # HistoryRouter.js, RouteGuard.js
  │   │   ├── http/                   # HttpClient.js (Promises, timeout, retry)
  │   │   ├── sync/                   # LiveChannel.js (SSE + Polling adaptatif + PageVisibility)
  │   │   ├── validation/             # typeChecker.js
  │   │   └── a11y/                   # A11yAnnouncer.js, FocusTrap.js
  │   └── sass-kit/                   # Framework CSS Dart Sass (ITCSS + BEM + Tokens)
  │       ├── abstracts/              # _tokens.scss, _functions.scss, _mixins.scss
  │       ├── base/                   # _reset.scss, _typography.scss, _a11y.scss
  │       ├── layout/                 # _grid.scss, _containers.scss
  │       ├── components/             # _button.scss, _grid-matrix.scss, _modal.scss, _tabs.scss...
  │       ├── utilities/              # _spacing.scss, _display.scss, _text.scss
  │       └── themes/                 # _dark.scss, _light.scss
  ├── app/                            # DOMAINE MÉTIER DEEP STRIKE (Namespace AbyssCore\Game)
  │   ├── Controllers/                # AuthController, GameController, ActionController, ReplayController
  │   ├── Domain/                     # Board, Ship, FleetValidator, ShotResolver, SonarResolver, TorpedoResolver
  │   ├── Services/                   # MatchmakingService, TurnTimeoutService, ScoringService, AiCommanderService
  │   ├── Repositories/               # UserRepository, GameRepository, MoveRepository, RankingRepository
  │   └── Webhooks/                   # GameEventWebhookListener
  ├── mini-app-demo/                  # Seconde application de démonstration (< 300 lignes)
  ├── public/                         # Point d'entrée unique index.php et assets compilés
  ├── database/                       # Migrations SQL versionnées et script de seed (1 050 parties)
  ├── tests/                          # Cahiers automatisés PHP, JS et règles métiers
  ├── docker/                         # Dockerfile PHP/Nginx et docker-compose.yml
  └── docs/                           # Contrat OpenAPI 3, ADR-01 à ADR-06, guide de style et manuels
```

# **Chapitre 9 : Architecture Back-End PHP 8.2+ orienté objet (B1)**

## **9.1 Cycle de vie d'une requête HTTP**

Nginx redirige tout le trafic vers le contrôleur frontal `public/index.php` qui exécute un pipeline déterministe :

11. 

```
Requête HTTP ──► [index.php (.env + PSR-4)] ──► [Middlewares : CORS -> RateLimit -> Auth]
                                                                    │
Réponse JSON ◄── [ExceptionHandler / JsonResponse] ◄── [Contrôleur] ◄── [Router + DI Container]
```

12. **Initialisation :** Chargement `.env`, autoloader PSR-4 et conteneur d'injection de dépendances.  
13. **Middlewares :** Traversée de `CorsMiddleware`, `RateLimitMiddleware` (fenêtre glissante) et `AuthMiddleware` (jeton Bearer ou clé `X-Admin-Key`).  
14. **Routage & DI :** Le `Router` résout l'URI et type les paramètres (`{id:int}`, `{code:alpha}`), puis le `Container` instancie automatiquement le contrôleur et ses dépendances par introspection (`ReflectionClass`).  
15. **Réponse & Erreurs :** Retour via `JsonResponse` ou `StreamResponse` (SSE) ; toute exception est interceptée par `ExceptionHandler` et convertie en enveloppe JSON normalisée.

## **9.2 Diagramme de classes UML du framework PHP (18 classes et interfaces)**

```
┌──────────────────────────┐        ┌──────────────────────────┐
│   «interface»            │        │   Container              │
│   ContainerInterface     │◄───────│   - bindings / instances │
│   + get() / + has()      │        │   + bind() / singleton() │
└──────────────────────────┘        │   + resolve(string)      │
                                    └─────────────┬────────────┘
┌──────────────────────────┐        ┌─────────────▼────────────┐
│   Request                │───────►│   Router                 │
│   - method, uri, headers │        │   + get/post/patch/delete│
└──────────────────────────┘        │   + dispatch(Request)    │
┌──────────────────────────┐        └─────────────┬────────────┘
│   «interface»            │                      │
│   MiddlewareInterface    │───────►┌─────────────▼────────────┐
│   + process(Req, next)   │        │   Response               │
└────────────▲─────────────┘        └──────┬────────────┬──────┘
             │                             │            │
   Cors / RateLimit / Auth           JsonResponse  StreamResponse

┌──────────────────────────┐        ┌──────────────────────────┐
│   Connection (PDO)       │◄───────│   QueryBuilder           │
│   + begin/commit/rollBack│        │   + select/where/insert  │
└──────────────────────────┘        └─────────────▲────────────┘
┌──────────────────────────┐        ┌─────────────┴────────────┐
│   Validator (10 règles)  │        │   AbstractRepository     │
└──────────────────────────┘        └──────────────────────────┘
┌──────────────────────────┐        ┌──────────────────────────┐
│   EventDispatcher        │───────►│   HmacSigner             │
└──────────────────────────┘        └──────────────────────────┘
```

### **9.3 Principes SOLID et patrons de conception documentés**

| Patron de conception | Classes impliquées | Rôle dans l'architecture |
| :---- | :---- | :---- |
| **Singleton / Shared** | `Container`, `Connection` | Garantit l'unicité de la connexion PDO par requête HTTP. |
| **Factory (Fabrique)** | `ResponseFactory`, `ActionResolverFactory` | Instancie dynamiquement la réponse HTTP ou le résolveur tactique selon l'ordre reçu. |
| **Strategy (Stratégie)** | `ActionResolverInterface` (`Shot`, `Sonar`, `Torpedo`) | Encapsule les règles géométriques, de dégâts et de confidentialité de chaque arme. |
| **Repository** | `AbstractRepository`, `GameRepository`, `MoveRepository` | Isole la logique métier de la syntaxe SQL via requêtes préparées `QueryBuilder`. |
| **Observer (Répartiteur d'événements)** | `EventDispatcher`, `GameEventWebhookListener` | Découple la fin de partie ou un signalement chat de l'émission des webhooks signés. |

# **Chapitre 10 : Architecture Front-End JavaScript ES6 natif et Virtual DOM (B3)**

## **10.1 Cycle de rendu réactif et réconciliation Virtual DOM**

Le framework `js-ui` s'appuie sur la classe abstraite `Component` et la fabrique d'objets virtuels `h(tag, props, ...children)` :

```
Action / SSE ──► setState() ──► render() [Nouvel arbre VDOM] ──► diff() ──► patch(DOM) ──► A11yAnnouncer
```

L'algorithme `diff` compare l'ancien arbre virtuel au nouveau et n'applique que les mutations minimales au DOM réel (`patch`), préservant le focus clavier lors des rafraîchissements de chronomètres et de grilles.

## **10.2 Briques natives et synchronisation hybride sobre**

16. **Protection XSS native :** Tout texte enfant d'un nœud VDOM est inséré via `document.createTextNode()` ; aucun `innerHTML` n'est utilisé sur les données utilisateurs.  
17. **Routeur SPA (**`HistoryRouter`**) :** Pilotage via `pushState`/`popstate`, routes paramétrées (`/games/:id`, `/replay/:id`), gardes `AuthGuard` et page 404\.  
18. **Client HTTP (**`HttpClient`**) :** Encapsulation de `fetch` avec injection automatique du jeton Bearer, timeout `AbortController` (8 s) et réessai sur erreur transitoire.  
19. **Validation runtime (**`typeChecker`**) :** Contrôle des `props` de composants et des schémas JSON reçus de l'API.  
20. **Synchronisation hybride (**`LiveChannel`**) :** Canal principal **SSE** (`/api/games/{id}/stream`) poussant uniquement les deltas (`version > last_version`), avec repli automatique en **polling HTTP adaptatif** (`/api/games/{id}/state?since_version=N`) cadencé à **1,5 s** pendant le tour actif (ou \< 10 s restantes), **4 s** pendant le tour adverse, et **mis en pause** via l'API `Page Visibility` lorsque l'onglet est masqué.

## **Chapitre 11 : Architecture des feuilles de styles Dart Sass et tokens (B5)**

Le socle `sass-kit` combine l'architecture en 7 couches **ITCSS** et le nommage **BEM** (`.ds-bloc__element--modificateur`) :

| Couche ITCSS | Répertoire | Responsabilités |
| :---- | :---- | :---- |
| **1\. Settings** | `abstracts/_tokens.scss` | Maps Sass (couleurs, typographie, espacements, rayons, z-index) compilées en variables CSS `--ds-*`. |
| **2\. Tools** | `abstracts/_functions.scss`, `_mixins.scss` | Fonctions (`rem()`, `fluid-size()`, `contrast-color()`, `token()`) et mixins (`respond-to`, `flex-center`, `focus-ring`, `theme-aware`). |
| **3\. Generic** | `base/_reset.scss` | Normalisation moderne (`box-sizing: border-box`) et réinitialisation des formulaires. |
| **4\. Elements** | `base/_typography.scss`, `_a11y.scss` | Styles des balises HTML5 sémantiques et utilitaires d'accessibilité (`.sr-only`, anneaux de focus). |
| **5\. Objects** | `layout/_grid.scss`, `_containers.scss` | Grille responsive 12 colonnes générée par `@for` et conteneurs fluides. |
| **6\. Components** | `components/*.scss` | Styles isolés des 14 composants génériques du Design System. |
| **7\. Utilities & Themes** | `utilities/*.scss`, `themes/*.scss` | Classes utilitaires générées par `@each` et thèmes `[data-theme="dark"]` / `[data-theme="light"]`. |

---

# **PARTIE IV : PERSISTANCE DES DONNÉES, CONTRAT D'API ET CHOIX D'ARCHITECTURE**

# **Chapitre 12 : Modélisation relationnelle (MCD/MLD 3NF), concurrence et optimisation SQL**

## **12.1 Schéma relationnel en 3e forme normale (10 tables \+ 1 vue)**

```
  ┌──────────────┐       ┌──────────────┐       ┌──────────────────┐
  │    users     │──1:N─►│    tokens    │       │webhook_deliveries│
  └──────┬───────┘       └──────────────┘       └──────────────────┘
         │ 1:N
         ▼
  ┌──────────────┐       ┌──────────────┐       ┌──────────────────┐
  │ game_players │◄─N:1──│    games     │──1:N─►│     messages     │
  └───┬──────┬───┘       └──────┬───────┘       └──────────────────┘
      │      │                  │ 1:N
      │      │ 1:N              ▼
      │      └──────────►│    moves     │       ┌──────────────────┐
      │ 1:N              └──────────────┘       │   invitations    │
      ▼                                         └──────────────────┘
  ┌──────────────┐       ┌──────────────┐
  │    ships     │──1:N─►│  ship_cells  │
  └──────────────┘       └──────────────┘
```

| Table SQL | Colonnes principales | Contraintes d'intégrité et index |
| :---- | :---- | :---- |
| `users` | `id`, `username`, `email`, `password_hash`, `avatar_url`, `role`, `is_banned`, `created_at`, `deleted_at` | `PK(id)`, `UNIQUE(username)`, `UNIQUE(email)`, `CHECK(role IN ('PLAYER','ADMIN'))` |
| `tokens` | `id`, `user_id`, `token_hash`, `expires_at`, `revoked_at`, `created_at` | `PK(id)`, `FK(user_id) -> users.id`, `UNIQUE(token_hash)`, `INDEX(expires_at)` |
| `games` | `id`, `code`, `is_private`, `status`, `max_players`, `host_user_id`, `current_turn_user_id`, `turn_number`, `state_version`, `placement_deadline`, `turn_deadline`, `game_deadline`, `winner_user_id`, `created_at`, `finished_at` | `PK(id)`, `UNIQUE(code)`, `CHECK(max_players BETWEEN 2 AND 4)`, `INDEX(status, is_private, created_at)` |
| `game_players` | `id`, `game_id`, `user_id`, `seat_order`, `is_ready`, `is_ai`, `status`, `sonar_remaining`, `torpedo_remaining`, `consecutive_auto_turns`, `last_seen_at`, `eliminated_at`, `final_rank`, `points_earned` | `PK(id)`, `UNIQUE(game_id, user_id)`, `UNIQUE(game_id, seat_order)`, `CHECK(sonar_remaining BETWEEN 0 AND 2)`, `CHECK(torpedo_remaining BETWEEN 0 AND 1)` |
| `ships` | `id`, `game_player_id`, `ship_type`, `size`, `orientation`, `is_sunk`, `sunk_at_turn` | `PK(id)`, `FK(game_player_id) -> game_players.id ON DELETE CASCADE`, `CHECK(size BETWEEN 2 AND 5)` |
| `ship_cells` | `id`, `ship_id`, `game_player_id`, `coord_x`, `coord_y`, `is_hit`, `hit_at_turn` | `PK(id)`, `UNIQUE(game_player_id, coord_x, coord_y)` (empêche tout chevauchement en base), `CHECK(coord_x BETWEEN 0 AND 11 AND coord_y BETWEEN 0 AND 11)` |
| `moves` | `id`, `game_id`, `turn_number`, `actor_player_id`, `target_player_id`, `action_type`, `origin_x`, `origin_y`, `orientation`, `result_payload_json`, `sonar_count`, `is_private`, `is_auto`, `created_at` | `PK(id)`, `FK(game_id)`, `INDEX(game_id, turn_number)` |
| `messages` | `id`, `game_id`, `user_id`, `content`, `is_flagged`, `created_at` | `PK(id)`, `FK(game_id)`, `FK(user_id)`, `INDEX(game_id, created_at)` |
| `invitations` | `id`, `game_id`, `sender_id`, `recipient_id`, `status`, `expires_at` | `PK(id)`, `FK(game_id)`, `FK(sender_id)`, `FK(recipient_id)` |
| `webhook_deliveries` | `id`, `event_type`, `payload_json`, `signature_hmac`, `http_status`, `attempt_count`, `created_at` | `PK(id)`, `INDEX(event_type, created_at)` |

La vue SQL `v_rankings` agrège les performances des comptes actifs via `RANK() OVER (ORDER BY total_points DESC, total_wins DESC)`.

## **12.2 Verrouillage transactionnel et optimisation EXPLAIN**

Pour prévenir toute condition de course entre une action joueur et l'expiration du chronomètre de 45 s, chaque mutation ouvre une transaction (`BEGIN`), pose un verrou pessimiste `SELECT * FROM games WHERE id = :id FOR UPDATE`, valide les préconditions atomiquement, incrémente `state_version` et exécute `COMMIT`.  
Sur le jeu de démonstration (**1 050 parties** et **45 000 coups**), trois requêtes critiques sont optimisées par index composites :

| Requête ciblée | Problème sans index | Index composite appliqué | Gain mesuré via EXPLAIN |
| :---- | :---- | :---- | :---- |
| **R1 — Filtrage du salon**`GET /api/games` | Balayage complet (`ALL`) \+ `Using filesort` | `idx_games_lobby (status, is_private, created_at DESC)` | Accès `ref` ordonné sans tri mémoire. |
| **R2 — Historique de rejeu**`GET /api/games/{id}/replay` | Lecture dispersée \+ tri sur `turn_number` | `idx_moves_replay (game_id, turn_number ASC)` | Balayage par plage (`range`) sans `filesort`. |
| **R3 — Classement général**`GET /api/rankings` | Agrégation coûteuse par jointure complète | `idx_gp_ranking (user_id, status, final_rank, points_earned)` | Index couvrant (`Using index`), \> 80 % de lectures disque évitées. |

# **Chapitre 13 : Contrat d'interface REST OpenAPI 3 et schémas d'échange**

## **13.1 Enveloppe d'erreur standardisée (`application/json` UTF-8)**

```json
{
  "error": {
    "code": "INVALID_GAME_ACTION",
    "message": "Il n'est pas possible d'utiliser le Sonar : quota épuisé pour cette partie.",
    "details": {
      "action_type": "SONAR",
      "remaining_charges": 0
    },
    "timestamp": "2026-12-15T14:22:08Z"
  }
}
```

## **13.2 Inventaire des 21 endpoints REST**

| Méthode | Endpoint | Auth | Rôle fonctionnel | Codes HTTP |
| :---- | :---- | :---- | :---- | :---- |
| `POST` | `/api/auth/register` | Public | Création d'un compte joueur et émission du premier jeton | `201, 409, 422` |
| `POST` | `/api/auth/login` | Public | Authentification par identifiants et création de session Bearer | `200, 401, 429` |
| `POST` | `/api/auth/logout` | Bearer | Révocation immédiate du jeton actif | `204, 401` |
| `GET` | `/api/users/me` | Bearer | Récupération du profil et des statistiques du joueur connecté | `200, 401` |
| `PATCH` | `/api/users/me` | Bearer | Mise à jour du pseudonyme ou de l'avatar | `200, 409, 422` |
| `GET` | `/api/users/me/export` | Bearer | Export portable RGPD de toutes les données personnelles (JSON) | `200, 401` |
| `DELETE` | `/api/users/me` | Bearer | Suppression / anonymisation irréversible du compte (RGPD) | `204, 401` |
| `GET` | `/api/games` | Bearer | Liste filtrable des parties ouvertes dans le salon | `200, 401` |
| `POST` | `/api/games` | Bearer | Création d'une nouvelle partie publique ou privée (2..4 joueurs) | `201, 422` |
| `POST` | `/api/games/join` | Bearer | Rejoindre une table ouverte par identifiant ou privée par code | `200, 403, 404, 409` |
| `PATCH` | `/api/games/{id}/ready` | Bearer | Bascule du statut « Prêt » du joueur dans la salle d'attente | `200, 403, 409` |
| `POST` | `/api/games/{id}/start` | Bearer | Lancement de la phase de déploiement par l'hôte (2 à 4 prêts) | `200, 403, 422` |
| `POST` | `/api/games/{id}/fleet` | Bearer | Soumission et validation serveur des 5 navires (17 cases) | `200, 403, 422` |
| `POST` | `/api/games/{id}/actions` | Bearer | Exécution d'un Tir, d'un Sonar ou d'une Torpille | `200, 403, 409, 422` |
| `POST` | `/api/games/{id}/forfeit` | Bearer | Abandon volontaire et sabordage immédiat de la flotte | `200, 403, 409` |
| `GET` | `/api/games/{id}/state` | Bearer | Récupération de l'état synchronisé (filtré selon le joueur) | `200, 403, 404` |
| `GET` | `/api/games/{id}/stream` | Bearer | Flux temps réel Server-Sent Events (SSE) des événements de partie | `200, 401, 403` |
| `GET` | `/api/games/{id}/replay` | Bearer | Historique complet coup par coup d'une partie terminée | `200, 403, 404` |
| `POST` | `/api/games/{id}/messages` | Bearer | Envoi d'un message dans le chat de la partie | `201, 422, 429` |
| `GET` | `/api/rankings` | Bearer | Consultation paginée du classement général (`v_rankings`) | `200, 401` |
| `POST` | `/api/admin/users/{id}/moderate` | AdminKey | Suspension ou levée de sanction d'un compte depuis l'outil interne `POST` `/api/admin/users/{id}/moderate` AdminKey Suspension ou levée de sanction depuis l'outil interne `200, 401, 404`  | `200, 401, 404` |

# **Chapitre 14 : Registre des décisions d'architecture (ADR-01 à ADR-06)**

Chaque décision structurante prise par le studio AbyssCore est formalisée selon le standard ADR (Contexte, Décision, Alternatives écartées, Conséquences) :

* **ADR-01 — SGBD PostgreSQL 16 :** Choisi pour la robustesse des transactions ACID, du verrouillage `FOR UPDATE` et des fonctions de fenêtrage SQL (`RANK()`), tout en maintenant la compatibilité MariaDB 10.11.  
* **ADR-02 — Algorithme de diffing VDOM linéaire O(n) :** Comparaison par type, clés explicites et attributs permettant de préserver le focus clavier sur la grille 12 × 12\.  
* **ADR-03 — Synchronisation hybride SSE \+ Polling adaptatif :** Latence \< 300 ms en SSE et sobriété réseau via repli polling modulé par `Page Visibility`.  
* **ADR-04 — Jetons Bearer opaques hachés en SHA-256 :** Jetons aléatoires 256 bits stockés sous forme d'empreinte en base permettant une révocation immédiate sans dépendance JWT externe.  
* **ADR-05 — Conteneur DI PHP par** `ReflectionClass` **avec cache :** Découplage total des services et testabilité unitaire native.  
* **ADR-06 — Architecture Dart Sass ITCSS \+ Design Tokens (**`--ds-*`**) :** Bascule instantanée entre thèmes clair et sombre sans rechargement CSS.

# **PARTIE V : SÉCURITÉ, CONFORMITÉ RGPD, INTELLIGENCE ARTIFICIELLE ET NO-CODE**

# **Chapitre 15 : Analyse des risques et architecture de sécurité applicative**

Dans une application web multijoueur compétitive dont le code client est exécuté directement dans le navigateur des utilisateurs, toute faille de conception ou de contrôle côté serveur compromet l'équité des parties. L'équipe a identifié huit scénarios de menaces majeurs et défini pour chacun des mesures de protection natives :

| Réf. | Scénario de menace | Prob. | Impact | Mesures de prévention et d'atténuation |
| :---- | :---- | :---- | :---- | :---- |
| `RSK-01` | Inspection réseau pour lire les navires ou un Sonar adverse | Élevée | Critique | Filtrage DTO strict dans `GameStateSerializer` : navires intacts omis et `sonar_count` renvoyé uniquement au tireur. |
| `RSK-02` | Falsification d'actions API (hors tour, dépassement quota) | Élevée | Critique | Arbitrage serveur intégral sous transaction SQL : vérification tour actif, munitions et bornes géométriques. |
| `RSK-03` | Concurrence entre validation joueur et expiration 45 s | Moyenne | Élevé | Verrou pessimiste `SELECT ... FOR UPDATE` sur `games` et contrôle atomique de `turn_number` / `turn_deadline`. |
| `RSK-04` | Injection SQL via filtres, codes ou pagination | Moyenne | Critique | Requêtes préparées PDO exclusives et validation typée des paramètres dans le routeur. |
| `RSK-05` | Injection XSS via chat de partie ou pseudonymes | Élevée | Élevé | Échappement natif via `createTextNode()` dans le VDOM et assainissement serveur. |
| `RSK-06` | Force brute sur `/login` ou spam dans le chat | Moyenne | Moyen | `RateLimitMiddleware` : max 10 tentatives de connexion/min/IP et 5 messages chat / 10 s / joueur. |
| `RSK-07` | Usurpation sur les webhooks No-Code | Faible | Élevé | Signature `X-DeepStrike-Signature` via `hash_hmac('sha256', ...)` et vérification `hash_equals()`. |
| `RSK-08` | Fuite de secrets ou clés API dans le dépôt Git | Moyenne | Critique | `.env` exclu via `.gitignore`, modèle `.env.example` neutre et revue croisée de chaque PR. |

---

# **Chapitre 16 : Gouvernance des données personnelles et conformité RGPD**

Conformément aux exigences légales et pédagogiques, le traitement des données personnelles des utilisateurs respecte les principes de minimisation, de transparence et de maîtrise par la personne concernée :

1. **Minimisation et conservation limitée :** Collecte strictly limitée au pseudonyme, à l'adresse e-mail, à l'empreinte du mot de passe (Argon2id/Bcrypt) et aux statistiques de jeu. Purge automatisée par commande CLI des comptes inactifs depuis plus de 12 mois.  
2. **Cloisonnement vis-à-vis des services tiers :** Aucune donnée directement identifiante (e-mail, IP, mot de passe, jeton) n'est transmise aux API d'IA ou aux outils No-Code (identifiants techniques pseudonymisés uniquement).  
3. **Droits d'accès, portabilité et effacement :** Export JSON intégral depuis le profil (`GET /api/users/me/export`) et suppression de compte (`DELETE /api/users/me`) révoquant les jetons, effaçant l'e-mail et anonymisant le pseudo en « Commandant anonyme » afin de préserver l'intégrité des parties historiques.

---

# **Chapitre 17 : Intégration de l'Intelligence Artificielle (B8) et encadrement méthodologique (Q3)**

## **17.1 Brique produit IA : le Commandant Tactique Virtuel (B8)**

L'agent **Commandant Tactique Virtuel** permet de compléter une table à 3–4 joueurs ou de s'entraîner en respectant strictement le brouillard de guerre :

* 

```
[Tour Bot IA] ──► État public visible (Grilles publiques, Sonars privés, Munitions)
                        │
                        ▼
              ┌───────────────────┐   Succès (< 4 s) & Coup légal
              │  Client API LLM   │ ───────────────────────────────► [Validation & Exécution]
              └─────────┬─────────┘                                             ▲
                        │ Timeout (> 4 s) / Erreur / Coup illégal               │
                        ▼                                                       │
              ┌───────────────────┐                                             │
              │ Moteur Heuristique│ ────────────────────────────────────────────┘
              │   Local PHP pur   │  (Chasse en damier + Ciblage adjacent HIT)
              └───────────────────┘
```

* **Contexte & Justification :** `AiCommanderService` transmet uniquement les données visibles au LLM qui renvoie une décision JSON (`target`, `action_type`, `coords`) accompagnée d'une courte justification tactique affichée dans le journal de bord.  
* **Repli déterministe & Coûts :** Timeout strict de **4 secondes** basculant automatiquement sur un algorithme heuristique local en PHP pur en cas d'erreur ou de coup illégal. Journalisation systématique de la latence (ms), des jetons consommés et du coût estimé par partie.

## **17.2 Gouvernance des outils d'IA générative durant le développement (Q3)**

L'utilisation d'assistants d'IA générative par les membres du groupe est encadrée par un protocole rigoureux visant à préserver l'autonomie intellectuelle et la maîtrise ligne par ligne du code :

1. **Charte** `AI_INSTRUCTIONS.md` **:** Placée à la racine du dépôt pour imposer les règles d'architecture (zéro framework tiers, règle d'or de découplage, PSR-12, BEM).  
2. **Journal de sessions :** Documentation d'au moins 5 sessions significatives (contexte, prompt, limites observées, corrections manuelles).  
3. **Expérimentation comparative :** Mesure contrôlée (temps, qualité structurelle, anomalies détectées) sur une brique fonctionnelle développée avec et sans assistance IA.  
4. **Traçabilité PR :** Mention explicite des usages IA dans les Pull Requests et la déclaration finale du dossier.

---

# **Chapitre 18 : Écosystème No-Code, webhooks signés et supervision (B7)**

## **18.1 Veille technologique et sélection des plateformes**

| Critère d'évaluation | n8n (Auto-hébergé / Cloud) | Make (ex-Integromat) | Airtable \+ Softr |
| :---- | :---- | :---- | :---- |
| **Coût et accessibilité étudiante** | Gratuit et illimité en local Docker. | Limité à 1 000 opérations/mois. | Quotas d'enregistrements et d'éditeurs. |
| **Gestion des webhooks et HMAC** | Support natif complet et validation HMAC. | Natif mais configuration HMAC plus lourde. | Nécessite un connecteur tiers. |
| **Souveraineté et RGPD** | Hébergement local sans sortie de données. | Cloud UE/US. | Cloud US par défaut. |
|  |  |  |  |
| **Choix retenu** | **Retenu (Orchestration des webhooks)** | Écarté | **Retenu (Interface interne de supervision)** |

## **18.2 Automatisations déployées et note critique**

1. **Automatisation 1 — Hall of Fame :** Sur webhook `game.finished` signé HMAC (parties ≥ 3 joueurs non abandonnées), mise à jour du registre externe des vainqueurs et notification de l'équipe.  
2. **Automatisation 2 — Chaîne de modération :** Sur webhook `chat.flagged` ou `security.alert`, création d'un ticket dans l'interface interne de supervision permettant une sanction en un clic via `POST /api/admin/users/{id}/moderate`.  
3. **Note critique d'amélioration :** Le rapport final analysera les limites du dispositif (absence de file de réessai asynchrone en cas d'indisponibilité prolongée du service tiers, latence d'actualisation) et proposera des pistes d'amélioration.

---

# **PARTIE VI : INDUSTRIALISATION DEVOPS, ASSURANCE QUALITÉ ET PILOTAGE**

# **Chapitre 19 : Environnement conteneurisé Docker et jeux de données de démonstration**

## **19.1 Déploiement reproductible (`docker compose up -d`)**

La pile technique est orchestrée autour de quatre conteneurs isolés : `nginx` (proxy inverse et assets sur le port `8080`), `php-fpm` (PHP 8.2+ sur FastCGI `:9000`), `db` (PostgreSQL 16 avec volume persistant) et `sass-build` (compilation Dart Sass).

## **19.2 Jeu de données initialisé (`php bin/console app:seed-demo`)**

* **4 comptes de test documentés :** `capitaine_alpha`, `amirale_vega`, `commandant_krak` et `admin_abyss` (administrateur).  
* **55 profils supplémentaires** avec statistiques variées.  
* **1 050 parties historiques terminées** et **45 000+ coups** enregistrés dans `moves`, alimentant immédiatement le lecteur de rejeu, le classement `v_rankings` et les mesures `EXPLAIN`.

---

# **Chapitre 20 : Stratégie d\&apos;assurance qualité et cahiers de recette (Q1)**

La validation s'appuie sur un cahier unifié de **50 cas de tests** exécutés à chaque fin de sprint :

21. **Tests unitaires PHP (**`TU-PHP-01` **à** `15`**) :** Routage statique/paramétré, erreurs 404/405, autowiring `ReflectionClass`, 10 règles de validation, signatures HMAC, rate-limiting et transactions PDO.  
22. **Tests unitaires JS (**`TU-JS-01` **à** `15`**) :** Cycle de vie `Component`, diffing VDOM, neutralisation XSS, gardes `HistoryRouter`, timeout `HttpClient` (8 s), validation `typeChecker` et pause `LiveChannel` via `Page Visibility`.  
23. **Tests règles métiers (**`TU-GAME-01` **à** `15`**) :** Rejet flottes invalides, auto-placement 90 s, double tir interdit, troncature Sonar (bord 6 / angle 4), masquage `sonar_count`, bornes Torpille, tir auto 45 s, sabordage au 3e tour auto, départage à 30 min et calcul des points.  
24. **Recette E2E (**`REC-01` **à** `05`**) :** Partie complète à 3 navigateurs sans rechargement ; déconnexion/reconnexion et sabordage ; rejeu pas à pas ; webhook `game.finished` et modération No-Code.

---

# **Chapitre 21 : Gouvernance Git, intégration continue et gestion des versions (Q2)**

Le dépôt GitHub melvinvallot/ProjetSemestriel\_DeepStrike constitue la source unique de vérité du code et de la documentation technique. Son administration applique trois règles strictes :

25. **Protection de** `main` **:** Aucun commit direct autorisé dès le Sprint 1 ; intégration exclusive via branches dédiées (`feat/<ticket>-...`, `fix/<ticket>-...`, `docs/<ticket>-...`) et Pull Requests relues par un pair.  
26. **Conventional Commits :** Messages normalisés (`feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`) liés aux tickets GitHub (`Closes #14`).  
27. **Versioning SemVer par framework :** Étiquetage indépendant (`v0.1.0` socles nus en fin de Sprint 1, `v0.5.0` intégration jeu en Sprint 2, `v1.0.0` version finale auditée en Sprint 3\) documenté dans `CHANGELOG.md`.

---

# **Chapitre 22 : Planification agile, rotation des responsabilités et préparation à la soutenance**

## **22.1 Rétroplanning directeur des jalons et sprints**

```
  Décembre 2026                                          Janvier 2027
  01    05 (J1)    10 (J2)    17 (J3)    31 (S1)         10 (J4/S2)   16 (J5/S3)   19 (Rendu) 26 (Oral)
  ├─────┼──────────┼──────────┼──────────┼───────────────┼────────────┼────────────┼──────────┼────────►
  │Cadre│Règles v1  │UserStory │Archi 3 FW│Socles PHP/JS/ │Jeu complet │Rejeu, IA,  │Dossier   │Soutenance│
  │& GDD│& Thème UI│MCD/MLD   │OpenAPI 3 │SASS + Tests   │Démo 3 nav. │No-Code,    │PDF, Code │10m coll. │
  │     │GitHub Org│6 Écrans  │6 ADR     │Tags v0.1.0    │+ 1 Webhook │RGAA, Docker│Vidéo 3m  │20m indiv.│
```

| Jalon / Période | Échéance | Livrables et critères de validation obligatoires |
| :---- | :---- | :---- |
| **Étape 0 & Jalon J1** | 5 déc. 2026 | Validation studio AbyssCore, règles v1, choix thème Océan/Spatial, `README.md`, GitHub Projects. |
| **Jalon J2 (Conception)** | 10 déc. 2026 | 20 User Stories MoSCoW, 3 diagrammes de séquence, machine à états, MCD/MLD 3NF (10 tables), registre RGPD, risques et ébauche API. |
| **Jalon J3 (Go / No-Go)** | 17 déc. 2026 | Architecture des 3 frameworks (UML 18 classes PHP, VDOM JS, SASS), 6 ADR, contrat OpenAPI 3 complet, maquettes 6 écrans (mobile/desktop) et Design System. |
| **Sprint 1 (Socles)** | 17–31 déc. 2026 | Développement des 3 frameworks agnostiques, tests unitaires et tags `v0.1.0`. |
| **Sprint 2 & Jalon J4** | 1–10 janv. 2027 | Moteur Deep Strike, sync SSE/polling, seed 1 050 parties. **Démo J4 :** partie à 3 joueurs sur 3 navigateurs sans rechargement \+ 1 webhook actif. |
| **Sprint 3 & Jalon J5** | 10–16 janv. 2027 | Rejeu pas à pas, classement, `EXPLAIN`, webhooks HMAC, supervision No-Code, IA (B8), RGPD et mini-app (\< 300 lignes). Tags `v1.0.0`, audit RGAA et Docker validé. |
| **Rendu final** | Mardi 19 janv. 2027 | Dossier PDF (25–40 pages), notes individuelles (3–5 pages), dépôt Git, doc frameworks, rapport qualité/RGAA, exports No-Code, doc utilisateur (2 formats) et vidéo démo (≤ 3 min). |
| **Soutenance orale** | Mardi 26 janv. 2027 | 10 min de présentation collective \+ 20 min d'évaluation individuelle par candidat (explication du code et jeu de rôles utilisateur). |

## **22.2 Matrice de rotation des responsabilités**

| Périmètre technique | Sprint 1 (Socles) | Sprint 2 (Moteur & Jeu) | Sprint 3 (Qualité, IA & Finitions) |
| :---- | :---- | :---- | :---- |
| **Framework & API PHP** | Membre A (Lead) \+ B, C | Membre B (Lead) \+ A, C | Membre C (Lead) \+ A, B |
| **Framework & Interface JS** | Membre B (Lead) \+ A, C | Membre C (Lead) \+ A, B | Membre A (Lead) \+ B, C |
| **Styles Dart Sass & RGAA** | Membre C (Lead) \+ A, B | Membre A (Lead) \+ B, C | Membre B (Lead) \+ A, C |
| **SQL, No-Code, IA & Tests** | Répartition par tickets GitHub Projects avec revue croisée et journal hebdomadaire individuel. |  |  |

# **ANNEXES TECHNIQUES**

## **Annexe A : Glossaire unifié du projet**

* **Action spéciale :** Capacité tactique à dotation limitée par partie (`Sonar` ou `Torpille`).  
* **ADR (Architecture Decision Record) :** Fiche documentant un choix d'architecture majeur, ses alternatives et conséquences.  
* **Angle A :** Orientation fonctionnelle imposée correspondant aux jeux de stratégie au tour par tour.  
* **Arbitrage serveur :** Principe garantissant que le Back-End PHP détient l'unique vérité de la partie et rejette tout ordre non conforme.  
* **Chacun pour soi (Free-For-All / FFA) :** Mode sans équipe fixe où chaque joueur cible librement les adversaires actifs.  
* **Diffing :** Algorithme du framework JS comparant deux arbres VDOM pour n'appliquer que les mutations minimales au DOM réel.  
* **Hôte (Host) :** Créateur d'un salon autorisé à lancer la partie dès que 2 à 4 joueurs sont prêts.  
* **Règle d'or :** Contrainte interdisant aux 3 frameworks maison de contenir la moindre référence au domaine métier du jeu.  
* **Rejeu pas à pas :** Visionnage chronologique coup par coup d'une partie terminée reconstruit depuis la table `moves`.  
* **Sabordage :** Élimination forcée suite à un abandon ou à 3 tours automatiques consécutifs, révélant la flotte restante.  
* **Sonar :** Action spéciale (2 charges/partie) sondant une zone 3 × 3 et renvoyant au seul tireur le nombre de cases occupées.  
* **Torpille :** Action spéciale (1 charge/partie) frappant simultanément 3 cases alignées avec publication du résultat.

## **Annexe B : Synthèse des cahiers de tests et scénarios de recette (Q1)**

| Catégorie | Identifiants | Cas critiques vérifiés en fin de sprint |
| :---- | :---- | :---- |
| **Framework PHP (15 cas)** | `TU-PHP-01` à `15` | Extraction paramètres typés, rejet `405`, autowiring récursif `ReflectionClass`, 10 règles `Validator`, blocage `429` rate-limit, signature `HmacSigner`, transactions PDO. |
| **Framework JS (15 cas)** | `TU-JS-01` à `15` | Cycle de vie `Component`, diffing VDOM, neutralisation XSS, gardes `HistoryRouter`, timeout `HttpClient` (8 s), validation `typeChecker` et pause `LiveChannel` sur onglet masqué. |
| **Règles du jeu (15 cas)** | `TU-GAME-01` à `15` | Rejet flotte 16/18 cases, auto-placement 90 s, rejet double tir, troncature Sonar (bord/angle), masquage `sonar_count`, rejet Torpille hors grille, tir auto 45 s, sabordage au 3e tour auto, départage égalité à 30 min. |
| **Recette E2E (5 scénarios)** | `REC-01` à `05` | Partie complète à 3 navigateurs sans rechargement ; déconnexion/reconnexion et sabordage ; rejeu pas à pas ; webhook `game.finished` vers No-Code ; modération d'un message signalé. |

