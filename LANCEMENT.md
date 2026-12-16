# Lancer le test en ligne : pas à pas

Durée : 20 à 30 minutes, sur un ordinateur. Tout est gratuit (Firebase, offre « Spark », et GitHub Pages).

Il faut deux choses :
- **Firebase** : la base de données partagée entre tous les téléphones ;
- **GitHub Pages** : l'adresse web de l'appli, celle que tu donnes aux élèves et aux enseignants.

---

## Étape 1 · Créer la base Firebase (15 min)

> **État au 11/12/2026 :** projet `ugsel-live-result` créé, configuration déjà dans `index.html`, compte enseignants : `enseignants@ugsel-live-result.firebaseapp.com`.
> **Reste à vérifier :** ce compte existe bien dans Authentication → Utilisateurs, l'inscription est activée (point 5, pour les comptes personnels), et **les règles de `database.rules.json` sont collées** (point 6, copier-coller tel quel).
> GitHub Pages : **actif**, chaque envoi sur `main` est publié automatiquement.

1. Va sur https://console.firebase.google.com et connecte-toi avec un compte Google, de préférence celui de l'UGSEL plutôt qu'un compte perso.
2. **Créer un projet** : nom `ugsel-lozere` (par exemple). Google Analytics : **non**.
3. Menu de gauche → **Créer** (Build) → **Realtime Database** → **Créer une base de données**.
   - Emplacement : **Belgique (europe-west1)**.
   - Mode : **verrouillé** (on colle les vraies règles à l'étape 6).
4. Menu de gauche → **Authentication** → **Commencer** → **E-mail/Mot de passe** → activer (seulement la 1re ligne) → Enregistrer.
5. Toujours dans Authentication :
   - onglet **Utilisateurs** → **Ajouter un utilisateur** : l'adresse **`enseignants@ugsel-live-result.firebaseapp.com`** (exactement celle-ci : elle est dans l'appli et dans les règles ; elle n'a pas besoin d'exister vraiment) et un **mot de passe**. C'est ce mot de passe que les enseignants taperont dans l'appli. Note-le, mais **ne me l'envoie pas** ;
   - onglet **Paramètres** → **Actions des utilisateurs** → **« Activer la création (inscription) » doit rester cochée** (nécessaire pour créer les comptes personnels depuis l'appli, voir étape 5 ; sans danger avec les règles actuelles).
6. **Règles** : Realtime Database → onglet **Règles** → tout effacer, coller le contenu de `database.rules.json` → **Publier**.
   Le fichier est **prêt à coller tel quel** : il autorise le compte commun `enseignants@ugsel-live-result.firebaseapp.com` et les comptes personnels listés dans l'appli. Lien direct pour copier : https://raw.githubusercontent.com/fteissedre48-cpu/ugsel-live-result/main/database.rules.json
7. Roue dentée (en haut à gauche) → **Paramètres du projet** → en bas **Vos applications** → icône **`</>`** (Web) → surnom `ugsel-live` → **Enregistrer l'appli** (sans Firebase Hosting).
   Firebase affiche un bloc `const firebaseConfig = { apiKey: …, authDomain: …, databaseURL: …, … };`.
   ⚠️ Vérifie que la ligne **`databaseURL`** est présente. Si elle manque, recopie l'adresse affichée en haut de l'onglet Realtime Database (`https://….europe-west1.firebasedatabase.app`).

**À m'envoyer dans la discussion :**
- le bloc `firebaseConfig` (ce n'est pas un secret : il est fait pour être dans une page web, ce sont les règles qui protègent la base) ;
- l'adresse e-mail du compte enseignants ;

Je les mets dans `index.html` et je te prépare les règles prêtes à coller.

## Étape 2 · Mettre l'appli en ligne avec GitHub Pages (5 min)

1. Sur GitHub, dépôt `ugsel-live-result` → **Settings** → **Pages**.
2. **Source** : *Deploy from a branch*. **Branch** : `main`, dossier `/ (root)` → **Save**.
3. Après 1 à 2 minutes, l'adresse s'affiche : **https://fteissedre48-cpu.github.io/ugsel-live-result/**

Chaque modification envoyée sur `main` est en ligne 1 à 2 minutes plus tard. Il n'y a rien d'autre à faire.

## Étape 3 · Les liens à donner

| Pour qui | Lien |
|---|---|
| **Élèves, parents, spectateurs** | https://fteissedre48-cpu.github.io/ugsel-live-result/?eleve |
| **Enseignants** | https://fteissedre48-cpu.github.io/ugsel-live-result/?prof |

- Les QR codes de ces deux liens sont dans l'appli : onglet **📱 QR** en bas (enseignant), prêts à imprimer.
- **Installer l'appli sur le téléphone** (icône sur l'écran d'accueil, plein écran) :
  - Android / Chrome : menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil ») ;
  - iPhone / Safari : bouton Partager → **Sur l'écran d'accueil**.
- L'enseignant tape le mot de passe une seule fois par téléphone.

## Étape 4 · Scénario de test (3 téléphones, 20 min)

Avec un téléphone **prof**, un téléphone **élève 1** et un téléphone **élève 2** :

1. **Prof** : se connecter, créer une rencontre de sport collectif **aujourd'hui**, avec 2 poules de 3 équipes.
2. **Élève 1** (lien `?eleve`) : la rencontre apparaît en moins de 30 s.
3. **Prof** : saisir un score à la main → il s'affiche chez l'élève 1.
4. **Prof** : bouton « Saisie score par les élèves » → Poule A → QR code.
5. **Élèves 1 et 2** : flasher le QR code. Chacun donne son prénom.
6. **Élève 1** : envoyer un score. **Élève 2** : essayer d'envoyer un autre score pour le même match → refusé (« déjà envoyé… »).
7. **Prof** : l'alerte « ⚠️ Vérifiez les résultats… » apparaît. Toucher **Corriger** → changer le score → vérifier « ✏️ corrigé par ».
8. **Sans prof** : verrouiller le téléphone prof. Un élève envoie un score → le score apparaît quand même dans le direct sur l'autre téléphone élève (moins de 30 s).
9. **Prof** : rallumer → l'alerte des scores reçus apparaît.
10. Fiche statistiques foot : vérifier carton jaune / carton rouge.
11. Écran géant (📽) : depuis un ordinateur en HDMI ou une télé connectée (la plupart des téléphones, dont les Redmi, ne sortent pas l’image en USB-C).

Note ce qui coince (capture d'écran si possible) et on corrige.

## Étape 5 · Comptes personnels des enseignants (code à 4 chiffres)

Chaque enseignant se connecte avec **son nom + son code à 4 chiffres**. Ses saisies et corrections sont signées à son nom, et le **📜 Journal** (jour › « Qui a saisi quoi ? ») garde qui a fait quoi, à quelle heure, sans possibilité de tricher.

1. **Firebase, une seule fois :**
   - Authentication → **Paramètres** → **Actions des utilisateurs** → **cocher « Activer la création (inscription) »** → Enregistrer. (Sans danger : un compte qui n'est pas dans la liste des enseignants n'a aucun droit.)
   - Realtime Database → **Règles** → tout effacer, coller le nouveau `database.rules.json` → **Publier**.
2. **Dans l'appli** : se connecter avec le **mot de passe commun** (dernière ligne de la liste) → bouton **✅ Enseignant** en haut → **👥 Gérer les enseignants**.
   - Ajoute-toi en premier, puis **« Rendre admin »** sur ta ligne.
   - Ajoute chaque collègue (son nom suffit).
3. **Chaque collègue** : touche son nom dans la liste → « Se connecter » → choisit **son code à 4 chiffres** (deux fois). Ensuite : nom + code. (On fait confiance : chacun ne touche que son propre nom.)
4. **Code oublié** : 👥 → « 🔁 Nouveau code » sur sa ligne → il choisira un nouveau code à sa prochaine connexion.
5. **Fin de transition** : quand tout le monde a son compte, dis-le à Claude : il retire le mot de passe commun des règles.

> Les noms des enseignants sont dans la base (lisibles par l'appli pour la liste de connexion), jamais dans le code sur GitHub. Les anciens comptes retirés restent dans Authentication → Utilisateurs sans aucun droit ; on peut les supprimer à la main.

## Bon à savoir

- **Vie privée** : la base est lisible par quiconque connaît son adresse. Les noms d'élèves sont affichés abrégés (« Léa D. »). Pour le test, utilise des prénoms ou des noms d'équipes.
- **Limite gratuite** : 100 connexions permanentes. Seuls les enseignants en ouvrent une ; les élèves relisent toutes les ~25 s sans connexion permanente. C'est largement suffisant.
- **Le dépôt GitHub est public** : le code est visible de tous. C'est normal pour GitHub Pages gratuit et sans risque, car la sécurité repose sur les règles Firebase et le mot de passe.
- **Pour tout remettre à zéro après le test** : Realtime Database → onglet Données → supprimer `comps`, `pres`, `pub`, `pkeys`.
