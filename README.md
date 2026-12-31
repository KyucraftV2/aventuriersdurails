# Les Aventuriers du Rail (SAE 2.01 / 2.02)

![Langage](https://img.shields.io/badge/langage-Java-b07219?logo=openjdk&logoColor=white)
![Contexte](https://img.shields.io/badge/contexte-SAE%202.01%20%2F%202.02%20%C2%B7%20IUT%20de%20Montpellier-blue)
![Plateau](https://img.shields.io/badge/plateau-Europe-green)
![Statut](https://img.shields.io/badge/statut-projet%20de%20cours%20archiv%C3%A9-lightgrey)

Implémentation en Java de la logique du jeu de plateau **Les Aventuriers du Rail** (version Europe), réalisée dans le cadre des SAE 2.01 et 2.02 à l'IUT de Montpellier (le code est dans le paquet `fr.umontpellier.iut`). Le dépôt a été créé en septembre 2022.

Ce dépôt contient la **partie logique (code du jeu)**. La partie graphique JavaFX du même projet se trouve dans le dépôt [railsIHM](https://github.com/KyucraftV2/railsIHM).

> Projet de cours archivé : il n'est plus maintenu.

## Branches

Le sujet se découpe en deux parties, représentées par deux branches :

| Branche | Contenu |
|---|---|
| `Part-1-Game` (branche par défaut) | Première partie : implémentation de la logique du jeu. |
| `Part-2-Design` | Seconde partie : interface graphique (voir aussi [railsIHM](https://github.com/KyucraftV2/railsIHM)). |

## Fonctionnalités (constatées dans le code)

- Plateau de l'Europe : villes, routes (`Route`), tunnels (`Tunnel`), ferries (`Ferry`, avec nombre de locomotives requis).
- Cartes wagon (`CouleurWagon`) : pioche, cartes visibles, défausse, locomotives.
- Cartes destination courtes et longues (`Destination`).
- Choix initial des destinations à conserver, puis boucle de jeu où chaque joueur joue à tour de rôle (`Jeu.run`, `Joueur.jouerTour`).
- Actions d'un tour : piocher des cartes wagon, piocher des destinations, prendre possession d'une route, poser une gare dans une ville.
- Fin de partie lorsqu'un joueur n'a presque plus de wagons, dernier tour, puis désignation du gagnant selon le score.
- Mode d'échange avec une interface via WebSocket : `GameServer` lance une partie (joueurs par défaut : Guybrush, Largo, LeChuck, Elaine) sur `localhost:3232` et lit aussi des instructions saisies en console.

## Technologies

- Java
- Gson (sérialisation de l'état du jeu) et Tyrus / WebSocket (`javax.websocket`) pour le serveur de jeu, d'après les `import` du code.
- JUnit (tests fournis avec le sujet) et TestFX (éventuels tests de l'IHM), d'après le sujet d'origine ; les tests ne sont pas présents dans ce dépôt.
- JavaFX pour la partie graphique (voir [railsIHM](https://github.com/KyucraftV2/railsIHM)).

## Structure du dépôt

```
java/fr/umontpellier/iut/
├── gui/
│   ├── GameServer.java      # serveur WebSocket + lancement de la partie
│   └── WebSocketClient.java # point d'accès WebSocket côté serveur
└── rails/
    ├── Jeu.java             # déroulement de la partie
    ├── Joueur.java          # état et actions d'un joueur
    ├── Plateau.java         # construction du plateau
    ├── Ville.java, Route.java, Tunnel.java, Ferry.java
    ├── Destination.java
    └── CouleurWagon.java
```

## Compiler et lancer

Le dépôt ne contient pas de fichier de build (ni `pom.xml`, ni `build.gradle`) : seules les sources sont fournies. Le sujet d'origine mentionne un projet Maven avec des tests dans `src/test/java`, mais ils ne figurent pas ici.

Pour exécuter le projet, il faut donc l'intégrer à un projet Java (JDK) qui fournit les dépendances Gson et Tyrus, puis lancer la classe `fr.umontpellier.iut.gui.GameServer` (méthode `main`).

## Rappel du sujet

- Implémenter toutes les méthodes qui levaient `RuntimeException("Méthode non implémentée !")`, sans changer les signatures fournies.
- Respecter les conventions de nommage Java et les bonnes pratiques de programmation objet.
- Tester en permanence (tests unitaires fournis, activés progressivement), et faire des commits petits et explicites.
- Seconde partie : implémenter les classes du diagramme de classes fourni ; tests d'IHM possibles avec TestFX.

## Auteurs

D'après l'historique Git :

- Killian Reiner ([@KyucraftV2](https://github.com/KyucraftV2))
- Kyucraft (compte ayant déposé les fichiers initiaux)

## Voir aussi

- [railsIHM](https://github.com/KyucraftV2/railsIHM) : interface graphique JavaFX du même projet.
