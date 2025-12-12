# 👤 Guide de démarrage utilisateur

Outil de gestion et de génération d’examens GIFT – Projet GL02 A25

## 📜 Introduction

Cet outil en ligne de commande permet aux enseignants de rechercher, visualiser et sélectionner des questions issues d’une base certifiée, puis de créer des examens au format GIFT, générer une vCard, simuler une passation et analyser des profils d’examens.


## 🔧 1. Installation


Ouvrez un terminal dans le dossier du projet et installez les dépendances (s'il y en a) :

```powershell
npm install
```

**Lancer le logiciel**

Dans le terminal, exécutez :

```powershell
node menu.js
```

ou :

```powershell
npm start
```


## 🔑 2. Connexion

Au lancement, une page de connexion s’affiche.

Professeur :

```
Identifiant : pierre
Mot de passe : 1234
```

Étudiant :

```
Identifiant : jean
Mot de passe : 2345
```

## 💻 3. Menu principal

Une fois connecté, un menu interactif apparaît. Naviguez en entrant le numéro correspondant à l’action souhaitée.

Fonctions disponibles :

1.	Rechercher et afficher des questions
2.	Créer un examen (GIFT)
3.	Générer un fichier vCard
4.	Vérifier la qualité d’un examen
5.	Visualiser le profil d’un examen (HTML)
6.	Simuler la passation d’un examen
7.	Comparer un profil d’examen
8.	Afficher l’aide
9.	Gérer les informations personnelles
10.	Retourner au login


## 🤖 4. Utilisation des principales fonctions

### ❓ 4.1 Rechercher des questions

Cette fonction permet de filtrer les questions par :

- Mot-clé
- Type (QCM, Vrai/Faux, réponse courte, etc.)
- Identifiant (structure Unité → Page → Numéro dans la page)

La recherche affiche une liste organisée permettant d’accéder rapidement à la question souhaitée.

### 👁️ 4.2 Visualiser une question

Après sélection, le logiciel affiche :

- Le texte complet de la question
- Toutes les propositions de réponse
- Le format exact conforme GIFT

### ✍️ 4.3 Sélectionner des questions pour un examen

Une zone temporaire vous permet d’ajouter des questions au fur et à mesure.

L’outil vérifie que :

- Aucun doublon n’est ajouté
- Le nombre final de questions est entre 15 et 20

### 🖌️ 4.4 Générer un examen au format GIFT

Une fois la sélection terminée, exportez l’examen :

- Création d’un fichier .gift
- Format strictement conforme aux spécifications ABNF du projet

Le fichier peut ensuite être importé dans Moodle ou dans n’importe quel outil compatible GIFT.

### 🪪 4.5 Générer un fichier vCard

Permet de produire un fichier .vcf contenant les informations de contact du professeur.
Export conforme à la norme RFC 6350/6868.

### 🔍 4.6 Vérifier un examen

L’outil vérifie automatiquement :

- L’absence de doublons
- L’intégrité du format
- Le respect des 15–20 questions

Affiche ensuite un message clair indiquant la validité ou les erreurs.

### 📊 4.7 Visualiser le profil d’un examen

Le logiciel génère un fichier HTML présentant un histogramme de :

- La répartition des types de questions
- Les proportions par catégorie

### 📝 4.8 Simuler une passation

Pour les étudiants ou les enseignants :

- Les questions sont posées une par une
- L’utilisateur entre ses réponses
- Un bilan final affiche
- Le score
- Les bonnes et mauvaises réponses

### 📈 4.9 Comparer un profil d’examen à la banque nationale

Comparer la distribution des types de questions d’un examen avec :

- Le profil moyen
- Le profil d’un ou plusieurs fichiers de la banque nationale

Le logiciel affiche un taux de similarité et un rapport détaillé.


## 📔 5. Différences avec le cahier des charges

- SPEC F2 : Navigation facilitée via Unité → Page → Numéro.
- SPEC F5 / SPEC F7 : Statistiques présentées dans des formats plus visuels et plus clairs.


## 🚪 6. Déconnexion

Sélectionnez l’option « Retourner au login » pour fermer la session.