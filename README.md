# Billard Ultimate – 2D Billiards Game in Python

🏆 **Regional winner – Trophées NSI 2025**, best final-year project (French national computer science competition for high-school students).

A local two-player billiards game built with **Pygame** by a team of 5 high-school students at Lycée Louis Bascan, Rambouillet (France).

> The in-game interface is in French.

## Features

- Ball-to-ball collision and cushion bounce physics
- Two-player local mode with custom nicknames
- Scoreboard saved to JSON (players, winner, game duration), with entry deletion
- Rules screen, settings (volume, colours) and an animated intro
- Sound effects and custom font

## My contribution

<!-- Bastien: describe in 2–3 lines what YOU coded (e.g. physics, menus, scoreboard). Recruiters read this part first. -->

## Getting started

Requires **Python 3** and **Pygame** (Tkinter is also used; it ships with most Python installs).

```bash
pip install -r requirements.txt
python MAIN.py
```

## How to play

1. Find a friend
2. Choose your nicknames
3. Have fun!

<details>
  <summary><strong>Settings & Easter egg</strong></summary>

In the **Paramètres** (Settings) menu, the **« NE PAS APPUYER »** ("DO NOT PRESS") button hides a special page. Enter `C0DE Administrateur` to unlock it.

From there you can tweak the game parameters manually, or pick a **Preset** for a custom version of the game.
</details>

## Demo

👉 [Project presentation video (in French)](https://tube-sciences-technologies.apps.education.fr/w/sRnvoVa71f7es3j7vVPGrd)

## Project structure

```
MAIN.py        # whole game: Ball class, physics, screens, main loop
scores.json    # saved scoreboard
data/
  image/       # backgrounds and table
  son/         # sound effects
  police/      # font
```

## Credits

Team project (5 students), 2025. Forked from the original team repository by [Daith-42](https://github.com/Daith-42).
