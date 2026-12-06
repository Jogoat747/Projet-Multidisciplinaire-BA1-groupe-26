# Rapport de mi-parcours (LaTeX)

Code source LaTeX du rapport de mi-parcours du projet BA1 sur le moteur électrique à courant continu.

## Contenu

- `main.tex` : le rapport complet
- `img/` : images utilisées (logo de l'école)

## Compiler

Avec Overleaf : importer un zip de ce dossier comme nouveau projet.

En local, avec une distribution LaTeX (TeX Live, MiKTeX) :

```bash
latexmk -pdf main.tex
```

Les PDF générés et fichiers auxiliaires sont ignorés par Git (voir `.gitignore`).
