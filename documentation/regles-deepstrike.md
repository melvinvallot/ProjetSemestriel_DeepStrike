# Deep Strike : règles du jeu

*Version 1 (brouillon à valider), 1er décembre 2026. Bataille navale en « chacun pour soi », 2, 3 ou 4 joueurs, angle A (stratégie au tour par tour).*

---

## 1. Présentation

| | |
|---|---|
| Joueurs | 2, 3 ou 4 par partie |
| Durée d'une partie | 15 à 25 minutes environ (30 minutes maximum) |
| Public visé | Joueurs occasionnels et amateurs de stratégie, à partir de 8 ans |
| Ce qui le rend rejouable | Le choix de la cible à chaque tour, les alliances implicites contre le joueur en tête, l'usage au bon moment des actions spéciales |

## 2. But du jeu

Être le **dernier joueur à avoir au moins un navire à flot**. Chaque joueur cache sa flotte sur sa grille et tire sur les grilles adverses pour couler les navires des autres. Un joueur dont tous les navires sont coulés est éliminé.

## 3. Matériel (virtuel)

**Une grille de 12 × 12 cases par joueur**, colonnes A à L et lignes 1 à 12.

**Une flotte de 5 navires par joueur** (17 cases au total) :

| Navire | Nombre | Taille |
|---|---|---|
| Porte-avions | 1 | 5 cases |
| Croiseur | 1 | 4 cases |
| Contre-torpilleur | 2 | 3 cases |
| Sous-marin | 1 | 2 cases |

**Des actions spéciales en quantité limitée par joueur** : 2 Sonars et 1 Torpille (voir section 6).

## 4. Mise en place

1. **Salle d'attente.** L'hôte crée une partie publique ou privée (code d'invitation). Les joueurs rejoignent et se déclarent « prêts ». L'hôte peut lancer la partie dès que **2 joueurs** sont prêts, au maximum 4. Si l'hôte quitte la salle, le rôle passe au joueur arrivé le plus tôt.
   **Code d'invitation des parties privées :**
   - généré par le serveur à la création de la partie privée ;
   - **6 caractères** en majuscules et chiffres, sans les caractères ambigus (0, O, 1, I, L), par exemple `K7XQ4M` ;
   - unique parmi les parties en attente ; l'hôte le partage aux joueurs de son choix ;
   - une partie privée n'apparaît pas dans la liste du salon : on la rejoint uniquement en saisissant son code ;
   - le code est valable tant que la partie est en salle d'attente, puis il expire dès le lancement (ou à l'annulation) ;
   - code inconnu ou expiré : message « Code invalide ou partie déjà commencée » ; partie complète : message « Partie complète (4 joueurs) » ;
   - après 5 codes erronés en une minute, le joueur doit attendre une minute avant de réessayer (protection contre les essais au hasard) ;
   - l'hôte peut régénérer un nouveau code, l'ancien devient alors invalide.
2. **Ordre de jeu.** Au lancement, le serveur tire au sort l'ordre des joueurs. Cet ordre reste fixe pendant toute la partie.
3. **Placement des navires (90 secondes).** Chaque joueur place en secret ses 5 navires sur sa grille :
   - horizontalement ou verticalement, jamais en diagonale ;
   - entièrement dans la grille ;
   - sans chevauchement (deux navires peuvent se toucher par un côté).

   Le joueur valide son placement. À la fin des 90 secondes, les navires non placés le sont **automatiquement au hasard** et le placement est validé. Le serveur vérifie chaque placement et refuse tout placement invalide.
4. Quand tous les placements sont validés, la partie commence avec le premier joueur de l'ordre.

## 5. Déroulement d'un tour

1. C'est au tour du joueur actif. Il dispose de **45 secondes**.
2. Il **choisit un adversaire** encore en jeu (à 2 joueurs, c'est automatiquement l'autre).
3. Il **choisit une action** (Tir, Sonar ou Torpille) et la ou les cases visées. Avant de valider, l'interface lui montre un **aperçu** des cases concernées et lui signale si l'action est impossible (case déjà visée, action épuisée…). Le serveur revérifie tout à la validation.
4. Le serveur applique l'action et annonce le résultat **à tous les joueurs** (sauf pour le Sonar, voir plus bas).
5. Le tour passe au joueur suivant encore en jeu dans l'ordre.

**Une seule action par tour**, même si le tir touche (pas de tour supplémentaire). Cela évite qu'un joueur chanceux enchaîne et garde les tours équitables, quel que soit le nombre de joueurs.

**Si le chronomètre expire**, le serveur joue à la place du joueur une **action automatique** : un Tir sur une case jamais visée, choisie au hasard, chez un adversaire en jeu choisi au hasard.

## 6. Les actions

| Action | Effet | Quantité |
|---|---|---|
| **Tir** | Vise 1 case de la grille adverse. Résultat : *à l'eau*, *touché* ou *coulé* (le type de navire coulé est annoncé). | Illimité |
| **Sonar** | Analyse une zone de 3 × 3 cases de la grille adverse. Le joueur apprend **combien** de cases de cette zone sont occupées par un navire, sans savoir lesquelles. Aucun dégât. | 2 par partie |
| **Torpille** | Tire sur 3 cases alignées (horizontalement ou verticalement) de la grille adverse, en une seule action. Chaque case donne son propre résultat. | 1 par partie |

Précisions :
- On ne peut pas tirer sur une case déjà visée par un Tir ou une Torpille sur la grille de cet adversaire (quel que soit le tireur). La Torpille peut traverser des cases déjà visées, mais au moins une de ses 3 cases doit être nouvelle.
- La zone du Sonar et la ligne de la Torpille doivent être entièrement dans la grille.
- Le **résultat du Sonar est privé** : seul le joueur qui l'utilise voit le nombre. Les autres voient seulement « X a utilisé un Sonar sur Y ».
- Les résultats des Tirs et Torpilles sont **publics** : tout le monde voit où chacun a tiré et ce qu'il a touché, sur toutes les grilles. Un joueur peut donc profiter des tirs des autres.
- L'adversaire visé est averti de chaque action subie, y compris le Sonar.

## 7. Élimination et victoire

- Un navire est **coulé** quand toutes ses cases sont touchées.
- Un joueur est **éliminé** quand ses 5 navires sont coulés. Sa grille est alors entièrement révélée à tous, il sort de l'ordre de jeu et peut continuer à regarder la partie.
- Le **dernier joueur en jeu gagne**.
- **Classement final** selon l'ordre d'élimination : 1er le vainqueur, 2e le dernier éliminé, et ainsi de suite.
- **Points pour le classement général** : 1er = 10 pts, 2e = 6 pts, 3e = 3 pts, 4e = 1 pt (+1 pt par navire adverse coulé). À 2 joueurs, le perdant marque les points de la 2e place.

## 8. Cas particuliers

### Limite de temps et égalité
Une partie dure **30 minutes au maximum**. Si plusieurs joueurs sont encore en jeu à la fin du temps, la partie s'arrête et les survivants sont départagés, dans cet ordre :
1. le plus grand nombre de cases de navire intactes ;
2. le plus grand nombre de navires adverses coulés ;
3. la meilleure précision (cases touchées ÷ cases visées).

Si deux joueurs sont encore à égalité, ils sont classés **ex æquo** et se partagent les points de leurs places.

Une égalité ne peut pas survenir autrement : une action ne vise qu'un seul adversaire, donc un seul joueur peut être éliminé par tour.

### Joueur déconnecté
1. Quand un joueur perd la connexion, les autres sont prévenus et il dispose de **60 secondes** pour revenir. La partie continue pendant ce temps.
2. Si son tour arrive pendant qu'il est déconnecté, l'**action automatique** est jouée pour lui à la fin de son chronomètre.
3. S'il revient, il reprend la partie exactement où elle en est.
4. Après **3 tours automatiques consécutifs** (absence prolongée ou inactivité), il est considéré comme ayant **abandonné**.

### Abandon
- Un joueur peut abandonner à tout moment (avec confirmation).
- Sa flotte est **sabordée** : il est éliminé immédiatement, comme si tous ses navires étaient coulés, et classé à la place correspondant à ce moment.
- Les navires qu'il a coulés restent comptés pour lui ; aucun point n'est donné aux autres pour sa flotte sabordée.
- Si l'abandon ne laisse qu'**un seul joueur**, celui-ci gagne immédiatement.
- Pendant le placement, un abandon qui ne laisse qu'un seul joueur **annule la partie** (pas de points).

### Autres cas
- **Action illégale** envoyée directement à l'API (case déjà visée, mauvais tour, action épuisée, joueur éliminé…) : refusée par le serveur et journalisée ; le joueur garde son tour tant que son chronomètre n'est pas écoulé.
- **Deux actions envoyées en même temps** : seule la première reçue par le serveur pendant le tour du joueur est appliquée ; les autres sont refusées.
- **Revanche** : en fin de partie, l'hôte peut proposer une revanche aux mêmes joueurs ; une nouvelle partie démarre avec ceux qui acceptent (2 minimum).

## 9. Rejeu

Toute partie terminée peut être **rejouée pas à pas** depuis l'historique : placement de chaque flotte, puis chaque action dans l'ordre, avec son résultat. Dans le rejeu, toutes les grilles et tous les résultats (y compris les Sonars) sont visibles.

---

## Choix à valider

Ces valeurs sont des propositions et peuvent être modifiées facilement :
- grille 12 × 12 et flotte de 5 navires (17 cases) ;
- 2 Sonars et 1 Torpille par joueur ;
- chronomètres : 90 s pour le placement, 45 s par tour, 60 s de reconnexion, 30 min par partie ;
- pas de tour supplémentaire quand on touche ;
- barème de points du classement.
