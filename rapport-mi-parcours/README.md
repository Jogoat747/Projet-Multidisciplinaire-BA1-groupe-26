# Rapport de mi-parcours (LaTeX)

Code source LaTeX du rapport de mi-parcours du projet BA1 sur le moteur électrique à courant continu.

## Organisation des fichiers

| Fichier | Contenu |
|---|---|
| `main.tex` | Fichier principal : il assemble tout. C'est lui qu'on compile. |
| `preambule.tex` | Packages, couleurs, mise en page et commandes perso (encadrés, `\biblioentry`, …) |
| `sections/00_page_de_garde.tex` | Page de garde |
| `sections/01_resume.tex` | 1. Résumé exécutif |
| `sections/02_modeles.tex` | 2. Présentation des modèles |
| `sections/03_resultats.tex` | 3. Présentation des résultats clés |
| `sections/04_prototype_codes.tex` | 4. Prototype final et codes |
| `sections/05_budget.tex` | 5. Budget |
| `sections/06_bibliographie.tex` | 6. Bibliographie |
| `sections/07_annexes.tex` | 7. Annexes |
| `img/` | Images (logo de l'école, …) |

Pour modifier une section, il suffit d'ouvrir le fichier correspondant dans `sections/`.
Les sauts de page entre les sections sont dans `main.tex`.

Pour ajouter une section : créer un fichier dans `sections/`, puis ajouter une ligne
`\input{sections/nom_du_fichier}` au bon endroit dans `main.tex`.

## Compiler

Le rapport se compile avec **XeLaTeX** (il utilise `fontspec` et `polyglossia`).

- **Overleaf** : importer un zip de ce dossier, puis Menu > Compilateur > XeLaTeX. Le fichier principal est `main.tex`.
- **En local** (TeX Live ou MiKTeX) :

  ```bash
  latexmk -xelatex main.tex
  ```

Les PDF générés et fichiers auxiliaires sont ignorés par Git (voir `.gitignore`).
