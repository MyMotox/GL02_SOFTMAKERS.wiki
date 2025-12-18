# 👤 Guide utilisateur - Outil de gestion d'examens GIFT

**Projet GL02 A25 - Sujet B - Team SoftMakers**  
Outil de gestion et de génération d'examens au format GIFT pour le SRYEM

---

## 📜 Introduction

Le ministère de l'Éducation de la République de Sealand (SRYEM) a développé cet outil en ligne de commande pour permettre aux enseignants de :

- **Rechercher et visualiser** des questions issues d'une base certifiée
- **Créer des examens** au format GIFT (15 à 20 questions)
- **Générer des fiches vCard** pour les enseignants
- **Simuler des passations** d'examen
- **Vérifier la validité** des examens (unicité, conformité)
- **Analyser et comparer** des profils d'examens avec la base nationale

---

## 🔧 1. Installation

### Prérequis

- **Node.js** doit être installé : [https://nodejs.org/](https://nodejs.org/)

### Installation des dépendances

Ouvrez un terminal dans le dossier du projet et exécutez :

```powershell
npm install
```

### Lancer le logiciel

Dans le terminal, exécutez l'une des commandes suivantes :

```powershell
node menu.js
```

ou :

```powershell
npm start
```

---

## 🔑 2. Connexion

Au lancement, une page de connexion s'affiche. Utilisez les identifiants suivants :

### Pour un professeur :
```
Identifiant : pierre
Mot de passe : 1234
```

### Pour un étudiant :
```
Identifiant : jean
Mot de passe : 2345
```

---

## 💻 3. Menu principal

Une fois connecté, un **menu interactif** s'affiche. Naviguez en entrant le numéro correspondant à l'action souhaitée.

### Fonctions disponibles :

1. **Rechercher et afficher des questions**
2. **Créer un examen (GIFT)**
3. **Générer un fichier vCard**
4. **Vérifier la qualité d'un examen**
5. **Visualiser le profil d'un examen** (générer un fichier HTML)
6. **Simuler la passation d'un examen**
7. **Comparer un profil d'examen**
8. **Aide / Informations**
9. **Gérer les informations personnelles**
0. **Retourner au login**

---

## 🤖 4. Utilisation des principales fonctions

### 📋 4.1 Rechercher et afficher des questions

Cette fonction permet de rechercher des questions dans la base certifiée par :

- **Mot-clé** : Recherche dans le texte des questions
- **Identifiant** : Structure hiérarchique **Unité → Page → Numéro dans la page**

La recherche affiche une liste organisée permettant d'accéder rapidement à la question souhaitée.

**Navigation simplifiée (SPEC F2) :**  
Pour faciliter la navigation, le système propose de sélectionner :
1. L'unité
2. La page
3. Le numéro de la question

---

### 👁️ 4.2 Visualiser une question

Après sélection, le logiciel affiche :

- Le **texte complet** de la question
- Toutes les **propositions de réponse**
- Le **format exact** conforme GIFT

---

### ✍️ 4.3 Créer un examen (GIFT)

#### Sélectionner des questions

L'outil permet d'ajouter des questions progressivement dans une zone temporaire.

**Vérifications automatiques :**
- ✓ Aucun doublon n'est ajouté
- ✓ Le nombre final de questions est **entre 15 et 20**

#### Gérer la sélection

- **Afficher** la sélection en cours
- **Retirer** une question spécifique
- **Vider** complètement la sélection

#### Exporter l'examen

Une fois la sélection terminée :

- Génération d'un fichier `.gift`
- Format strictement conforme aux spécifications ABNF du projet
- Compatible avec **Moodle** et autres plateformes GIFT

---

### 🪪  4.4 Générer un fichier vCard

Permet de créer une fiche de contact au format vCard (`.vcf`) pour un enseignant.

**Informations incluses :**
- Prénom et nom
- Date d'anniversaire
- Email
- Téléphone
- Organisation

Le fichier généré est compatible avec tous les gestionnaires de contacts.

---

### 🔍 4.5 Vérifier la qualité d'un examen

L'outil effectue une vérification complète de l'examen :

**Contrôles effectués :**
- ✓ Absence de doublons
- ✓ Intégrité du format GIFT
- ✓ Respect du nombre de questions (15-20)
- ✓ Conformité aux spécifications

Un **message clair** indique la validité ou détaille les erreurs trouvées.

---

### 📊 4.6 Visualiser le profil d'un examen

Le logiciel génère un **fichier HTML** présentant :

- Un **histogramme** de la répartition des types de questions
- Les **proportions** par catégorie
- Des **statistiques détaillées**

**Note (SPEC F5) :**  
Pour une meilleure visibilité, la présentation statistique a été optimisée par rapport au cahier des charges initial.

---

### 📝 4.7 Simuler une passation d'examen

Cette fonction permet de **tester un examen** de manière interactive :

**Fonctionnement :**
1. Les questions sont posées **une par une**
2. L'utilisateur entre ses réponses
3. Un **bilan final** est affiché avec :
   - Le **score** obtenu
   - Les **bonnes réponses**
   - Les **corrections** des erreurs

**Utile pour :**
- Les étudiants qui souhaitent s'entraîner
- Les enseignants qui veulent tester un examen

---

### 📈 4.8 Comparer un profil d'examen

Cette fonction compare la distribution des types de questions d'un examen avec :

- Le **profil moyen** de la base nationale
- Le profil d'**autres examens** spécifiques

**Résultats affichés :**
- **Taux de similarité** avec la base nationale
- **Rapport détaillé** des différences
- **Recommandations** d'équilibrage

**Note (SPEC F7) :**  
Pour une meilleure lisibilité, la présentation statistique a été améliorée.

---

## 💡 5. Conseils d'utilisation

### Workflow typique pour un enseignant

1. **Se connecter** avec les identifiants professeur
2. **Rechercher** des questions par thème ou mot-clé
3. **Visualiser** les questions pour évaluer leur pertinence
4. **Sélectionner** progressivement 15 à 20 questions
5. **Vérifier** que la sélection est complète et sans doublon
6. **Exporter** l'examen au format GIFT
7. **Analyser** le profil de l'examen généré
8. **Comparer** avec la base nationale (optionnel)
9. **Simuler** l'examen pour le tester (optionnel)

### Workflow typique pour un étudiant

1. **Se connecter** avec les identifiants étudiant
2. **Rechercher** des questions pour réviser
3. **Simuler** un examen pour s'entraîner
4. **Consulter** les corrections et le score

---

## 📔 6. Différences avec le cahier des charges

Le développement a intégré les améliorations suivantes :

- **SPEC F2** : Navigation simplifiée par **Unité → Page → Numéro** pour une sélection plus intuitive
- **SPEC F5** : Présentation statistique optimisée avec **graphiques plus clairs** et visuels améliorés
- **SPEC F7** : Interface de comparaison repensée pour une **meilleure lisibilité** des résultats

Ces modifications visent à améliorer l'expérience utilisateur tout en respectant les objectifs fonctionnels du projet.

---

## 🆘 7. Support et informations

### Aide intégrée

Sélectionnez l'option **"8 - Aide / Informations"** dans le menu principal pour :
- Consulter l'aide contextuelle
- Voir les exemples d'utilisation
- Accéder à la documentation

### Gestion des informations personnelles

L'option **"9 - Gérer les informations personnelles"** permet de :
- Modifier vos coordonnées
- Mettre à jour votre profil
- Gérer vos préférences

---

## 🚪 8. Déconnexion

Pour quitter votre session en toute sécurité, sélectionnez l'option **"0 - Retourner au login"** dans le menu principal.

---

## 👥 9. Équipe de développement

**Team SoftMakers**

- ALLABERT Mathéo
- WITLING Louis
- BERNET Lilian
- LE Remy
- LE PELTIER Swan

---

## 🪪 10. Licence

**MIT License**

Copyright (c) 2025 Mathéo Allabert, Louis Witling, Lilian Bernet, Remy Le, Swan Le Peltier

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

*Projet développé dans le cadre du cours GL02 – Fondements de l'ingénierie logicielle*  
*Sujet B : Outil de gestion et de génération d'examens au format GIFT*