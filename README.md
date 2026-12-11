# Prolonger un univers visuel avec l'IA générative

> **État : projet en cours.** Les résultats sont remplis au fil des mesures. Une case « à mesurer » n'a pas encore de chiffre.

Une page locale permet de choisir un personnage, une pose et une description, puis génère de nouveaux visuels qui respectent le style et les personnages d'un univers de jeu vidéo, appris à partir de quelques dizaines d'images. Le tout tourne sur un PC personnel (carte graphique de 8 Go), avec des outils ouverts.

## Ce que le projet montre

- Jeu d'images constitué et légendé selon un protocole écrit
- Entraînement de LoRA (personnage et style) sur SDXL, dans 8 Go de mémoire vidéo
- Évaluation sur un banc de test fixe, contre une référence sans LoRA
- Contrôle de l'image : pose (ControlNet), référence (IP-Adapter), retouche (inpainting)
- ComfyUI piloté depuis Python, interface Gradio avec galerie « garder / rejeter »
- Mesures de la machine : mémoire vidéo et temps pour chaque combinaison

## Résultats mesurés

| LoRA | Personnage reconnaissable | Demande respectée | Défauts visibles | Nombre d'images notées |
|---|---|---|---|---|
| Référence sans LoRA | à mesurer | | | |
| Personnage v1 | à mesurer | | | |
| Personnage v2 | à mesurer | | | |

- Date de la mesure : à compléter
- Modèle de base : à compléter
- Grille de notation : à compléter
- Commande pour refaire la mesure : à compléter

## La machine

| Pièce | Modèle |
|---|---|
| Carte graphique | RTX 5060, 8 Go |
| Processeur | Intel Core i7-14700KF |
| Mémoire | 32 Go |

| Combinaison | Mémoire vidéo max | Temps par image (1024 px) |
|---|---|---|
| SDXL seul | à mesurer | à mesurer |
| + LoRA personnage et style | à mesurer | à mesurer |
| + ControlNet | à mesurer | à mesurer |
| + IP-Adapter | à mesurer | à mesurer |

## Installation

Il faut Python 3.12, [uv](https://docs.astral.sh/uv/), [ComfyUI portable pour NVIDIA](https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md) (livré avec PyTorch CUDA 13.0, qui gère les cartes RTX 50) et [OneTrainer](https://github.com/Nerogar/OneTrainer). Chacun garde son propre environnement Python : voir le cadre dans [COURS.md](COURS.md).

```
uv sync
```

## Utilisation

À compléter : la commande qui lance l'interface et une capture d'écran (images libres de droits seulement).

## Comment ça marche

À compléter : un schéma (Mermaid) et cinq lignes d'explication.

## Données et droits

Les images de l'univers étudié, les LoRA entraînés et les images générées à partir de cet univers **ne sont pas publiés** : ils appartiennent à leurs auteurs. Le dépôt contient la méthode, les réglages, les workflows, le code et les mesures. Les captures du README viennent de dessins personnels ou d'assets sous licence CC0.

## Limites connues

À compléter : ce que le LoRA rate encore, ce que 8 Go de mémoire vidéo empêchent.

## Coût

0 €. Le projet tourne en local avec des modèles ouverts. Aucun service payant ni GPU loué.

## Crédits

- **Workflows, code, données et mesures** : Charles Burgy.
- **Cours suivi ([COURS.md](COURS.md)) et structure de départ** : module produit par Claude Code (Anthropic), modèle Claude Opus 5.5, créé le 11/12/2026.
- **Sources officielles** : listées à la fin de [COURS.md](COURS.md).

## Licence

[MIT](LICENSE) pour le code et la documentation. Projet d'apprentissage, sans but commercial.
