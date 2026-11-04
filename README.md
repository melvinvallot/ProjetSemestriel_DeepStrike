# Deep Strike

> Un jeu de bataille navale stratégique développé par **AbyssCore Studios**.

Deep Strike est un jeu de bataille navale en ligne dans un univers naval sombre, intense et mystérieux. Deux joueurs s'affrontent sur l'océan : chacun place secrètement une flotte de huit navires sur une grille de 15 × 15 cases, puis attaque à tour de rôle pour détruire toute la flotte adverse avant de perdre la sienne.

Projet semestriel de développement web.

## Fiche d'identité

| Élément | Description |
|---|---|
| Nom du jeu | Deep Strike |
| Studio fictif | AbyssCore |
| Genre | Jeu de plateau stratégique |
| Type | Bataille navale |
| Mode | Multijoueur en ligne |
| Joueurs | 2 |
| Grille | 15 × 15 cases |
| Flotte | 8 bateaux par joueur |
| Angle | A — Stratégie au tour par tour |
| Technologies | PHP, JavaScript, SASS, SQL |

## Composition de la flotte

| Navire | Nombre | Taille |
|---|---|---|
| Porte-avions | 1 | 5 cases |
| Croiseur | 2 | 4 cases |
| Contre-torpilleur | 2 | 3 cases |
| Sous-marin | 3 | 2 cases |

Total : 8 navires, 25 cases occupées. *Composition proposée, à confirmer.*

## Règles

1. **Préparation** : chaque joueur place ses huit bateaux horizontalement ou verticalement sur sa grille, sans chevauchement. Les positions restent secrètes.
2. **Combat** : les joueurs attaquent à tour de rôle en sélectionnant une case sur la grille adverse.
3. **Résultat** : le jeu indique si le tir est manqué, touché ou si un bateau a été coulé.
4. **Victoire** : le premier joueur qui détruit les huit bateaux adverses remporte la partie.

## Fonctionnalités prévues

- **Authentification** : inscription et connexion
- **Salon multijoueur** : créer ou rejoindre une partie
- **Placement des navires** : positionnement interactif sur la grille
- **Gestion des tours** : alternance des joueurs
- **Attaques** : tirs sur les cases adverses
- **Chronomètre** : temps limité par tour
- **Chat** : communication pendant la partie
- **Scores** : affichage des résultats
- **Historique** : consulter et rejouer les parties
- **Classement** : comparer les performances des joueurs

## Architecture et livrables

Le projet comprend le développement de trois frameworks personnalisés.

| Partie | Travail |
|---|---|
| Back-end | Framework PHP orienté objet et API REST |
| Front-end | Mini-framework JavaScript avec Virtual DOM |
| Design | Framework SASS et interface responsive |
| Base de données | SQL, au moins 8 tables |
| API | Au moins 15 endpoints |
| Maquettes | Au moins 6 écrans, desktop et mobile |
| IA | Au moins une fonctionnalité intégrée |
| No-code | Outil interne et automatisations |
| Qualité | Tests, sécurité et accessibilité |
| Documentation | Dossier technique et présentation |

## Points restant à valider

- Le cahier des charges exige au moins 3 joueurs par partie ; Deep Strike est prévu pour 2. Exception à confirmer par le professeur.
- Définir les trois actions stratégiques exigées par l'angle A.
- Définir la prévisualisation des actions, l'action automatique à l'expiration du chronomètre et le rejeu des parties.
- Confirmer la composition de la flotte.

## Calendrier

| Échéance | Date |
|---|---|
| Validation du concept (J1) | À confirmer avec le professeur |
| Remise du projet | 19 janvier 2027 |
| Soutenance | 26 janvier 2027 |
