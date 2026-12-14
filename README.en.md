# Tartiflette Express

[Français](README.md) · **English**

**[Play in your browser](https://john7440.github.io/tartiflette-express-pages/)** · [Under the hood](docs/Conception.en.md) · [Wiki in English](https://github.com/john7440/tartiflette-express-pages/wiki/English) · [Music credits (in French)](CREDITS.md)

One sled, six portions of tartiflette and thirty seconds to reach the Alpine refuge. In this arcade game, you change lanes to dodge fir trees and jump over rocks to earn points.

![The start screen at Col du Reblochon: obstacle briefing, timer, lives and local leaderboard](docs/screenshots/briefing-ordinateur.png)

## From the starting line to the refuge

1. **Read the briefing.** Before each descent, it shows which obstacles to dodge and which you can jump over.
2. **Choose your lane.** A collision costs one portion. To jump over an obstacle, wait for it to reach the dotted guide: a successful jump earns points.
3. **Deliver at least one portion.** The results screen shows what you delivered and your score. Choose **Continuer** (Continue) to move to the next track, carrying over your remaining lives and campaign score.

![The yeti jumps on the Col du Reblochon track and earns 50 points](docs/screenshots/saut-sur-la-piste.png)

The campaign spans **nine tracks**. You start with **three lives** and lose one when you run out of portions. You can also replay unlocked tracks to beat your best score. Your browser saves progress and the top five scores on each leaderboard, with no account required.

![Results after delivering all six portions, with the Continue button](docs/screenshots/livraison-au-refuge.png)

## Controls

- **Keyboard:** Left and Right arrows change lanes, Space jumps, and Escape pauses or resumes a run.
- **Touchscreen:** Swipe left or right on the track to change lanes, or up to jump. The arrow buttons and **Sauter** (Jump) below the track do the same. In landscape, the arrows sit under your left thumb and Jump under your right.
- **Audio:** The speaker button turns music and sound effects on or off. On phones and tablets, it is in the pause menu alongside the fullscreen option.

On phones and tablets, the descent uses the available screen space. The track is not stretched: on a tall screen, the scene reveals more sky above the mountains and displays the timer, lives and portions there.

<img src="docs/screenshots/commandes-mobile.png" alt="A descent in portrait on a phone: timer, lives and portions in the sky, with arrows and Jump below the track" width="300" />

This repository contains the **playable build**, made with React, SVG and Vite and hosted on GitHub Pages. The [design note](docs/Conception.en.md) explains how the game handles timing, jumping and campaign progression. The game interface is in French; this documentation is available in both languages.

Made by Maier Jonathan · [GitHub](https://github.com/john7440)
