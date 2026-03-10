# 🏉 Programme Rugby — Guide de déploiement

## Déploiement sur GitHub Pages (gratuit, ~10 min)

### Étape 1 — Crée un compte GitHub
Va sur [github.com](https://github.com) et crée un compte gratuit si tu n'en as pas.

### Étape 2 — Crée un repository
1. Clique sur **"New repository"** (bouton vert)
2. Nom : `rugby-programme` (ou ce que tu veux)
3. Coche **"Public"** (obligatoire pour GitHub Pages gratuit)
4. Clique **"Create repository"**

### Étape 3 — Upload les fichiers
1. Dans ton repo, clique **"uploading an existing file"**
2. Glisse-dépose ces 2 fichiers :
   - `index.html`
   - `strava-callback.html`
3. Clique **"Commit changes"**

### Étape 4 — Active GitHub Pages
1. Va dans **Settings** → **Pages** (menu gauche)
2. Source : **"Deploy from a branch"**
3. Branch : **"main"** / **"/ (root)"**
4. Clique **Save**
5. Attends 1–2 minutes → ton URL sera : `https://TON-USERNAME.github.io/rugby-programme`

---

## Configuration Strava

### Étape 5 — Mets à jour ton app Strava
Va sur [strava.com/settings/api](https://www.strava.com/settings/api) et modifie :
- **Website** : `https://TON-USERNAME.github.io/rugby-programme`
- **Authorization Callback Domain** : `TON-USERNAME.github.io`

### Étape 6 — Configure dans l'app
1. Ouvre ton app : `https://TON-USERNAME.github.io/rugby-programme`
2. Clique sur l'onglet **"🏃 Course"**
3. Entre ton **Client ID** et ton **Client Secret** (depuis strava.com/settings/api)
4. Clique **"Sauvegarder & Connecter Strava"**
5. Autorise l'accès sur la page Strava
6. Tu es redirigé automatiquement — tes activités apparaissent ! ✅

---

## Structure des fichiers

```
rugby-programme/
├── index.html           ← Application principale
├── strava-callback.html ← Page de callback OAuth Strava
└── README.md            ← Ce guide
```

---

## Mise à jour du programme

Pour mettre à jour l'app (nouvelles charges, nouveaux exercices) :
1. Modifie `index.html` localement
2. Retourne sur GitHub → ton repo → clique `index.html`
3. Clique l'icône crayon (Edit) → colle le nouveau contenu → Commit

Tes charges sauvegardées en localStorage ne sont pas affectées par les mises à jour.
