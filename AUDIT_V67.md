# Audit NEO TOURNOIVOLLEY V67 (Web + Android)

## Modifié dans ces ZIP (sans risque pour les données)
- Android : trafic HTTP en clair désactivé (aucune URL http:// dans le code, Firebase est en https).
- Android : contenu mixte bloqué dans le WebView.
- Web et Android : suppression de 3 fichiers parasites à la racine du projet web :
  `env.example` (ancienne copie d'App.jsx V34D, 500 Ko), `main.jsx` (copie mal nommée de firebaseConfig.js),
  `shared-tournament.js` (copie mal nommée de vercel.json). Le vrai `.env.example` est conservé.

## À traiter en priorité (non modifié : demande des tests sur Firebase réel)
1. Mots de passe organisateur lisibles par tout le monde : `settings.organizerPassword` est stocké en clair dans
   /tournaments, qui est en lecture publique (`.read: true`). N'importe qui peut lire `tournaments.json`.
2. Mot de passe maître (`MASTER_PASSWORD`, App.jsx ligne 44) écrit en clair dans le code livré au navigateur : il est
   visible par tous et permet de supprimer n'importe quel tournoi. À changer, puis à retirer du client.
3. Règles Firebase : `.write: true` sur chaque tournoi. Toute personne connaissant l'URL de la base peut modifier
   ou supprimer un tournoi. Solution : Firebase Authentication (connexion anonyme pour les arbitres, rôle organisateur
   via custom claims ou Cloud Function) puis règles par rôle, comme prévu dans NOTE_V67_CATALOGUE.txt.
4. WebView Android : `setAllowUniversalAccessFromFileURLs(true)` et `setAllowFileAccessFromFileURLs(true)`.
   Laissés tels quels car la page est chargée en file:// avec un script module Vite ; les retirer sans test casserait
   sans doute l'APK. Remplacement propre : androidx.webkit WebViewAssetLoader (https://appassets.androidplatform.net).
5. `printQrCode` envoie l'URL du tournoi à api.qrserver.com (service tiers, inutilisable hors ligne). Générer le QR
   localement (petite bibliothèque) supprimerait cette dépendance.

## Maintenabilité
- `src/App.jsx` : 10 800 lignes, 190 fonctions, 52 useState dans le même fichier. À découper (parseurs/règles de
  tournoi, accès Firebase, impression, vues Organisateur/Arbitre/Public) pour pouvoir tester la logique.
- `LEGACY_STORAGE_KEYS` : ~150 clés historiques V17 à V44. À réduire aux deux ou trois dernières versions.
- `package.json` : `@babel/parser` et `eslint-scope` figurent dans les dépendances sans être utilisés. Non retirés :
  CREER_APK.BAT utilise `npm ci`, qui échoue si package-lock.json n'est pas régénéré (à faire avec Internet).
- Neuf feuilles CSS successives (v23k à v23y) + styles.css de 6 000 lignes : à fusionner, avec beaucoup de règles
  qui se recouvrent.
- Fichiers PNG en doublon à la racine (home-logo-*.png, organizer-banner-bg.png) : probablement des restes de build.

## Non vérifié
Aucun build ni test n'a pu être lancé ici (pas d'accès réseau pour installer les dépendances). Les changements
ci-dessus sont minimes ; compiler avec CREER_APK.BAT puis tester l'APK avant diffusion.
