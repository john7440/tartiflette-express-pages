# Tartiflette Express

**[Jouer dans le navigateur](https://john7440.github.io/tartiflette-express-pages/)** · [Sous le capot](docs/Conception.md) · [Crédits musicaux](CREDITS.md)

Une luge, six parts de tartiflette et trente secondes pour rejoindre le refuge. Dans ce jeu d’arcade, tu changes de couloir pour éviter les sapins et tu sautes par-dessus les rochers pour marquer des points.

![Écran de départ au Col du Reblochon : briefing des obstacles, chrono, vies et classement local](docs/screenshots/briefing-ordinateur.png)

## Du départ au refuge

1. **Lis le briefing.** Avant chaque descente, il indique les obstacles à éviter et ceux que tu peux sauter.
2. **Choisis ton couloir.** Un choc coûte une part. Pour sauter un obstacle, attends qu’il atteigne le repère pointillé : un saut réussi rapporte des points.
3. **Livre au moins une part.** À l’arrivée, le bilan montre ce que tu as livré et ton score. Choisis **Continuer** pour passer à la piste suivante en gardant tes vies restantes et le cumul.

![Le yéti saute sur le Col du Reblochon et gagne 50 points](docs/screenshots/saut-sur-la-piste.png)

Le parcours comprend **neuf pistes**. Tu pars avec **trois vies** et tu en perds une quand tu n’as plus de parts. Tu peux aussi rejouer les pistes débloquées pour battre ton record. Le jeu garde les cinq meilleurs scores de chaque classement et ta progression dans le navigateur, sans compte.

![Bilan d’une descente réussie avec les six parts livrées et le bouton Continuer](docs/screenshots/livraison-au-refuge.png)

## Les commandes

- **Clavier :** flèches gauche et droite pour changer de couloir, espace pour sauter, Échap pour mettre en pause ou reprendre.
- **Écran tactile :** boutons **Gauche**, **Sauter** et **Droite** sous la piste. Le bouton de pause se trouve sur la piste.
- **Son :** le bouton haut-parleur active ou coupe la musique et les bruitages.

<img src="docs/screenshots/commandes-mobile.png" alt="La piste sur téléphone et ses trois boutons tactiles : Gauche, Sauter et Droite" width="390" />

Ce dépôt contient la **version jouable** du jeu, réalisée avec React, SVG et Vite et hébergée sur GitHub Pages. La [note de conception](docs/Conception.md) explique comment le jeu gère le chrono, les sauts et le parcours.

Créé par Maier Jonathan · [GitHub](https://github.com/john7440)
