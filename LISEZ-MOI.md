# Fermes – Livraisons : construire l'APK

Application Android autonome : tous les fichiers sont dans l'APK, rien à héberger.
Les cartes (fond OpenStreetMap) et les itinéraires demandent Internet ; la liste des fermes fonctionne sans connexion.

## Méthode A – Sans rien installer (GitHub, gratuit)
1. Créez un compte sur github.com, puis **New repository** (nom : `fermes`, public ou privé).
2. Sur la page du dépôt : **uploading an existing file**, puis glissez **tout le contenu** de ce dossier (y compris le dossier `.github`, `www`, `assets`, `package.json`, `capacitor.config.json`). Validez avec **Commit changes**.
3. Onglet **Actions** → **Construire l'APK** → **Run workflow**. Attendez 5 à 10 minutes (coche verte).
4. Ouvrez l'exécution terminée, en bas **Artifacts** → `fermes-apk` : téléchargez, décompressez, vous obtenez `app-debug.apk`.
5. Envoyez `app-debug.apk` au téléphone ou à la tablette (WhatsApp, câble USB, Drive), ouvrez-le et autorisez « Installer des applications de sources inconnues ».

Si l'étape 3 affiche une croix rouge, ouvrez l'étape en erreur, copiez le message et envoyez-le-moi.

## Méthode B – Avec Android Studio (sur ordinateur)
Prérequis : Node.js 20, Java 17, Android Studio.
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Puis dans Android Studio : **Build → Build APK(s)**. Avant, ajoutez dans `android/app/src/main/AndroidManifest.xml` (avant `</manifest>`) :
```
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

## Utilisation
- **Livreur** : liste triée par distance, recherche, carte, fiche, boutons Google Maps / Waze / appli de cartes, appel.
- **Admin** : ⋮ → Mode admin (code `1234`, à changer dans `www/index.html`, ligne `CODE_ADMIN`). Ajout, modification, suppression, position GPS (« Ma position », toucher la carte ou coller un lien Google Maps).
- **Mettre à jour les livreurs** : admin → « Partager la liste » (WhatsApp…). Le livreur ouvre le fichier reçu avec ⋮ → « Importer une liste ». Pas besoin de réinstaller l'APK.
- **Changer la liste d'origine** : modifiez `www/fermes.json` et reconstruisez l'APK.

## Notes
- L'APK est signé en mode « debug » : parfait pour une installation directe, pas pour le Play Store.
- Nom de l'application : `Fermes`, identifiant `ma.fermes.livraisons` (dans `capacitor.config.json`).
