# Mon blog (Jekyll + GitHub Pages)

## Écrire un article
Créer `_posts/AAAA-MM-JJ-titre.md` avec un front matter (`layout`, `title`, `date`), puis commit + push sur `main`.

## Prévisualiser en local
```bash
bundle install
bundle exec jekyll serve
```
Puis ouvrir http://localhost:4000

## Déploiement
Le workflow `.github/workflows/pages.yml` construit et publie le site à chaque push sur `main`.
Dans le dépôt GitHub : **Settings → Pages → Source : GitHub Actions**.
