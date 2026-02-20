# Custom Boots - Landing Page

![Custom Boots Logo](images/logo.png)

Une landing page 3D immersive pour **Custom Boots** - Service de personnalisation de chaussures de football.

## 🚀 Déploiement sur GitHub Pages

### Étape 1 : Créer un nouveau repository GitHub

1. Allez sur [GitHub](https://github.com)
2. Cliquez sur "New repository"
3. Nommez-le `custom-boots` (ou autre nom)
4. Rendez-le **Public**
5. Cliquez sur "Create repository"

### Étape 2 : Uploader les fichiers

#### Méthode 1 : Upload direct (recommandé pour débutants)

1. Dans votre nouveau repository, cliquez sur **"Add file"** → **"Upload files"**
2. Glissez-déposez TOUS les fichiers de ce dossier :
   - `index.html`
   - `styles.css`
   - `script.js`
   - Le dossier `images/` avec toutes les images
3. Cliquez sur **"Commit changes"**

#### Méthode 2 : Via Git (pour utilisateurs avancés)

```bash
# Dans le dossier custom-boots
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/custom-boots.git
git push -u origin main
```

### Étape 3 : Activer GitHub Pages

1. Dans votre repository, allez dans **Settings**
2. Cliquez sur **Pages** dans le menu de gauche
3. Sous "Source", sélectionnez **Deploy from a branch**
4. Sélectionnez la branche **main** et dossier **/(root)**
5. Cliquez sur **Save**

### Étape 4 : Accéder à votre site

Après 2-3 minutes, votre site sera disponible à :
```
https://VOTRE_USERNAME.github.io/custom-boots
```

## 📁 Structure des fichiers

```
custom-boots/
├── index.html          # Page principale
├── styles.css          # Styles 3D et animations
├── script.js           # Interactivité et effets
├── README.md           # Ce fichier
└── images/
    ├── logo.png        # Logo Custom Boots
    ├── boots1.jpg      # Photos produits
    ├── boots2.jpg
    ├── boots3.jpg
    ├── boots4.jpg
    ├── custom1.jpg
    ├── custom2.jpg
    └── custom3.jpg
```

## ✨ Fonctionnalités

- 🎨 **Design 3D immersif** avec effets de particules
- 🔥 **Animations fluides** et transitions élégantes
- 📱 **Responsive** - s'adapte à tous les écrans
- 💬 **Bouton WhatsApp flottant** pour contact rapide
- 🖼️ **Galerie avec lightbox** pour voir les créations
- 🎯 **Effets de survol 3D** sur les cartes
- ⚡ **Performance optimisée**

## 🎨 Technologies utilisées

- HTML5
- CSS3 (Animations 3D, Grid, Flexbox)
- JavaScript vanilla (Canvas, Intersection Observer)
- Font Awesome (icônes)
- Google Fonts (Orbitron, Poppins)

## 📞 Contact WhatsApp

Le bouton WhatsApp est configuré avec ce lien :
```
https://api.whatsapp.com/qr/C2DUN7YXYNIRB1?autoload=1&app_absent=0
```

Pour le modifier, recherchez ce lien dans `index.html` et remplacez-le.

## 📝 Personnalisation

### Modifier les tarifs

Dans `index.html`, recherchez la section `#pricing` et modifiez les prix.

### Modifier les images

Remplacez les fichiers dans le dossier `images/` par vos propres images (mêmes noms de fichiers).

### Modifier les couleurs

Dans `styles.css`, modifiez les variables CSS au début du fichier :
```css
:root {
    --primary: #00d4ff;
    --secondary: #ff006e;
    --accent: #ffbe0b;
    ...
}
```

## 🚀 Performance

- Temps de chargement : < 2s
- Score Lighthouse : 90+
- Pas de dépendances externes lourdes

## 📄 Licence

© 2024 Custom Boots. Tous droits réservés.

---

**Créé avec ❤️ pour les passionnés de football**
