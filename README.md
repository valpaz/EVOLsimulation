# Evol — simulation d'évolution de la vie artificielle

Evol est un monde 2D où des créatures (« mobs ») naissent, mangent, chassent, se reproduisent et meurent.
Chaque mob est piloté par ses propres réseaux de neurones, qui évoluent génération après génération
(neuro-évolution NEAT). Rien n'est programmé à l'avance : la fuite, la chasse en groupe, la protection
des petits ou la communication ne peuvent qu'émerger de la sélection naturelle.

## Ce que fait la simulation

- **Trois régimes** : herbivores, omnivores et carnivores. Le régime est un gène continu, qui évolue aussi.
- **Un corps qui évolue** : taille, attaque, défense, vision, acuité, allure (vitesse)… Chaque trait a un coût en énergie.
- **Un cerveau en cinq réseaux** :
  - un réseau général choisit le mode : manger, s'accoupler, rester en groupe ou se défendre ;
  - quatre réseaux moteurs, un par mode, pilotent le déplacement.
- **Des réseaux de départ pré-câblés** (`cerveaux.py`), que l'évolution modifie ensuite librement.
- **Les espèces, la généalogie complète et les lignées**, suivies tout au long de la partie.
- **Un monde vivant** :
  - de l'herbe qui pousse et se broute, des carcasses, des montagnes ;
  - un cycle jour/nuit avec des ombres ;
  - un signal que les mobs peuvent émettre, sans aucun sens au départ.
- **Un « grand monde »** : la carte est découpée en morceaux, chacun calculé par un processus. Les mobs passent d'un morceau à l'autre sans coupure, et tout s'affiche dans une seule fenêtre.

## Installation

Il faut Python 3.10 ou plus récent :

```bash
pip install pygame==2.5.2 numpy graphviz
```

`graphviz` (le paquet Python et le programme `dot`) ne sert qu'à dessiner les réseaux de mobs choisis
avec la souris. NEAT est inclus dans le dépôt (`neatv10/`, une version modifiée de neat-python).

## Lancer une partie

```bash
python3 main.py                  # une seule carte
python3 lancer_monde.py 2 2      # grand monde de 2 x 2 morceaux (4 processus)
```

Options utiles de `lancer_monde.py` (la liste complète s'affiche au lancement) :

| Option | Effet |
|---|---|
| `--frames N` | s'arrête proprement après N frames |
| `--fps-max N` | limite la vitesse, utile sur un portable qui chauffe |
| `--sans-fenetre` | tourne sans affichage |
| `--tableau` | ouvre la page de résultats et la généalogie en direct |
| `--voir I J` | ouvre aussi la fenêtre détaillée d'un morceau |

Dans la fenêtre : la molette zoome, le clic du milieu ou les flèches déplacent la vue, Espace met en pause,
et Échap arrête proprement.

## Résultats

Chaque partie en grand monde écrit tout dans `Courbes/<date>_monde_NxM/`. Le dossier `Dernier_monde`
mène toujours à la partie la plus récente.

- **`OUVRIR.html`** (double-clic, sans serveur) : aperçu, plus de 80 courbes, espèces, dessins des réseaux
  de neurones, généalogie, réglages de la partie, performances. La page se met à jour toutes les 30 s pendant la partie.
- `courbes.csv`, `especes.csv` : toutes les mesures.
- `genealogie/` : naissances, morts, arbre des espèces (`genealogie.html`), résumé des lignées.
- `reseaux/` : les réseaux de quelques mobs par espèce, toutes les 144 000 frames, avec leurs images SVG.

## Organisation du code

| Fichier | Rôle |
|---|---|
| `Evol_v10.py` | la simulation : le monde, les mobs, la reproduction, tous les réglages (constantes en majuscules) |
| `moteur.py` | le tour de boucle vectorisé (numpy) : perception, réseaux, déplacement, énergie |
| `cerveaux.py` | le câblage des réseaux de la première génération |
| `neatv10/`, `config_NN_*.txt` | la neuro-évolution et ses réglages |
| `herbe.py`, `lumiere.py` | l'herbe, le soleil et les ombres |
| `monde.py`, `lancer_monde.py` | le grand monde : morceaux, migrations, fusion des données |
| `courbes.py`, `genealogie.py`, `tableau_monde.py`, `voir_reseaux.py` | les mesures et les pages de résultats |
| `render.py`, `utils3.py` | l'affichage et les outils |

## Licence

Code sous licence [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/) :
vous pouvez l'utiliser, le modifier et le partager librement, mais **pas pour un usage commercial**.

Le dossier `neatv10/` est dérivé de [neat-python](https://github.com/CodeReclaimers/neat-python)
(licence BSD 3-Clause). Sa notice de licence d'origine doit être conservée dans ce dossier.
