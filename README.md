# CabocheCup

Jeu de **foot avec des têtes** (« head football ») en 2D, fait avec **Unity** et **C#**.

👉 **Jouer en ligne :** https://thomasp-git.github.io/CabocheCup/

## Le jeu
- Match en **1 contre 1**, à deux joueurs sur le même clavier ou **contre l'ordinateur** (facile ou difficile).
- Match de **90 secondes** ; en cas d'égalité, **mort subite** : le prochain but gagne.
- On marque en envoyant le ballon dans le but adverse, de la tête ou avec un coup de pied.
- Écran de fin, touche **R** pour rejouer.

## Commandes (joueur 1)
| Touche | Action |
|---|---|
| A / D | Se déplacer |     | Q / D | Se déplacer |
| W | Sauter |              | Z | Sauter |
| Espace | Coup de pied |   | Espace | Coup de pied |

## Ce que j'ai codé
| Script | Rôle |
|---|---|
| `PlayerController.cs` | Le joueur : déplacement, saut, **pied qui tourne** pour frapper le ballon |
| `AiController.cs` | L'**IA** : elle suit le ballon, saute pour faire une tête, passe par-dessus le ballon et tire ; plus précise en mode difficile |
| `GameManager.cs` | Le match : score, chrono, mort subite, remise en jeu, fin de match |
| `Goal.cs` | La détection des buts |
| `menu.cs`, `play.cs`, `playjoueur.cs` | Le menu et le choix du mode (contre l'IA ou à deux) |

## Technologies
Unity 6 · C# · physique 2D · TextMeshPro · export WebGL sur GitHub Pages

## Contenu du dépôt
- `Scripts/` : le code C# du jeu

Auteur : Thomas Perez
