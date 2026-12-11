# Cours 6 — Prolonger un univers visuel avec l'IA générative

> **Module de cours produit par Claude Code (Anthropic), modèle Claude Opus 5.5. Créé le 11/12/2026**, à partir des sources officielles listées en fin de document. Faisabilité vérifiée le même jour dans la documentation de chaque outil. Le cours donne le chemin et les raisons de chaque choix ; les workflows, le code, les données et les mesures du projet sont ceux de Charles Burgy.

| | |
|---|---|
| **Durée estimée** | 5 à 6 semaines, soit 20 à 25 séances de 1 à 2 h (estimation, pas mesure) |
| **Niveau** | Intermédiaire |
| **Coût** | 0 €. Tout tourne en local sur la carte graphique du PC, avec des modèles et des logiciels ouverts |
| **Avant de commencer** | Le PC décrit plus bas, un pilote NVIDIA à jour, de la place sur le SSD, une petite base d'images d'un univers visuel, et Python, git et uv installés ([guide 01](https://github.com/burgycharlespro-lab/00-guides/blob/main/01-installation.md)) |

## Le projet en une phrase

Une page locale permet de choisir un personnage, une pose et une description, puis génère de nouveaux visuels qui respectent le style et les personnages d'un univers de jeu vidéo, appris à partir de quelques dizaines d'images.

## Pourquoi ce projet

Les projets 1 à 5 utilisent des modèles tels quels. Ici, pour la première fois, tu **adaptes un modèle** à tes données : tu l'entraînes. Tu touches aussi à la génération d'images, qui a ses propres notions (diffusion, débruitage, conditionnement) et une difficulté nouvelle : une image « réussie » ne se mesure pas aussi simplement qu'une classification.

C'est aussi un cas concret pour un studio de jeu vidéo : produire vite des variantes et des concepts. L'IA ne remplace pas les artistes, elle leur propose des pistes à reprendre.

## Ce que tu sauras faire à la fin

- Expliquer comment un modèle de diffusion fabrique une image, et le rôle de chaque réglage.
- Constituer et légender un jeu d'images pour un entraînement.
- Entraîner un LoRA de personnage et un LoRA de style sur une carte de 8 Go, et les évaluer proprement.
- Contrôler une image : pose, composition, image de référence, retouche d'une zone.
- Piloter ComfyUI depuis Python, puis mettre une interface simple devant.
- Mesurer ce que la machine permet (mémoire vidéo, temps) au lieu de le supposer.

---

## Le cadre : est-ce faisable sur ce PC, gratuitement ?

**Oui, à la limite basse pour l'entraînement.** Relevé du 11/12/2026 dans la documentation officielle de chaque outil :

| Étape | Faisable ? | Ce que dit la source |
|---|---|---|
| Faire tourner PyTorch sur une RTX 5060 | ✅ | La version portable NVIDIA de ComfyUI est livrée avec Python 3.13 et PyTorch CUDA 13.0, qui gère les cartes RTX 50 (doc d'installation ComfyUI) |
| Générer avec SDXL | ✅ | ComfyUI gère seul la mémoire vidéo (mode « dynamic VRAM » par défaut) |
| Entraîner un LoRA SDXL | ⚠️ Juste | « LoRA training can be done with 8GB GPU memory (10GB recommended) » (doc SDXL de kohya). Tu es au minimum : il faut les réglages d'économie, et ce sera lent |
| ControlNet + IP-Adapter avec SDXL | ⚠️ À mesurer | Aucune source officielle ne chiffre la mémoire. Un retour d'utilisateur les fait tourner ensemble sur une carte de 8 Go : un indice, pas une preuve |
| Entraîner un LoRA Flux | ❌ | Hors de portée de 8 Go sans louer un GPU, donc hors budget |

### Les choix, et pourquoi

| Choix | Pourquoi |
|---|---|
| **SDXL** comme modèle de base | C'est le plus gros modèle ouvert qu'on peut **entraîner** sur 8 Go d'après une doc officielle. Il est aussi le mieux outillé (ControlNet, IP-Adapter, variantes de style), et sa licence (CreativeML Open RAIL++-M) permet l'usage, avec des restrictions à lire |
| **Pas de Flux** | Il ne génère sur 8 Go qu'en version compressée et lente, et son entraînement demande plus de mémoire. Le louer en ligne casserait la règle des 0 € |
| **ComfyUI** pour générer | Chaque étape est un nœud visible : tu comprends ce qui se passe, au lieu d'appuyer sur un bouton. Il a aussi une API locale, indispensable pour l'interface du module 8 |
| **ComfyUI portable** | PyTorch y est déjà installé dans la bonne version pour ta carte. C'est le point qui fait échouer la plupart des installations sur RTX 50 |
| **OneTrainer** pour entraîner | Une interface graphique, un installateur Windows qui choisit seul la bonne version de CUDA, des préréglages SDXL, et un outil de légendes intégré (un logiciel de moins à installer) |
| **Gradio** pour l'interface | Tout en Python, que tu connais. Pas de JavaScript |
| **Un personnage, puis un style** | Chaque entraînement occupe la carte des heures. Petites étapes = erreurs vues tôt |
| **Mesurer avant d'empiler** | Sur 8 Go, chaque ajout (LoRA, ControlNet, IP-Adapter) peut faire déborder la mémoire. Seule ta mesure dit ce qui tient |

### Deux environnements Python séparés, et pourquoi

- **ComfyUI portable** a son propre Python, avec PyTorch.
- **OneTrainer** installe le sien.
- **Ton projet** (`uv`) n'a pas besoin de PyTorch : il parle à ComfyUI par le réseau local.

Les mélanger, c'est risquer qu'une installation remplace la version de PyTorch de l'autre. Et **on ne lance jamais ComfyUI et OneTrainer en même temps** : les deux se partageraient les 8 Go.

---

## Les droits sur les images

Ce point se règle **avant** de collecter la moindre image.

- Les images d'un studio appartiennent au studio. Les utiliser pour s'entraîner chez soi relève de l'étude personnelle. Les publier, ou publier un modèle qui les imite, n'est pas permis sans son accord.
- **Règle du dépôt** : aucune image du jeu de données, aucun LoRA entraîné et aucune image générée à partir d'un univers protégé ne va sur GitHub. Le dépôt contient la méthode, les réglages, les workflows, le code et les mesures.
- **Pour montrer des images dans le README**, deux options libres : tes propres dessins, ou un pack d'assets sous licence CC0 (par exemple ceux de Kenney). Tu peux refaire tout le cours une seconde fois sur ce pack, pour avoir des captures publiables.
- Noter la licence de chaque modèle téléchargé dans `entrainement/licences.md`.

**Pourquoi** : un dépôt public est copié et indexé dès sa mise en ligne. Ce qui y part ne se retire plus vraiment.

---

## L'arborescence visée

```
06-univers-visuel-ia/
├── app/
│   ├── client_comfy.py   parle à l'API de ComfyUI
│   ├── workflow.py       charge un workflow et remplace les valeurs
│   ├── interface.py      la page Gradio
│   └── galerie.py        garder / rejeter, avec les réglages
├── workflows/            les workflows ComfyUI (JSON)
├── entrainement/
│   ├── reglages/         les réglages de chaque LoRA (GABARIT.md fourni)
│   ├── licences.md       gabarit fourni
│   └── protocole_dataset.md   gabarit fourni
├── eval/
│   ├── prompts_fixes.csv les demandes de test (en-tête fourni)
│   ├── grille_notation.md     fournie
│   └── resultats/        les scores, machine.md (gabarit fourni)
├── tests/
├── dataset/              les images (ignorées par git)
├── modeles/              checkpoints, LoRA, ControlNet (ignorés par git)
└── sorties/              les images générées (ignorées par git)
```

**Pourquoi cette séparation** : ce qui se publie (code, réglages, mesures) est d'un côté, ce qui ne se publie pas (images, modèles) de l'autre, déjà exclu par `.gitignore`.

**Les gabarits fournis** sont des fiches à remplir, sans code. Le reste (`app/`, `workflows/`, `tests/`) se crée au fil des modules.

**Les guides communs** des projets 1 à 5 restent valables ici : [03 — architecture de travail](https://github.com/burgycharlespro-lab/00-guides/blob/main/03-architecture-de-travail.md), [04 — évaluation et mesures](https://github.com/burgycharlespro-lab/00-guides/blob/main/04-evaluation-et-mesures.md), [05 — git et GitHub](https://github.com/burgycharlespro-lab/00-guides/blob/main/05-git-et-github.md).

---

## Séance 0 — Mise en place

1. **Mettre à jour le pilote NVIDIA**, puis lancer `nvidia-smi` : la carte et sa mémoire doivent s'afficher.
   *Pourquoi* : PyTorch CUDA 13.0 exige un pilote récent. La doc de ComfyUI le dit : s'il ne démarre pas, mets le pilote à jour.
2. **Installer ComfyUI portable, version NVIDIA** (lien dans la doc d'installation officielle). Décompresser, lancer `run_nvidia_gpu.bat`, ouvrir la page locale.
3. **Vérifier que la carte est vraiment utilisable**, avec le Python livré dans le dossier portable :
   - `torch.__version__` et `torch.version.cuda` ;
   - `torch.cuda.get_device_name(0)` ;
   - `sm_120` doit apparaître dans `torch.cuda.get_arch_list()` (c'est le code des cartes RTX 50) ;
   - un vrai calcul : créer deux matrices sur `cuda` et les multiplier.
   *Pourquoi le vrai calcul* : des utilisateurs ont vu la carte détectée sans que les calculs fonctionnent. Seul un calcul prouve que tout marche.
4. **Ne pas installer xformers** ni de nœud qui réinstalle PyTorch.
   *Pourquoi* : un guide pour les RTX 50 signale que xformers peut rétrograder PyTorch vers une version qui ne connaît pas ta carte. ComfyUI n'en a pas besoin.
5. **Installer OneTrainer** avec `install.bat` (il crée son propre environnement).
6. Dépôt git local, `uv sync`, et vérifier que `dataset/`, `modeles/` et `sorties/` sont dans `.gitignore`.
7. Ouvrir `eval/resultats/machine.md` : il recevra toutes tes mesures de mémoire et de temps. Y noter les versions relevées au point 3.

**Réussi quand** : le calcul sur `cuda` passe, et ComfyUI s'ouvre dans le navigateur.

---

## Module 1 — Comprendre la génération et mesurer sa machine

**Objectif** : savoir ce que fait chaque nœud d'un workflow, et connaître les limites réelles du PC.

**Notions**

- **Diffusion** : le modèle part d'un bruit aléatoire et le nettoie pas à pas, guidé par le texte. Il travaille dans un espace compressé (l'« espace latent »), et le **VAE** retransforme le résultat en image.
  *Pourquoi l'espace latent* : travailler sur l'image entière demanderait bien plus de mémoire. C'est ce qui rend SDXL utilisable sur ta carte.
- **Checkpoint** : le fichier du modèle. **Encodeur de texte** : transforme ta phrase en nombres. SDXL en a deux.
- **Sampler** et **steps** : la méthode et le nombre de pas de nettoyage. **CFG** : à quel point le modèle suit le texte. **Seed** : la graine du bruit de départ. Même seed + mêmes réglages = même image.
- **Prompt négatif** : ce qu'on ne veut pas voir.
- **Gestion de la mémoire** : ComfyUI déplace seul les modèles entre la carte et la RAM. Les options comme `--lowvram` ne servent plus à rien dans ce mode (aide officielle des options de ComfyUI). On ne les ajoute que si une mesure montre un problème.

**À faire**

1. Télécharger le checkpoint SDXL de base (fiche officielle Stability AI). Noter sa licence et sa taille.
2. Construire à la main, nœud par nœud, le workflow de base : checkpoint, deux textes, latent vide, sampler, décodage VAE, sauvegarde.
   *Pourquoi à la main* : un workflow tout fait marche sans que tu saches pourquoi, et tu seras bloqué au premier changement.
3. Faire une grille : une même demande, une même seed, en ne changeant qu'un réglage à la fois (steps, CFG, sampler). Écrire ce que tu observes.
4. **Mesurer** pour une image en 1024 × 1024 : le temps de génération et la mémoire vidéo au maximum (`nvidia-smi` pendant la génération). Les mettre dans `machine.md`, avec la date.
   *Pourquoi* : cette première mesure sert de référence. Chaque ajout des modules suivants sera comparé à elle.
5. Enregistrer le workflow dans `workflows/01-base.json`.

**Réussi quand** : tu peux expliquer chaque nœud à quelqu'un, et `machine.md` contient ta première mesure.

**Piège** : changer deux réglages à la fois. Tu ne sauras plus lequel a fait quoi.

---

## Module 2 — Le jeu de données

**Objectif** : 20 à 40 images propres d'**un seul personnage**, légendées.

**Notions**

- Le modèle apprend **ce qui se répète** dans les images. Si le personnage est toujours sur fond bleu, le fond bleu fera partie du personnage.
- La **légende** décrit ce qui doit rester variable (la pose, le décor, l'expression). Ce qui n'est pas décrit est absorbé par le **mot déclencheur** (par exemple `prsnA`, un mot qui n'existe pas).
  *Pourquoi un mot inventé* : un vrai mot (« guerrier ») a déjà un sens pour le modèle, qui se mélangerait à ton personnage.
- La qualité compte plus que la quantité : une image floue ou mal recadrée abîme le résultat.
- **Aspect ratio bucketing** : OneTrainer range les images par format (carré, portrait, paysage). Inutile de tout recadrer en carré.

**À faire**

1. Écrire `entrainement/protocole_dataset.md` en 10 lignes : quelles images, quel cadrage, quelle taille minimale, quelles exclusions.
2. Rassembler les images. Varier les poses, les angles (face, profil, trois-quarts), les expressions et les cadrages (en pied, buste).
3. Retirer les doublons, les images floues et celles où le personnage est caché. Garder une taille proche de 1024 px de côté (résolution native de SDXL).
4. Produire un premier jet de légendes avec **l'outil de légendes de OneTrainer** : WD-1.4 (mots-clés, adapté au dessin) ou BLIP-2 (phrases).
   *Pourquoi celui-là* : il est déjà installé avec OneTrainer. Un outil de plus = un environnement de plus à maintenir.
5. **Relire chaque légende à la main.** Mettre le mot déclencheur en tête. Retirer ce qui décrit le personnage lui-même (couleur des cheveux, tenue fixe).
   *Pourquoi les retirer* : un trait décrit dans la légende reste lié au mot qui le décrit, pas au personnage. Il faudrait le répéter à chaque demande.
6. Ranger dans `dataset/prsnA/` : `001.png` + `001.txt`, etc.

**Réussi quand** : chaque image a sa légende relue, et le protocole permettrait à quelqu'un d'autre de refaire le jeu.

**Piège** : trop d'images presque identiques (une même scène sous dix angles proches). Le modèle les recopiera.

---

## Module 3 — Premier LoRA, sur 8 Go

**Objectif** : un LoRA qui fait apparaître le personnage avec son mot déclencheur.

**Notions**

- **LoRA** : au lieu de réentraîner tout le modèle (des milliards de nombres), on ajoute de petites matrices qui modifient son comportement. Le fichier est petit et se branche sur le modèle de base.
  *Pourquoi un LoRA et pas un réentraînement complet* : la doc de kohya indique 24 Go pour réentraîner SDXL en entier, contre 8 Go minimum pour un LoRA.
- **Rang** (« rank » ou « dim ») : la taille de ces matrices. Plus grand = plus de capacité, plus de mémoire, plus de risque d'apprendre par cœur.
- **Pas d'apprentissage** (« learning rate »), **époques**, **steps** : la vitesse et la durée de l'apprentissage.
- **Sous-apprentissage** : le personnage n'est pas reconnu. **Sur-apprentissage** : il est figé, toujours la même pose, le même fond, et le style se dégrade.

**Les réglages pour 8 Go, et pourquoi** (recommandations de la doc SDXL de kohya, à retrouver sous d'autres noms dans OneTrainer) :

| Réglage | Pourquoi |
|---|---|
| **Entraîner le U-Net seul** (pas les encodeurs de texte) | Économise de la mémoire, et la doc le recommande fortement pour SDXL : avec deux encodeurs de texte, le résultat devient imprévisible |
| **Gradient checkpointing** | Le modèle recalcule certains résultats au lieu de les garder en mémoire. Plus lent, beaucoup moins de mémoire |
| **Latents et sorties des encodeurs de texte en cache** | Images et légendes sont transformées une fois pour toutes, avant l'entraînement : ces calculs n'occupent plus la carte. Limite : on ne peut plus mélanger les mots des légendes au hasard |
| **Optimiseur 8 bits ou Adafactor** | L'optimiseur garde des informations pour chaque nombre entraîné. En 8 bits, elles prennent moins de place |
| **Rang de 4 à 8** | La valeur que la doc donne pour 8 Go |
| **Batch de 1** | Une image à la fois : le minimum de mémoire |

Aucun préréglage OneTrainer officiel pour SDXL sur 8 Go n'a été trouvé le 11/12/2026. On part du préréglage LoRA SDXL et on applique ce tableau.

**À faire**

1. Fermer ComfyUI, le navigateur avec des onglets lourds et les jeux.
   *Pourquoi* : tout ce qui occupe la carte manque à l'entraînement.
2. Dans OneTrainer, partir du préréglage LoRA SDXL et appliquer le tableau. Recopier chaque réglage choisi dans `entrainement/reglages/prsnA-v1.md`, avec une ligne qui dit pourquoi.
3. Faire enregistrer le LoRA à plusieurs étapes (par exemple à chaque époque), pas seulement à la fin.
   *Pourquoi* : le meilleur LoRA n'est souvent pas le dernier. Le module 4 servira à choisir.
4. Lancer. **Mesurer** la mémoire vidéo au maximum et la durée totale. Les noter dans `machine.md`.
5. Si la mémoire déborde : baisser d'abord la résolution d'entraînement (768 au lieu de 1024), puis le rang. Noter ce qui a marché.

**Réussi quand** : l'entraînement va jusqu'au bout sans erreur de mémoire, et les fichiers intermédiaires sont dans `modeles/lora/`.

---

## Module 4 — Évaluer un LoRA, comme une expérience

**Objectif** : choisir la bonne étape d'entraînement avec une méthode, pas au coup d'œil sur une seule image.

**Notions**

- **Banc de test fixe** : toujours les mêmes demandes, les mêmes seeds, les mêmes réglages. Seul le LoRA change.
  *Pourquoi* : sinon, on compare le hasard d'une seed, pas les LoRA.
- **Référence bête** : que donne le modèle de base sans LoRA, avec seulement une description détaillée du personnage ? Ton LoRA doit faire nettement mieux.
  *Pourquoi* : sans référence, impossible de dire si l'entraînement a apporté quelque chose.
- La note humaine, faite avec une grille, reste la meilleure mesure ici. Un score automatique la complète, il ne la remplace pas.
- **Score de ressemblance** (option) : un modèle comme CLIP transforme chaque image en vecteur. On compare les images générées aux images du jeu de données. Ce score dit « ressemble à », pas « est réussi ». Il monte aussi quand le LoRA recopie.

**À faire**

1. Écrire `eval/prompts_fixes.csv` : 8 à 12 demandes qui couvrent des cas **absents** du jeu de données (autre pose, autre décor, une action), avec une seed fixe par ligne.
   *Pourquoi des cas absents* : redemander une image du jeu de données mesure la mémoire du LoRA, pas sa capacité à créer.
2. Générer la grille : en lignes les demandes, en colonnes la référence bête puis chaque étape du LoRA.
3. Utiliser la grille de notation fournie (`eval/grille_notation.md`) : 0 à 2 sur trois critères, personnage reconnaissable, demande respectée, défauts visibles. Noter toutes les images **sans savoir de quelle colonne elles viennent** (mélanger, noter, puis retrouver).
   *Pourquoi à l'aveugle* : quand on sait quelle version on regarde, on note ce qu'on espère voir.
4. Option : calculer le score de ressemblance avec open_clip en Python. Il demande PyTorch : l'installer dans le projet depuis l'index CUDA 13.0 de PyTorch, pas la version par défaut. Tes notes et le score sont-ils d'accord ?
5. Choisir l'étape retenue et écrire pourquoi dans `eval/resultats/prsnA-v1.md`.

**Réussi quand** : le choix de l'étape s'appuie sur un tableau de notes, et la référence bête y figure.

---

## Module 5 — Le style, et combiner deux LoRA

**Objectif** : un LoRA de style, puis le personnage dans ce style, dans des scènes nouvelles.

**Notions**

- Un LoRA de **style** apprend un trait, une palette et une lumière, sur des images **variées** de l'univers (décors, objets, plusieurs personnages). La légende décrit le contenu, le mot déclencheur porte le style.
  *Pourquoi des images variées* : si elles montrent toutes le même personnage, le LoRA de style apprendra ce personnage.
- Deux LoRA se combinent avec un **poids** chacun. Trop forts, ils se gênent. On cherche le couple de poids qui garde les deux.

**À faire**

1. Constituer `dataset/style/` en suivant le même protocole (légendes relues).
2. Entraîner `style-v1`, avec la même méthode et les mêmes mesures qu'au module 3.
3. Faire une grille des poids : personnage de 0,6 à 1,0, style de 0,4 à 1,0. Noter avec la grille du module 4.
4. Mesurer la mémoire vidéo avec les deux LoRA chargés.

**Réussi quand** : tu as un couple de poids justifié par la grille, noté dans le README.

---

## Module 6 — Contrôler l'image

**Objectif** : imposer une pose, une composition ou une ambiance, et corriger une zone.

**Notions**

- **ControlNet** : un réseau ajouté qui force la structure de l'image à suivre une carte : squelette de pose (OpenPose), contours, profondeur.
- **ControlNet Union SDXL** (licence Apache 2.0) : un seul modèle qui gère plus de dix types de contrôle.
  *Pourquoi celui-là* : un fichier au lieu de plusieurs, donc moins de place sur le SSD et moins de modèles à charger dans 8 Go.
- **Préprocesseurs** : ils fabriquent la carte (le squelette à partir d'une photo, par exemple). Ils viennent du paquet de nœuds `comfyui_controlnet_aux`.
- **IP-Adapter** : transmet l'ambiance ou le contenu d'une image de référence, sans entraînement, « comme un LoRA d'une seule image » selon son auteur.
- **Inpainting** : régénérer seulement une zone masquée (une main, un accessoire).
- **Upscale** : agrandir l'image finale.

> [!NOTE]
> **IP-Adapter est une option.** Le paquet de nœuds qui l'apporte à ComfyUI (`ComfyUI_IPAdapter_plus`) est en « maintenance seulement » depuis le 14/04/2025, d'après son auteur. Il peut cesser de marcher après une mise à jour de ComfyUI. Le projet est complet sans lui : LoRA de style + ControlNet suffisent.

**À faire**

1. Installer `comfyui_controlnet_aux` et le ControlNet Union SDXL. Noter leurs licences.
2. Ajouter le contrôle de pose au workflow. Tester avec 5 poses dessinées ou extraites d'une photo.
3. Option : ajouter l'IP-Adapter, séparément. Qu'apporte-t-il que le LoRA de style n'apporte pas ?
4. Faire un workflow d'inpainting pour corriger une main ratée.
5. **Mesurer** la mémoire vidéo et le temps pour chaque combinaison : base + LoRA, + ControlNet, + IP-Adapter, tout ensemble. Tableau dans `machine.md`.
   *Pourquoi* : aucune source officielle ne chiffre ces combinaisons sur 8 Go. Ta mesure sera la référence.
6. Si tout ne tient pas : générer d'abord en plus petit avec le contrôle, puis agrandir la meilleure image dans un second temps.
   *Pourquoi* : les deux étapes ne chargent pas les mêmes modèles en même temps, donc le pic de mémoire baisse.
7. Enregistrer `workflows/02-personnage-pose.json` et `workflows/03-inpainting.json`.

**Réussi quand** : le personnage prend une pose imposée, dans le style, sans débordement de mémoire.

**Piège** : un ControlNet ou un IP-Adapter prévu pour SD 1.5 ne marche pas avec SDXL. Erreur ou image ratée. Vérifier « SDXL » sur chaque fichier.

---

## Module 7 — Piloter ComfyUI depuis Python

**Objectif** : lancer une génération depuis un script, sans toucher à l'interface de ComfyUI.

**Notions**

- ComfyUI est aussi un serveur local. Il reçoit un workflow au **format API** (un JSON où chaque nœud a un numéro), le met en file d'attente, et rend les images produites.
- On envoie le workflow en `POST` sur `/prompt`. On attend la fin par une connexion **websocket**, puis on récupère les images par `/history`. C'est la méthode que la documentation officielle recommande dans la plupart des cas.
  *Pourquoi un websocket* : le serveur te prévient quand c'est fini. Sinon, il faudrait lui redemander en boucle.
- Le JSON exporté est un **gabarit** : le script remplace seulement quelques valeurs (texte, seed, LoRA, image de pose).

**À faire**

1. Exporter `02-personnage-pose` au format API (option d'export du menu Workflow de ComfyUI). Ouvrir le JSON et repérer les numéros des nœuds à modifier.
2. Lire `script_examples/websockets_api_example.py` dans le dépôt officiel de ComfyUI. Le comprendre ligne à ligne avant d'écrire le tien.
   *Pourquoi le lire d'abord* : c'est l'exemple maintenu par les auteurs. Il te montre l'ordre des échanges avec le serveur.
3. `uv add websocket-client`. Écrire `workflow.py` : charger le gabarit, remplacer les valeurs, vérifier que chaque nœud attendu existe (sinon, erreur claire).
4. Écrire `client_comfy.py` : envoyer, attendre la fin, récupérer les images, les ranger dans `sorties/` avec un JSON des réglages à côté.
5. Gérer les erreurs : ComfyUI éteint, nœud manquant, délai dépassé. Chacune a un message clair.
6. Tester `workflow.py` avec pytest, sur un petit JSON de test (sans lancer ComfyUI).
   *Pourquoi sans ComfyUI* : un test qui demande la carte graphique ne tourne ni vite ni partout.

**Réussi quand** : `python -m app.client_comfy "prsnA court sous la pluie" --seed 42` produit l'image et son fichier de réglages.

**Piège** : les numéros de nœuds changent quand tu modifies le workflow dans ComfyUI. Après chaque modification, réexporter et relancer les tests.

---

## Module 8 — L'interface

**Objectif** : une page utilisable par quelqu'un qui ne connaît pas ComfyUI.

**Notions**

- **Gradio** : on décrit des champs et une fonction Python, on obtient une page web locale.
- Une interface utile **cache** les réglages techniques et **montre** ce qui compte pour l'artiste.
- **Traçabilité** : chaque image gardée doit pouvoir être refaite, d'où les réglages enregistrés à côté.

**À faire**

1. `uv add gradio`.
2. Écrire `interface.py` avec : un menu des personnages (les LoRA présents), un menu des styles, une image de pose (facultative), une description, un nombre de variantes (1 à 4).
   *Pourquoi 4 au plus* : les images passent une par une dans la file de ComfyUI sur ta carte. Au-delà, l'attente devient longue (à vérifier avec tes mesures).
3. Une galerie des résultats, avec les boutons « garder » et « rejeter ». `galerie.py` range les images gardées dans `sorties/gardees/` avec leurs réglages, et compte les rejets.
4. Afficher un message clair quand ComfyUI n'est pas lancé.
5. Faire tester la page par quelqu'un d'autre, sans explication. Noter où cette personne bloque.

**Réussi quand** : une personne extérieure génère et garde une image sans ton aide.

---

## Module 9 — Boucler : version 2

**Objectif** : améliorer le LoRA avec les meilleures images produites, et prouver que c'est mieux.

**Notions**

- Réentraîner sur ses propres images générées renforce aussi leurs défauts. On ne garde que des images **triées à la main**, et on les mélange aux images d'origine, sans les remplacer.
  *Pourquoi* : si le modèle apprend surtout de ses propres sorties, ses défauts s'accumulent d'une version à l'autre.
- La comparaison v1 / v2 se fait sur le **même banc de test** qu'au module 4.

**À faire**

1. Choisir 10 à 20 images gardées qui ajoutent des poses ou des angles absents du jeu d'origine.
2. Les légender, les ajouter, entraîner `prsnA-v2` avec les mêmes réglages.
   *Pourquoi les mêmes réglages* : une seule chose change (les données). Sinon, impossible de savoir ce qui a fait la différence.
3. Rejouer le banc de test. Tableau v1 / v2 dans le README.

**Réussi quand** : le tableau montre un gain, ou dit honnêtement qu'il n'y en a pas, avec une hypothèse.

---

## Module 10 — Finition

1. Le schéma en Mermaid : jeu de données → LoRA → workflow ComfyUI → client Python → interface.
2. Le README complet : résultats, mesures de la machine, limites, droits.
3. Les captures d'écran : seulement des images libres de droits (tes dessins ou le pack CC0).
4. `ruff` et les tests passent.

## Le livrable

- [ ] Le dépôt, sans aucune image ni modèle de l'univers étudié
- [ ] Les réglages de chaque LoRA, avec leur justification
- [ ] Le banc de test, la grille de notation et les tableaux de résultats (v1, v2, poids, combinaisons)
- [ ] Le tableau des mesures de la machine (mémoire vidéo, temps), daté
- [ ] Les workflows ComfyUI, l'interface Gradio et ses tests
- [ ] Les limites : ce que le LoRA rate, ce que 8 Go empêchent

## Ce que ce projet réutilise

La référence bête et le banc de test fixe (projets 1 à 5), pytest et ruff (projet 4), le journal de séance.

## Sources officielles (consultées le 11/12/2026)

- ComfyUI, dépôt : https://github.com/Comfy-Org/ComfyUI
- ComfyUI, installation et version portable : https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md
- ComfyUI, options de lancement (mémoire) : https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/cli_args.py
- ComfyUI, exemples d'API : https://docs.comfy.org/development/comfyui-server/api-examples
- ComfyUI, scripts d'exemple : https://github.com/Comfy-Org/ComfyUI/tree/master/script_examples
- PyTorch, installation : https://pytorch.org/get-started/locally/
- Forum PyTorch, cartes RTX 50 sous Windows : https://discuss.pytorch.org/t/cuda-support-for-rtx-50x-on-windows/221309
- SDXL, fiche du modèle et licence : https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0
- OneTrainer : https://github.com/Nerogar/OneTrainer
- kohya sd-scripts, entraînement SDXL et mémoire : https://github.com/kohya-ss/sd-scripts/blob/main/docs/train_SDXL-en.md
- Hugging Face Diffusers, entraînement LoRA (notions) : https://huggingface.co/docs/diffusers/training/lora
- LoRA, article d'origine : https://arxiv.org/abs/2106.09685
- ControlNet, article d'origine : https://arxiv.org/abs/2302.05543
- ControlNet Union SDXL : https://huggingface.co/xinsir/controlnet-union-sdxl-1.0
- Préprocesseurs ControlNet pour ComfyUI : https://github.com/Fannovel16/comfyui_controlnet_aux
- IP-Adapter : https://github.com/tencent-ailab/IP-Adapter
- IP-Adapter pour ComfyUI (maintenance seulement) : https://github.com/cubiq/ComfyUI_IPAdapter_plus
- open_clip : https://github.com/mlfoundations/open_clip
- Gradio : https://www.gradio.app/docs
- Assets CC0 de Kenney : https://kenney.nl/assets
