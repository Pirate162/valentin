# Mon site GitHub Pages

## Mettre en ligne sur GitHub

### 1. Créer un dépôt sur GitHub
- Va sur [github.com](https://github.com) et connecte-toi
- Clique sur **"New"** (ou le bouton **+** → **New repository**)
- Donne un nom à ton dépôt (ex. : `mon-site` ou `weshhhh`)
- Laisse **Public** et ne coche pas "Add a README"
- Clique sur **Create repository**

### 2. Activer GitHub Pages
- Dans ton dépôt, va dans **Settings** (Paramètres)
- Dans le menu de gauche, clique sur **Pages**
- Sous **Source**, choisis **Deploy from a branch**
- Sous **Branch**, choisis **main** (ou **master**) et le dossier **/ (root)**
- Clique sur **Save**

### 3. Envoyer ton code depuis ton PC
Ouvre un terminal dans le dossier du projet (`c:\Weshhhh`) et exécute :

```bash
git init
git add .
git commit -m "Premier commit - site en ligne"
git branch -M main
git remote add origin https://github.com/TON-USERNAME/NOM-DU-REPO.git
git push -u origin main
```

Remplace **TON-USERNAME** par ton nom d’utilisateur GitHub et **NOM-DU-REPO** par le nom du dépôt.

### 4. Récupérer le lien de ton site
Quelques minutes après le push, ton site sera en ligne à l’adresse :

**https://TON-USERNAME.github.io/NOM-DU-REPO/**

Exemple : si ton user est `dazia` et le repo `mon-site`, ce sera :  
**https://dazia.github.io/mon-site/**

---

Pour modifier le site : édite les fichiers, puis :
```bash
git add .
git commit -m "Description des changements"
git push
```
