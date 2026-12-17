# CostPâtiss – PWA partagée via GitHub

## Principe
- **Dépôt 1 – l'application** (public, gratuit) : `index.html`, `sw.js`, `manifest.webmanifest` et les icônes. Hébergé par GitHub Pages. Il ne contient **aucune donnée**.
- **Dépôt 2 – les données** (**privé**) : un seul fichier CSV (`data/base-couts-patisserie.csv`). Chaque enregistrement de l'appli = un commit → historique complet et retour en arrière possible.
- Chaque appareil (tablette, PC) se connecte une fois avec un **token GitHub** limité au dépôt de données.

## Mise en place (≈ 15 min, une seule fois)

### 1. Créer les deux dépôts (compte GitHub gratuit)
1. `costpatiss` → **Public** → y déposer les 7 fichiers de ce dossier (Add file → Upload files).
2. `costpatiss-data` → **Private** → cocher « Add a README » (le dépôt ne doit pas être vide).

### 2. Activer GitHub Pages sur `costpatiss`
Settings → Pages → *Deploy from a branch* → branche `main`, dossier `/ (root)` → Save.
L'adresse sera `https://<compte>.github.io/costpatiss/` (1 à 2 minutes).

### 3. Créer le token (le « mot de passe » de l'appli)
GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token :
- **Expiration** : choisir une date (noter le renouvellement dans un agenda).
- **Repository access** : *Only select repositories* → `costpatiss-data` uniquement.
- **Permissions → Repository → Contents** : *Read and write* (pour un appareil en consultation seule : *Read-only*).
- Copier le token (`github_pat_…`) : il ne s'affiche qu'une fois.

### 4. Première connexion
Ouvrir l'adresse de l'appli → renseigner compte, dépôt `costpatiss-data`, fichier, token, prénom → **Se connecter**.
La base n'existe pas encore : cliquer **Importer un fichier CSV** (votre `base-test.csv`) ou **Créer une base vide**.

> Astuce : dans `index.html`, ligne `const DEF={owner:'',repo:'',…}`, renseigner votre compte et le nom du dépôt de données : les champs seront pré-remplis sur chaque appareil (il ne restera que le token à coller).

### 5. Installer
- **PC (Chrome / Edge)** : icône d'installation dans la barre d'adresse (ou Paramètres → Paramètres → Installer).
- **iPad (Safari)** : Partager → *Sur l'écran d'accueil*.
- **Tablette Android (Chrome)** : menu ⋮ → *Installer l'application*.

## Fonctionnement
- Synchronisation automatique toutes les 30 s et au retour sur l'appli ; bouton « Synchroniser maintenant » dans Paramètres.
- Avant chaque enregistrement, l'appli relit la base, applique la modification puis réécrit ; en cas de modification simultanée par quelqu'un d'autre, elle recommence automatiquement.
- **Hors ligne** : l'appli s'ouvre et affiche la dernière version synchronisée en **consultation seule** ; les modifications sont bloquées (pour éviter des conflits).
- Retour en arrière : dépôt `costpatiss-data` → fichier → *History* → ouvrir une ancienne version → copier/rétablir. Export / import CSV toujours disponibles.

## Sécurité – à retenir
- Le token est stocké dans le navigateur de l'appareil. Quiconque l'a peut modifier la base. **Appareil perdu ou départ d'un collègue → révoquer le token** (GitHub → Fine-grained tokens → Delete) et en créer un nouveau.
- Pas de données dans le dépôt public ; le dépôt de données reste privé.
- Si `github.com` / `api.github.com` sont bloqués par le réseau du magasin, l'appli ne pourra pas se synchroniser : **à tester depuis le Wi-Fi du magasin avant de déployer** (et au besoin demander l'ouverture de ces deux domaines à l'IT).

## Mise à jour de l'appli
Remplacer `index.html` dans le dépôt `costpatiss` (et incrémenter `V` dans `sw.js` si besoin de forcer le renouvellement du cache). Les appareils reprennent la nouvelle version à la prochaine ouverture en ligne.
