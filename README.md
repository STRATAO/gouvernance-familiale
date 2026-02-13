# 🏛️ Gouvernance Familiale - Outil d'Auto-positionnement

Outil complet pour accompagner les familles actionnaires dans leur réflexion sur la gouvernance familiale et actionnariale.

## 📋 Description

Cet outil permet à chaque membre d'une famille actionnaire de réfléchir et d'exprimer :
- Ses centres d'intérêt (stratégie, opérationnel, contrôle, transmission, représentation)
- Ses compétences mobilisables (finance, management, gouvernance, relationnel, expertise sectorielle, innovation)
- Sa disponibilité réelle (temps, horizon, priorité)
- Son type d'implication souhaité (actionnaire, comité, administrateur, mentor, dirigeant, animateur)

## 🚀 Déploiement sur GitHub Pages

### Étape 1 : Créer un repository GitHub

1. Allez sur [github.com](https://github.com) et connectez-vous
2. Cliquez sur le bouton **"New"** (ou **"+"** > **"New repository"**)
3. Donnez un nom à votre repository (ex: `gouvernance-familiale`)
4. Choisissez **"Public"** (obligatoire pour GitHub Pages gratuit)
5. Cliquez sur **"Create repository"**

### Étape 2 : Uploader les fichiers

**Option A : Via l'interface web GitHub**
1. Sur la page de votre nouveau repository, cliquez sur **"uploading an existing file"**
2. Glissez-déposez TOUS les fichiers de ce dossier :
   - `index.html`
   - `formulaire.html`
   - `generateur.html`
   - `README.md`
3. Ajoutez un message de commit (ex: "Initial commit")
4. Cliquez sur **"Commit changes"**

**Option B : Via Git (si vous êtes à l'aise avec la ligne de commande)**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/VOTRE-NOM/gouvernance-familiale.git
git push -u origin main
```

### Étape 3 : Activer GitHub Pages

1. Sur votre repository, cliquez sur **"Settings"** (Paramètres)
2. Dans le menu de gauche, cliquez sur **"Pages"**
3. Sous **"Source"**, sélectionnez **"main"** (ou **"master"**) comme branche
4. Cliquez sur **"Save"**
5. Attendez quelques minutes (GitHub va construire votre site)
6. Votre site sera accessible à : `https://VOTRE-NOM.github.io/gouvernance-familiale/`

### Étape 4 : Configurer l'URL dans le générateur

1. Une fois votre site publié, notez votre URL complète
2. Ouvrez le générateur de liens sur votre site : `https://VOTRE-NOM.github.io/gouvernance-familiale/generateur.html`
3. Dans le champ **"URL du formulaire hébergé"**, remplacez `VOTRE-NOM` par votre vrai nom d'utilisateur GitHub
4. L'URL devrait ressembler à : `https://jean-dupont.github.io/gouvernance-familiale/formulaire.html`

## 📁 Structure du projet

```
gouvernance-familiale/
├── index.html          # Page d'accueil du site
├── formulaire.html     # Formulaire d'auto-positionnement
├── generateur.html     # Générateur de liens personnalisés
└── README.md           # Ce fichier
```

## 🎯 Utilisation

### Pour les répondants

1. Accédez au lien personnalisé qui vous a été envoyé
2. Vérifiez que vos informations sont correctes
3. Répondez au questionnaire (10-15 minutes)
4. Choisissez d'envoyer par email ou de télécharger en PDF

### Pour les organisateurs

1. Accédez au générateur de liens : `https://VOTRE-NOM.github.io/gouvernance-familiale/generateur.html`
2. Configurez l'URL du formulaire et l'email du tiers de confiance
3. Ajoutez chaque membre de la famille
4. Générez tous les liens
5. Copiez et envoyez chaque lien par email personnalisé

## 🔒 Confidentialité

- Toutes les réponses sont envoyées directement par email via Web3Forms
- Aucune donnée n'est stockée sur ce site
- Les réponses sont traitées de manière confidentielle
- Seule une synthèse anonyme est partagée avec la famille

## 🛠️ Configuration Web3Forms

Le formulaire utilise Web3Forms pour l'envoi des emails. Pour l'utiliser :

1. Créez un compte gratuit sur [web3forms.com](https://web3forms.com)
2. Récupérez votre clé d'accès
3. Remplacez `c3e56da9-1aa5-473a-9c1a-3b56aeb114aa` dans `formulaire.html` par votre propre clé

Recherchez cette ligne dans `formulaire.html` :
```javascript
formData.append('access_key', 'c3e56da9-1aa5-473a-9c1a-3b56aeb114aa');
```

Et remplacez-la par :
```javascript
formData.append('access_key', 'VOTRE_CLE_ICI');
```

## 📧 Support

Pour toute question ou problème :
- Consultez la documentation GitHub Pages : [docs.github.com/pages](https://docs.github.com/pages)
- Vérifiez que tous les fichiers sont bien uploadés
- Assurez-vous que GitHub Pages est activé dans les paramètres

## 📝 Licence

Cet outil est fourni tel quel pour un usage familial privé.

---

**Bonne chance dans votre démarche de gouvernance familiale !** 🎉
