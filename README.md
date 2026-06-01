# EXTRAM SEN — Visualisations Capteurs IoT

Visualisations interactives issues du projet de data management des bases de capteurs de température placés dans des maisons (projet EXTRAM SEN).

## Contenu

- `index.html` — Page d'accueil avec liens vers les visualisations.
- `boxplot_sites.html` — Boxplot des températures par site.
- `boxplot_sites_par_toit.html` — Boxplot par site stratifié selon le type de toit.
- `temperature_periode_complete_peer_median.html` — Séries temporelles complètes après imputation par *peer median*.
- Dossiers `*_files/` — dépendances JS/CSS (plotly, htmlwidgets, jquery) nécessaires au rendu.

## Déploiement sur GitHub Pages

### 1. Créer un dépôt GitHub

```bash
cd "visualisation github"
git init
git add .
git commit -m "Initial commit — visualisations EXTRAM SEN"
git branch -M main
git remote add origin https://github.com/<votre-utilisateur>/<nom-du-depot>.git
git push -u origin main
```

### 2. Activer GitHub Pages

1. Sur GitHub, allez dans **Settings** → **Pages**.
2. Sous **Source**, sélectionnez la branche `main` et le dossier `/ (root)`.
3. Cliquez sur **Save**.
4. Patientez 1-2 minutes. Votre site sera accessible à :
   `https://<votre-utilisateur>.github.io/<nom-du-depot>/`

### 3. Fichier `.nojekyll`

Le fichier `.nojekyll` est **indispensable**. Sans lui, GitHub Pages ignore les dossiers commençant par `_` (ce qui n'est pas notre cas mais c'est aussi une bonne pratique pour éviter tout traitement Jekyll non désiré sur les dossiers `*_files`).

## Note sur la taille des fichiers

Le fichier `temperature_periode_complete_peer_median.html` fait environ **53 Mo**. GitHub accepte les fichiers jusqu'à 100 Mo, mais au-delà de 50 Mo un avertissement est affiché. Si vous souhaitez réduire la taille :

- Utilisez Git LFS (Large File Storage) pour ce fichier.
- Ou réduisez le nombre de points dans le script R via un sous-échantillonnage (par exemple une mesure toutes les 15 min au lieu de chaque mesure brute).

```bash
# Optionnel — activer Git LFS pour les gros HTML
git lfs install
git lfs track "*.html"
git add .gitattributes
```

## Mise à jour des visualisations

Quand vous régénérez les `.html` via votre script R (`Visualisation_v2.R`), il suffit de :

```bash
git add .
git commit -m "Update visualisations"
git push
```

GitHub Pages se met à jour automatiquement.
