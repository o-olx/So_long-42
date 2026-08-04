# so_long - 42 | [FRENCH VERSION] _english below_

## 📚 Description

`so_long` est un projet graphique de l'école 42 qui utilise la bibliothèque **MiniLibX**.  
Le but est de créer un petit jeu 2D où le joueur doit ramasser tous les collectibles et atteindre la sortie, tout en respectant les règles de la carte.  

Une version **bonus** ajoute des ennemis et des animations et un compteur de mouvements sur la fenêtre.

---

## 📦 Objectifs

* Charger et vérifier une carte au format `.ber`
* Afficher une map 2D avec des sprites
* Gérer les déplacements du joueur et la collecte des objets
* Bonus : animations et ennemis

---

## 🔁 Symboles de la carte

| Symbole | Signification         |
| ------- | --------------------- |
| `1`     | Mur                   |
| `0`     | Sol                   |
| `P`     | Position du joueur    |
| `C`     | Collectible           |
| `E`     | Sortie                |
| `M`     | Ennemi (bonus)        |

---

## ⌨️ Contrôles

| Touche | Action         |
| ------ | -------------- |
| `W ou ↑`  | Haut           |
| `S ou ↓`  | Bas            |
| `A ou ←`  | Gauche         |
| `D ou →`  | Droite         |
| `ESC`  | Quitter le jeu |

---

## ⚙️ Compilation

| Commande      | Description                                 |
| ------------- | ------------------------------------------- |
| `make`        | Compile `so_long`                          |
| `make bonus`  | Compile la version bonus                   |
| `make clean`  | Supprime les fichiers objets (`.o`)         |
| `make fclean` | Supprime objets et exécutable              |
| `make re`     | Nettoie puis recompile entièrement          |

---

## 🚀 Exemple d'exécution

```bash
./so_long maps/map1.ber || ./so_long_bonus bonus/maps/map4.ber
```
<p align="center">
  <img width="1020" height="545" alt="image" src="https://github.com/user-attachments/assets/d193c1ae-7fdf-4c92-b212-75b0bf3d7f06" />
</p>

---

## 🖼️ Note du projet

<p align="center">
  <img width="199" height="169" alt="image" src="https://github.com/user-attachments/assets/0f81d37f-0483-4001-948e-bc940ce6b006" />
</p>

---

## 🫐 Auteur

* Océane (ocviller)
* Piscine de Mars 2025
* Projet réalisé à 42 Paris, 2025

---

# so_long - 42 | [ENGLISH VERSION]

## 📚 Description

`so_long` is a graphical project from the 42 curriculum that uses the **MiniLibX** library.
The goal is to create a small 2D game where the player must collect every collectible and reach the exit while following the map's rules.

A **bonus** version adds enemies, animations, and an on-screen move counter.

---

## 📦 Objectives

* Load and validate a `.ber` map
* Render a 2D map using sprites
* Handle player movement and collectible collection
* Bonus: animations and enemies

---

## 🔁 Map Symbols

| Symbol | Meaning                  |
| ------ | ------------------------ |
| `1`    | Wall                     |
| `0`    | Floor                    |
| `P`    | Player starting position |
| `C`    | Collectible              |
| `E`    | Exit                     |
| `M`    | Enemy (bonus)            |

---

## ⌨️ Controls

| Key        | Action        |
| ---------- | ------------- |
| `W` or `↑` | Move Up       |
| `S` or `↓` | Move Down     |
| `A` or `←` | Move Left     |
| `D` or `→` | Move Right    |
| `ESC`      | Quit the game |

---

## ⚙️ Compilation

| Command       | Description                             |
| ------------- | --------------------------------------- |
| `make`        | Compiles `so_long`                      |
| `make bonus`  | Compiles the bonus version              |
| `make clean`  | Removes object files (`.o`)             |
| `make fclean` | Removes object files and the executable |
| `make re`     | Cleans and recompiles the project       |

---

## 🚀 Example

```bash
./so_long maps/map1.ber || ./so_long_bonus bonus/maps/map4.ber
```

<p align="center">
  <img width="1020" height="545" alt="image" src="https://github.com/user-attachments/assets/d193c1ae-7fdf-4c92-b212-75b0bf3d7f06" />
</p>

---

## 🖼️ Project Grade

<p align="center">
  <img width="199" height="169" alt="image" src="https://github.com/user-attachments/assets/0f81d37f-0483-4001-948e-bc940ce6b006" />
</p>

---

## 🫐 Author

* Océane (ocviller)
* March 2025 Piscine
* Project completed at 42 Paris in 2025


