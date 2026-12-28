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

> **Mise à jour du 28/12/2026 :** recoller `database.rules.json` dans Realtime Database → Règles → Publier (suivi des connexions, compte commun sans droits d'administration).

## Étape 5 · Comptes personnels des enseignants (code à 4 chiffres)

**Principe :** chaque enseignant s'inscrit lui-même avec son prénom, son nom et le **mot de passe commun à 4 chiffres** (communiqué de vive voix, jamais écrit ici : ce dépôt est public), puis choisit **son code à 4 chiffres** (deux fois). Ensuite il se connecte avec son nom + son code. **Les opérations délicates** (supprimer un match, retirer une équipe, rouvrir ou corriger une journée clôturée…) lui redemandent **son** code. Tout est signé en petit sous l'élément (« supprimé par… », « retirée par… », « Validé par… », « corrigé par… ») et le **📜 Journal** (jour › « Qui a saisi quoi ? ») garde qui a fait quoi, à quelle heure.

**Une seule fois (5 minutes) :**
1. Console Firebase → Authentication → **Paramètres** → **Actions des utilisateurs** → **cocher « Activer la création (inscription) »** → Enregistrer. (Sans danger : un compte absent de la liste des enseignants n'a aucun droit.)
2. Console Firebase → Realtime Database → **Règles** → tout effacer, coller `database.rules.json` → **Publier**.
3. Dans l'appli (?prof) : 🔒 Enseignant › « Mot de passe commun (gestion) » › **l'ancien** mot de passe commun › ✅ › **🔑 Changer le mot de passe commun** › le nouveau code à 4 chiffres, deux fois. Se déconnecter.

**Dans l'appli :**
- **Toi en premier** : 🔒 Enseignant › « Première connexion : je m'inscris » › prénom, nom, code commun, puis ton code. **Le tout premier inscrit devient administrateur** (✅ › 👥 Gérer les enseignants : qui utilise l'appli et quand, retirer un compte, donner les droits d'admin). Seuls les administrateurs voient cet écran.
- **Chaque collègue** fait pareil. Rien à préparer.
- **Code oublié** : 🔒 Enseignant › choisir son nom › « 🔑 Code oublié » › code commun › nouveau code.

> On fait confiance : avec le code commun, quelqu'un pourrait s'inscrire sous un autre nom ou refaire le code d'un collègue. L'administrateur voit la liste et peut retirer un compte. Les noms sont dans la base, jamais dans le code sur GitHub.

## Bon à savoir

- **Vie privée** : la base est lisible par quiconque connaît son adresse. Les noms d'élèves sont affichés abrégés (« Léa D. »). Pour le test, utilise des prénoms ou des noms d'équipes.
- **Limite gratuite** : 100 connexions permanentes. Seuls les enseignants en ouvrent une ; les élèves relisent toutes les ~25 s sans connexion permanente. C'est largement suffisant.
- **Le dépôt GitHub est public** : le code est visible de tous. C'est normal pour GitHub Pages gratuit et sans risque, car la sécurité repose sur les règles Firebase et le mot de passe.
- **Pour tout remettre à zéro après le test** : Realtime Database → onglet Données → supprimer `comps`, `pres`, `pub`, `pkeys`.
