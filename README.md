# TIMELIFE

Application personnelle de gestion du temps et des responsabilités, organisée par domaines de vie.

C'est une **PWA** (application web installable). Pas besoin de l'App Store ni de Google Play : tu l'ouvres dans le navigateur de ton téléphone, puis tu l'ajoutes à l'écran d'accueil. Elle s'ouvre ensuite comme une vraie app.

---

## Mettre l'app en ligne (sans rien installer sur ton ordinateur)

### Étape 1 — Créer un compte GitHub
1. Va sur https://github.com → "Sign up". C'est gratuit.

### Étape 2 — Déposer le projet
1. Sur GitHub, clique sur le "+" en haut à droite → "New repository".
2. Donne-lui un nom : `timelife`. Laisse en "Public". Clique "Create repository".
3. Sur la page qui s'ouvre, clique "uploading an existing file".
4. **Décompresse le fichier `timelife.zip`** que tu as téléchargé, ouvre le dossier `timelife`,
   sélectionne **tout ce qui est à l'intérieur** (les fichiers ET les dossiers `src` et `public`)
   et glisse-les dans la zone d'upload de GitHub.
5. Clique "Commit changes".

### Étape 3 — Connecter Vercel (l'hébergeur gratuit)
1. Va sur https://vercel.com → "Sign Up" → choisis "Continue with GitHub".
2. Clique "Add New… → Project".
3. Sélectionne ton dépôt `timelife` → "Import".
4. Ne touche à rien (Vercel détecte Vite automatiquement) → clique "Deploy".
5. Attends ~1 minute. Vercel te donne une adresse du type `https://timelife-xxxx.vercel.app`.

### Étape 4 — Installer sur ton téléphone
Ouvre cette adresse dans le navigateur de ton téléphone, puis :

- **Android (Chrome)** : menu "⋮" → "Ajouter à l'écran d'accueil" (ou une bannière "Installer" apparaît).
- **iPhone (Safari)** : bouton Partager (carré avec flèche) → "Sur l'écran d'accueil".

L'icône TIMELIFE apparaît. Tu peux maintenant l'ouvrir comme une vraie app.

---

## Bon à savoir
- Tes données sont enregistrées **sur l'appareil**. Elles restent d'une session à l'autre,
  mais ne se synchronisent pas entre plusieurs téléphones (ça viendra avec la version compte utilisateur).
- Les rappels sont visuels dans l'app. Les vraies notifications "qui sonnent" arriveront avec la version native.
- Pour modifier l'app plus tard : change les fichiers sur GitHub, Vercel redéploie tout seul.

## Pour les curieux (lancer en local)
Si tu installes Node.js (https://nodejs.org) :
```
npm install
npm run dev      # tester sur ton ordinateur
npm run build    # construire la version finale
```
