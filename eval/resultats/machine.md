# Mesures de la machine

> Rempli à partir de la séance 0 du [cours](../../COURS.md). Une mesure = une date, une valeur, et la façon de la refaire. Mémoire vidéo relevée au maximum avec `nvidia-smi` pendant le calcul.

## Le poste

| Élément | Valeur | Relevé le |
|---|---|---|
| Carte graphique | RTX 5060, 8 Go | |
| Pilote NVIDIA | | |
| Version de PyTorch (ComfyUI) | | |
| Version de CUDA (ComfyUI) | | |
| `sm_120` dans la liste des architectures | | |
| Calcul de test sur `cuda` réussi | | |

## Génération (1024 × 1024)

| Combinaison | Mémoire vidéo max | Temps par image | Date |
|---|---|---|---|
| SDXL seul | | | |
| + LoRA personnage | | | |
| + LoRA personnage et style | | | |
| + ControlNet | | | |
| + IP-Adapter | | | |
| Tout ensemble | | | |

## Entraînement

| LoRA | Résolution | Rang | Mémoire vidéo max | Durée totale | Date |
|---|---|---|---|---|---|
| | | | | | |

## Ce qui n'a pas tenu dans 8 Go

À compléter : la combinaison, le message d'erreur, ce qui a été retiré pour que ça passe.
