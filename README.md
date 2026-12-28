# UGSEL Live Result (Lozère) : résumé pour reprendre le projet

État au 11 décembre 2026. Derniers changements : **préparation du test en ligne** (voir `LANCEMENT.md`), scores des élèves visibles par tous même sans enseignant connecté, appli installable sur téléphone, 1er score envoyé par QR = celui qui compte, cartons jaune et rouge au foot.

## 1. Pour démarrer une nouvelle discussion

1. Joindre **`index.html`** : c'est le logiciel complet, en un seul fichier.
2. Joindre **ce résumé**.
   (Avec Claude Code relié au dépôt GitHub, il suffit de dire « lis le README et on reprend ».)
3. Écrire par exemple : « Voici mon appli UGSEL Live Result et son résumé. Modifie directement le fichier `index.html` et redonne-le-moi. »

Le fichier HTML est la seule source. Il n'y a rien à compiler et aucun autre fichier n'est nécessaire.

## 2. Les fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | **Logiciel principal.** Il fonctionne en ligne avec Firebase, sinon en mode démo sur le téléphone. |
| `LANCEMENT.md` | **Pas à pas pour la mise en ligne** (Firebase + GitHub Pages), liens à donner, scénario de test. |
| `manifest.webmanifest`, `manifest-prof.webmanifest`, `icons/`, `sw.js` | Appli installable sur l'écran d'accueil : version élèves (ouvre `?eleve`) et version enseignants (ouvre `?prof`). Bandeau « Installer » sur téléphone (Android : un bouton ; iPhone : le geste expliqué). `sw.js` : dernière version toujours chargée, copie utilisée seulement hors connexion. |
| `database.rules.json` | Règles de sécurité Firebase, à coller dans la console (Realtime Database → Règles) tel quel : seul le compte `enseignants@ugsel-live-result.firebaseapp.com` peut modifier. |
| `modeles/Modele-Calendrier-UGSEL-vierge.xlsx` | Modèle Excel vierge pour le calendrier d’une nouvelle saison. |
| `modeles/Calendrier-UGSEL-2026-2027.xlsx` | Le calendrier actuel au même format (base pour 2027-2028). |

**Démo :** `index.html` *est* la démo tant que `firebase: null`. Ouvert tel quel dans un navigateur, il fonctionne sur l'appareil seul (code enseignant `1234`). Les anciens fichiers `Demo-…html` ne sont plus utiles. La version en ligne ci-dessous est mise à jour à chaque modification.

Version démo en ligne (artefact Claude, privé) : https://claude.ai/artifact/WFkBBjZ7zx7XsyxhiwRAK1

Tableau des abréviations des établissements : https://claude.ai/artifact/37npbY6w21JaE1QdbPVGhU

## 3. Mise en ligne (Firebase)

- **Configuration Firebase :** dans `index.html`, la ligne `firebase: null` du bloc `CONFIG` doit recevoir l'objet `firebaseConfig` de la console Firebase. Tant qu'elle reste à `null`, l'appli tourne en **mode démo** : les données restent sur le téléphone, sans partage.
- **Règles de sécurité :** fichier `database.rules.json` (copie dans l'en-tête de `index.html`). **Elles ont changé le 11/12/2026, il faut les recoller** dans la console Firebase. Changements :
  - prénom obligatoire pour envoyer un score (`n`, 1 à 30 caractères) ;
  - **le 1er score envoyé pour un match ne peut plus être remplacé** par un autre prénom (seul son auteur peut le renvoyer, l'enseignant peut tout corriger) ;
  - un élève ne peut plus effacer un score envoyé ;
  - nouveau nœud `pub` : copie publique des scores envoyés, acceptée seulement si elle est identique au score déposé avec le bon jeton.
- Règles testées sur l'émulateur Firebase (16 cas : envois, refus, lectures, droits enseignant).
- **Adresse prévue :** https://fteissedre48-cpu.github.io/ugsel-live-result/ (élèves `?eleve`, enseignants `?prof`).
- **Vue élève :** il suffit d'ajouter `?eleve` à l'adresse.

## 4. Fonctions principales

### Général
- Calendrier des journées. Une journée reportée affiche **« report »**.
- Mode clair ou sombre.
- Les enseignants sont repérés par un code et les élèves ont une vue en lecture.
- **Nom de l'enseignant :** il est demandé une seule fois par téléphone. Chaque résultat est ensuite signé (✍️ nom, ✏️ corrigé par).
- **« 📋 Qui a saisi quoi ? »** sur la page du jour : récapitulatif par personne, corrections comprises.

### ❓ Guide d'utilisation
- Bouton ❓ en haut : guide en images (`aide/guide-1..3.webp`). Familles/élèves : 1 image ; enseignants : 3 (familles, enseignants, jour J). Toucher une image l'ouvre en grand.

### Comptes enseignants (un code personnel) — nouveau
- **Inscription par l'enseignant lui-même** : 🔒 Enseignant › « Première connexion » › prénom, nom, **code commun à 4 chiffres** (donné de vive voix, jamais écrit dans le dépôt public), puis **code personnel à 4 chiffres** choisi deux fois (1234, 0000… refusés). Le tout premier inscrit est administrateur.
- **Connexion** : nom dans la liste + code. **Code oublié** : même chemin (nom prérempli, code commun, nouveau code) ; l'ancien compte est remplacé.
- Firebase exige 6 caractères : le compte commun a pour mot de passe « code commun + -ugsel » (l'appli accepte aussi l'ancien mot de passe tant qu'il n'est pas changé), les codes personnels sont complétés de même en coulisse.
- **👥 Gérer les enseignants** (administrateurs seulement : le premier inscrit, puis ceux qu'il désigne) : liste des inscrits avec **dernière utilisation**, nombre d'ouvertures et de saisies signées, comptes actifs sur 30 jours ; retirer un compte, donner ou retirer les droits d'admin. Ces informations (nœud `seen/`) ne sont lisibles que par les administrateurs.
- Le **compte commun** n'est plus administrateur : il sert à s'inscrire et à changer le mot de passe commun, pas à gérer les comptes (impossible de se donner des droits avec le seul code commun).
- **Signature** : saisies et corrections portent automatiquement le nom du compte connecté, affiché en petit sous le match pour tous (« Validé par Prénom Nom », élève ou enseignant ; « corrigé par… », « supprimé par… », équipe « retirée par… », journée « clôturée par… »).
- **Opérations délicates** (supprimer un match, retirer une équipe, rouvrir/corriger une journée clôturée, revenir au paramétrage…) : l'enseignant connecté retape **son propre code** (vérifié par Firebase). L'ancien code d'action unique est supprimé.
- **Changer le mot de passe commun** : connexion « Mot de passe commun (gestion) » › ✅ › 🔑 Changer le mot de passe commun.
- **📜 Journal** (jour › « Qui a saisi quoi ? ») : scores, corrections, suppressions, clôtures, avec le nom vérifié par Firebase et l'heure du serveur. Impossible d'écrire au nom d'un autre ou de modifier une ligne.
- « Mot de passe commun (gestion) » : connexion directe avec le code commun, signée « Compte commun ».
- Choix assumés (décembre 2026) : codes à 4 chiffres et inscription libre avec le code commun, sur la confiance.

### Établissements
- Les noms sont affichés en gras, en bleu, avec 🏫, sur trois écrans : le nombre d'équipes, le récapitulatif et les inscriptions individuelles.
- Abréviations validées : Collège SC St Chély, Collège SP Mende, Collège ND Marvejols, Collège SPSP Langogne, Collège Ste M Meyrueis, Lycée SC St Chély, Lycée ND Mende, Lycée SPSP Langogne, Lycée Saint-Jo Marvejols, Lycée TN Marvejols.
- La ville s'affiche en plus petit sur une 2e ligne, si bien qu'un nom ne prend jamais 3 lignes.

### Sports collectifs et poules
- Poules, phase finale et classement final.
- **Saisie des résultats par QR code** (bouton « Saisie résultats » à côté de « +10 min ») :
  1. On choisit la poule.
  2. Le QR code s'affiche, avec un bouton « ‹ Retour aux poules ».
  3. L'élève ou l'accompagnateur **doit donner son prénom** avant d'envoyer.
  4. Plusieurs téléphones peuvent saisir en même temps. Les autres voient « ⏳ Envoyé par Léa » ou « ✔ Validé ».
  5. **Le premier score envoyé compte.** Les envois suivants d'un autre élève sont refusés (« 🔒 Léa a déjà envoyé 3–1 : c'est ce score qui compte. Erreur ? Préviens l'enseignant. »). Le score est noté avec le prénom de l'élève.
- **Les scores envoyés sont validés automatiquement, pour tous les sports (décision du 11/12/2026),** et apparaissent tout de suite dans le direct, sans attendre l'enseignant.
- À chaque envoi, l'enseignant voit l'alerte « ⚠️ Vérifiez les résultats de la Poule A envoyés par … », avec deux boutons : OK et Corriger. Elle ne bloque rien : elle sert à revenir sur un score si besoin.
- **Même sans enseignant connecté**, le score envoyé s'affiche tout de suite chez tout le monde (direct, classements), marqué « 📲 Saisi par Léa ». Dès qu'un téléphone enseignant s'ouvre, il reprend ces scores et affiche l'alerte.

### Natation
- Deux nageurs ne peuvent pas avoir la même place. Si on saisit une place déjà prise, les deux places sont échangées.
- Si deux chronos sont identiques, l'appli prévient qu'il faut départager.

### Fiches statistiques (handball, basket, volley, futsal, football)
- Actions positives à gauche, négatives à droite.
- L'indice vaut les actions positives moins les actions négatives.
- **Basket :** rebond offensif et rebond défensif sont séparés.
- **Football :** carton jaune et carton rouge (séparés).
- **Futsal :**
  - les fautes d'équipe sont comptées par mi-temps ;
  - le seuil avant penalty se règle de 1 à 15 (5 par défaut) ;
  - une alerte prévient à la faute qui précède le penalty.
- **Confidentialité (noms d'élèves) :** les fiches ne sont visibles que par les enseignants (règles Firebase).
  - L'élève qui a flashé le QR code d'un match voit seulement l'écran de saisie de ce match : pas d'onglet « Bilan », pas d'export.
  - À la clôture (d'une compétition ou de la journée), les QR codes de stats sont désactivés automatiquement. Les fiches restent consultables par les enseignants.

### Saisie du score
- **Enseignant** : sur chaque match à jouer, un petit repère bleu **« ✏️ saisir le score »** sur la ligne du haut, entre « Poule A » et « Terrain 1 » (même repère côté élèves sur la page du QR code).
- **Glisser-déposer (poignée ⠿)** : après le dépôt, on voit les lignes glisser vers leur nouvelle place en 0,7 s. Le match déplacé est surligné en orange, l'autre ligne part dans l'autre sens. Même animation pour « ↶ Annuler ».
- **Élèves** : le bouton s'appelle **« Saisie score par les élèves »** (fenêtre et QR code renommés pareil).
- **Plein écran** (bouton « ⛶ Saisie en plein écran » dans la fenêtre d'un match, et « ⛶ Compter les points en plein écran » côté élève) :
  - deux grandes moitiés bleue / orange : **toucher = +1**, glisser vers le bas ou bouton **−1** = un point de moins, vibration ;
  - le score part en direct à chaque point (enseignant) ;
  - **glisser la flèche verte** jusqu'au bout pour terminer le match (élève : pour envoyer le score) ;
  - « ‹ Quitter » ou le bouton retour du téléphone pour sortir.
- **Page élève du QR code** (même présentation que la liste « Direct / Programme » de l'enseignant) : tout en haut **« Ton prénom »**, puis la **liste des matchs de la poule** (heure, terrain, équipes, score validé ou heure prévue), le prochain match surligné en jaune. Les **+ / −** n'apparaissent qu'en **touchant un match** : « 📤 Envoyer le score » ou « ⛶ Compter les points en direct ». Un match envoyé par un autre élève est verrouillé 🔒.

### Calendrier des saisons (import Excel) — nouveau
- Page d'accueil (enseignant), en bas : **« 📅 Calendriers des saisons · importer 2027-2028… »**.
- **Modèle vierge** : `Modele-Calendrier-UGSEL-vierge.xlsx` (aussi téléchargeable dans l'appli). Feuille « Calendrier » à remplir, feuille « Aide » avec les explications, les codes de catégories et des exemples. Listes déroulantes pour Niveau, Type et Sport.
- **Une ligne = une activité** : Date (jj/mm/aaaa) · Niveau (C, L, CL) · Type · Sport · Intitulé · Catégories (BF, MF…) · Lieu · Remarque.
  - Vacances / férié : Type « Sans activité », raison dans « Intitulé ».
  - Remarque sous la date : Type « Info du jour ».
  - Date vide = même date que la ligne du dessus.
- Pour partir de l'année en cours : `Calendrier-UGSEL-2026-2027.xlsx` (ou bouton « ⬇ Excel » dans l'appli), changer les dates, réimporter.
- À l'import : **aperçu** avant d'enregistrer, lignes refusées (date illisible, hors saison) et points à vérifier (sport ou catégorie inconnus).
- La saison est reconnue toute seule (1er août → 31 juillet). Une saison importée **remplace** celle de la même période ; on peut la retirer (code enseignant).
- Le calendrier importé est **partagé** avec tous les téléphones (enseignants et élèves). Aucune règle Firebase à changer pour ça.
- L'appli bascule seule sur la nouvelle saison : le pied de page indique « Calendrier UGSEL Lozère 2027-2028 · importé le … par … ».

### Réseaux sociaux (après la clôture) — nouveau
- À la clôture d'une rencontre ou d'une journée, l'appli propose **« 📸 Préparer »**. Le bouton **« 📸 Réseaux sociaux »** reste ensuite dans le bandeau « Clôturée » (enseignants).
- **Rencontre à matchs** : 3 images (podium, classement final ou classement des poules, tous les matchs). **Natation, athlé, cross** : podiums des épreuves et classement des établissements.
- **Journée** : une image « Résultats du jour » avec le vainqueur de chaque activité.
- Format 1080 × 1350 (Instagram, Facebook), logo UGSEL, « ● Live Result ». Texte proposé (modifiable) avec podium, nombre de matchs et de buts, remerciements, lien vers les résultats et hashtags.
- **« 📤 Partager »** ouvre le menu du téléphone (Instagram, Facebook, WhatsApp…) ; le texte est copié pour le coller sous la publication. Sinon : « ⬇ Télécharger les images » et « 📋 Copier le texte ».
- Noms d'élèves abrégés (« Léa D. »). Rappel affiché : vérifier l'accord des familles.

### Diffusion sur vidéoprojecteur ou TV (bouton 📽, enseignant uniquement)
- **Branchement :** ordinateur portable en HDMI (le plus fiable), télé connectée (navigateur), ou téléphone compatible sortie vidéo USB-C (iPhone 15+, Galaxy S, Pixel 8+ ; pas les Redmi / Galaxy A), tenu en paysage.
- **Choix des écrans :**
  - en direct ;
  - poules ;
  - phase finale ;
  - classement final ;
  - tous les résultats du jour, tous sports.
- **Défilement :** soit les écrans défilent, soit on reste sur un écran fixe. Chaque écran dure de 3 à 20 s (6 s par défaut).
- **Bandeau :** l'activité, la catégorie et le lieu sont écrits en gros.
- **Écrans vides :** ils sont sautés.
- **Lisibilité :** le texte n'est jamais affiché trop petit. Si tout ne tient pas, l'écran passe en plusieurs pages (« page 2/4 ») qui tournent toutes seules.
- **Limite :** un tableau de poule, le tableau final ou le classement ne peut pas être coupé en deux.
- **Commandes :** ◀ ⏸ ▶. Au clavier, les flèches, la barre d'espace et Échap.

## 5. Décisions prises (11/12/2026)

1. Validation automatique des scores envoyés par QR : **tous les sports**, premier envoi retenu.
2. Statistiques : foot → cartons jaune et rouge ajoutés. Volley et basket : **rien de plus**.

## 6. Idées d'amélioration proposées

- Un bandeau défilant en bas de l'écran géant avec les derniers résultats de tous les sports.
- Un écran « Prochains matchs » avec le terrain et l'heure, pour appeler les équipes.

## 7. Conseils pour la suite

- Tester d'abord avec la version démo en ligne, ou en ouvrant `index.html` directement dans le navigateur (sans Internet).
- Après chaque modification, vérifier les deux vues, enseignant et élève (`?eleve`), en mode clair et en mode sombre.
- Si des règles Firebase changent, les recoller en ligne : sinon les envois des élèves sont refusés.
