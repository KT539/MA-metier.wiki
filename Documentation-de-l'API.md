# Documentation API - Application Éducative

## Table des matières

1. [Introduction](#introduction)
2. [Routes d'authentification](#routes-dauthentification)
3. [Routes de gestion des classes](#routes-de-gestion-des-classes)
4. [Routes de gestion des élèves](#routes-de-gestion-des-élèves)
5. [Routes des exercices](#routes-des-exercices)
6. [Routes de progression](#routes-de-progression)
7. [Routes de pages HTML](#routes-de-pages-html)
8. [Codes de statut HTTP](#codes-de-statut-http)

---

## Introduction

Cette API REST permet de gérer une application éducative comprenant des enseignants, des classes, des élèves et des exercices de classification.

**Base URL**: `http://localhost:3000`

**Format de données**: JSON

---

## Routes d'authentification

### POST `/api/register`

Créer un nouveau compte enseignant.

**Corps de la requête**:
```json
{
  "username": "string",
  "password": "string"
}
```

**Réponse (200 OK)**:
```json
{
  "success": true,
  "teacherId": 1
}
```

**Erreurs possibles**:
- `400`: Champs manquants
- `500`: Erreur lors de l'inscription (nom d'utilisateur déjà pris)

**Notes**:
- Le mot de passe est automatiquement haché avec bcrypt (10 rounds)
- L'ancien champ `password_hash` est toujours supporté pour compatibilité

---

### POST `/api/login`

Connecter un enseignant.

**Corps de la requête**:
```json
{
  "username": "string",
  "password": "string"
}
```

**Réponse (200 OK)**:
```json
{
  "success": true,
  "teacherId": 1
}
```

**Erreurs possibles**:
- `401`: Mot de passe incorrect ou utilisateur inconnu
- `500`: Erreur serveur

---

## Routes de gestion des classes

### GET `/api/classes/:teacherId`

Récupérer toutes les classes d'un enseignant.

**Paramètres URL**:
- `teacherId` (number): ID de l'enseignant

**Réponse (200 OK)**:
```json
[
  {
    "id": 1,
    "name": "CM1-A",
    "is_active": 1
  }
]
```

---

### POST `/api/classes`

Créer une nouvelle classe.

**Corps de la requête**:
```json
{
  "name": "string",
  "teacherId": 1
}
```

**Réponse (200 OK)**:
```json
{
  "id": 1,
  "name": "CM1-A"
}
```

**Notes**:
- La classe est créée avec `is_active = 0` par défaut
- La liaison avec l'enseignant est automatiquement créée dans `teacher_has_classes`

---

### POST `/api/classes/:classId/toggle`

Activer ou désactiver une classe.

**Paramètres URL**:
- `classId` (number): ID de la classe

**Corps de la requête**:
```json
{
  "isActive": true
}
```

**Réponse (200 OK)**:
```json
{
  "success": true
}
```

---

### GET `/api/classes/:classId/stats`

Récupérer les statistiques d'une classe (succès et échecs par exercice et niveau).

**Paramètres URL**:
- `classId` (number): ID de la classe

**Réponse (200 OK)**:
```json
[
  {
    "exercise_name": "Pareils ou différents ?",
    "level_id": 1,
    "successes": 15,
    "failures": 3
  }
]
```

---

## Routes de gestion des élèves

### GET `/api/students/:classId`

Récupérer tous les élèves d'une classe.

**Paramètres URL**:
- `classId` (number): ID de la classe

**Réponse (200 OK)**:
```json
[
  {
    "id": 1,
    "name": "Marie",
    "animal_image": "chat bleu fonce",
    "class_id": 1
  }
]
```

**Notes**:
- `animal_image` correspond au nom de l'image dans la table `image`

---

### POST `/api/students`

Ajouter un nouvel élève à une classe.

**Corps de la requête**:
```json
{
  "name": "string",
  "classId": 1
}
```

**Réponse (200 OK)**:
```json
{
  "success": true,
  "id": 1,
  "image": "lapin_rose.png"
}
```

**Erreurs possibles**:
- `400`: Prénom et ID classe requis, ou tous les avatars sont déjà pris
- `500`: Dossier images introuvable ou erreur serveur

**Notes**:
- Un avatar animal est automatiquement attribué aléatoirement parmi ceux disponibles
- Les avatars déjà pris par d'autres élèves ne sont pas réattribués
- Les images doivent se trouver dans `/public/images/animaux`

---

### PUT `/api/students/:id`

Modifier les informations d'un élève.

**Paramètres URL**:
- `id` (number): ID de l'élève

**Corps de la requête**:
```json
{
  "name": "string",
  "classId": 1
}
```

**Réponse (200 OK)**:
```json
{
  "success": true
}
```

**Erreurs possibles**:
- `400`: Données incomplètes

---

### DELETE `/api/students/:id`

Supprimer un élève.

**Paramètres URL**:
- `id` (number): ID de l'élève

**Réponse (200 OK)**:
```json
{
  "success": true
}
```

**Notes**:
- Supprime automatiquement toutes les progressions associées à l'élève

---

### GET `/api/students/progress/:classId`

Récupérer la progression de tous les élèves d'une classe.

**Paramètres URL**:
- `classId` (number): ID de la classe

**Réponse (200 OK)**:
```json
[
  {
    "name": "Marie",
    "exercise_type": "Pareils ou différents ?",
    "exercise_level": 1,
    "is_completed": 1
  }
]
```

---

### GET `/api/students/:studentId/progress/:exerciseName`

Récupérer les niveaux terminés par un élève pour un exercice spécifique.

**Paramètres URL**:
- `studentId` (number): ID de l'élève
- `exerciseName` (string): Nom de l'exercice (encodé en URL)

**Réponse (200 OK)**:
```json
[1, 3, 5]
```

**Notes**:
- Retourne un tableau d'IDs de niveaux terminés (`is_completed = 1`)

---

### POST `/api/students/progress/fail`

Enregistrer un échec pour un niveau.

**Corps de la requête**:
```json
{
  "studentId": 1,
  "levelId": 5
}
```

**Réponse (200 OK)**:
```json
{
  "success": true,
  "message": "Échec enregistré"
}
```

**Erreurs possibles**:
- `400`: IDs manquants

**Notes**:
- Incrémente `failure_count` dans la table `progress`
- Crée une nouvelle entrée si elle n'existe pas

---

## Routes des exercices

### GET `/api/shapes-images`

Récupérer toutes les images de formes géométriques (IDs 26 à 55).

**Réponse (200 OK)**:
```json
[
  {
    "id": 26,
    "name": "cercle rouge"
  }
]
```

---

### GET `/api/categories`

Récupérer toutes les catégories d'exercices.

**Réponse (200 OK)**:
```json
[
  {
    "id": 1,
    "name": "Classification"
  }
]
```

---

### GET `/api/exercises/:name/levels`

Récupérer tous les niveaux d'un exercice par son nom.

**Paramètres URL**:
- `name` (string): Nom de l'exercice

**Exemples de noms d'exercices**:
- `Pareils ou différents ?`
- `Quel est le point commun ?`
- `Sur la pile`

**Réponse (200 OK)**:
```json
[
  {
    "id": 1,
    "exercise_id": 1
  }
]
```

---

### GET `/api/level/:id`

Récupérer les détails d'un niveau spécifique.

**Paramètres URL**:
- `id` (number): ID du niveau

**Réponse (200 OK)**:
```json
{
  "id": 1,
  "correct_answer": 1,
  "image1_name": "cercle rouge",
  "image2_name": "cercle bleu",
  "image3_name": "triangle rouge",
  "image4_name": "carre bleu"
}
```

**Erreurs possibles**:
- `404`: Niveau introuvable

**Notes**:
- Les champs `image3_name` et `image4_name` peuvent être `null` selon le type d'exercice

---

### GET `/api/exercises/classification4/:id`

Récupérer les données complètes d'un niveau "Sur la pile".

**Paramètres URL**:
- `id` (number): ID du niveau

**Réponse (200 OK)**:
```json
{
  "id": 1,
  "startImage": {
    "id": 26,
    "name": "cercle rouge",
    "url": "/images/shapes/cercle_rouge.png"
  },
  "handImages": [
    {
      "id": 27,
      "name": "cercle bleu",
      "url": "/images/shapes/cercle_bleu.png"
    }
  ]
}
```

**Notes**:
- Utilise la table de liaison `level_has_images` pour les images de la main

---

### POST `/api/create/classification1`

Créer un nouveau niveau "Pareils ou différents ?".

**Corps de la requête**:
```json
{
  "image1Id": 26,
  "image2Id": 27,
  "correctAnswer": 1
}
```

**Valeurs pour `correctAnswer`**:
- `1`: Pareils (=)
- `0`: Différents (≠)

**Réponse (200 OK)**:
```json
{
  "success": true,
  "id": 1
}
```

**Erreurs possibles**:
- `500`: Configuration BDD manquante ou erreur création

---

### POST `/api/create/classification2`

Créer un nouveau niveau "Quel est le point commun ?".

**Corps de la requête**:
```json
{
  "image1Id": 26,
  "image2Id": 28,
  "correctAnswer": 0
}
```

**Valeurs pour `correctAnswer`**:
- `0`: Forme
- `1`: Couleur

**Réponse (200 OK)**:
```json
{
  "success": true,
  "id": 1
}
```

---

### POST `/api/create/classification3`

Créer un nouveau niveau de classification 3 (choisir la bonne image).

**Corps de la requête**:
```json
{
  "exercise_id": 1,
  "category_id": 1,
  "image_id_1": 26,
  "image_id_2": 27,
  "image_id_3": 28,
  "image_id_4": 29,
  "correct_answer": 2
}
```

**Réponse (200 OK)**:
```json
{
  "success": true,
  "id": 1
}
```

**Notes**:
- `correct_answer` indique l'index de l'image correcte (0 à 3)

---

### POST `/api/create/classification4`

Créer un nouveau niveau "Sur la pile".

**Corps de la requête**:
```json
{
  "startImageId": 26,
  "handImageIds": [27, 28, 29, 30]
}
```

**Réponse (200 OK)**:
```json
{
  "success": true,
  "id": 1
}
```

**Notes**:
- `startImageId`: Image de départ sur la pile
- `handImageIds`: Tableau d'IDs des images dans la main du joueur

---

## Routes de progression

### POST `/api/progress`

Enregistrer la progression d'un élève (succès ou échec).

**Corps de la requête**:
```json
{
  "studentId": 1,
  "levelId": 5,
  "isSuccess": true
}
```

**Réponse (200 OK)**:
```json
{
  "success": true
}
```

**Notes**:
- Si `isSuccess = true`: Incrémente `success_count` et marque `is_completed = 1`
- Si `isSuccess = false`: Aucune modification (utiliser `/api/students/progress/fail` pour enregistrer les échecs)
- Crée une nouvelle entrée si elle n'existe pas

---

## Routes de pages HTML

Ces routes servent les fichiers HTML de l'application.

### Pages principales

| Route | Description |
|-------|-------------|
| `GET /` | Page de connexion |
| `GET /teacher-dashboard` | Tableau de bord enseignant |
| `GET /student-area` | Espace élève |

### Pages d'exercices

| Route | Description |
|-------|-------------|
| `GET /classification` | Page exercices de classification |
| `GET /conservation` | Page exercices de conservation |
| `GET /seriation` | Page exercices de sériation |
| `GET /combinatoire` | Page exercices combinatoires |

### Pages de création d'exercices

| Route | Description |
|-------|-------------|
| `GET /exercises_creation` | Menu principal création |
| `GET /create_exercises/classification_exercises` | Création classification |
| `GET /create_exercises/forms/classification_form1` | Formulaire classification 1 |
| `GET /create_exercises/forms/classification_form2` | Formulaire classification 2 |
| `GET /create_exercises/forms/classification_form3` | Formulaire classification 3 |
| `GET /create_exercises/forms/classification_form4` | Formulaire classification 4 |

### Pages de jeu

| Route | Description |
|-------|-------------|
| `GET /play/classification1/:id` | Jouer niveau classification 1 |
| `GET /play/classification2/:id` | Jouer niveau classification 2 |
| `GET /play/classification3/:id` | Jouer niveau classification 3 |
| `GET /play/classification4/:id` | Jouer niveau classification 4 |

**Notes**:
- `:id` correspond à l'ID du niveau à jouer

---

## Codes de statut HTTP

| Code | Signification |
|------|---------------|
| 200 | Succès |
| 400 | Requête incorrecte (données manquantes ou invalides) |
| 401 | Non autorisé (identifiants incorrects) |
| 404 | Ressource introuvable |
| 500 | Erreur serveur |

---

## Notes techniques

### Base de données

L'application utilise MySQL avec les tables suivantes:

- `teacher`: Enseignants
- `classes`: Classes
- `teacher_has_classes`: Liaison N:N enseignants ↔ classes
- `student`: Élèves
- `image`: Images (animaux, formes géométriques)
- `category`: Catégories d'exercices
- `exercise`: Exercices
- `level`: Niveaux d'exercices
- `level_has_images`: Liaison N:N niveaux ↔ images (pour classification4)
- `progress`: Progression des élèves

### Sécurité

- Les mots de passe sont hachés avec **bcrypt** (10 rounds)
- Les requêtes SQL utilisent des requêtes préparées pour éviter les injections SQL

### Structure des fichiers

```
├── app.js                          # Point d'entrée, routes principales
├── src/
│   └── routes/
│       ├── auth.js                 # Routes d'authentification
│       ├── classes.js              # Routes de gestion des classes
│       └── students.js             # Routes de gestion des élèves
├── database/
│   └── LinkWithDatabaseSql.js      # Fonctions d'accès à la base de données
└── public/
    ├── images/animaux/             # Avatars des élèves
    └── js/loadexercises.js         # Chargement dynamique des exercices
```

---

## Exemples d'utilisation

### Créer un compte et se connecter

```javascript
// 1. Inscription
const registerResponse = await fetch('/api/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'prof.martin',
    password: 'monMotDePasse123'
  })
});

// 2. Connexion
const loginResponse = await fetch('/api/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'prof.martin',
    password: 'monMotDePasse123'
  })
});

const { teacherId } = await loginResponse.json();
```

### Créer une classe et ajouter des élèves

```javascript
// 1. Créer une classe
const classResponse = await fetch('/api/classes', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'CM1-A',
    teacherId: 1
  })
});

const { id: classId } = await classResponse.json();

// 2. Ajouter un élève
const studentResponse = await fetch('/api/students', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'Marie',
    classId: classId
  })
});
```

### Créer et jouer un exercice

```javascript
// 1. Créer un niveau "Pareils ou différents ?"
const createResponse = await fetch('/api/create/classification1', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    image1Id: 26,
    image2Id: 27,
    correctAnswer: 1 // Pareils
  })
});

const { id: levelId } = await createResponse.json();

// 2. Jouer le niveau
window.location.href = `/play/classification1/${levelId}`;

// 3. Enregistrer la réussite
await fetch('/api/progress', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    studentId: 1,
    levelId: levelId,
    isSuccess: true
  })
});
```

---

**Version**: 1.0  
**Dernière mise à jour**: Janvier 2026  
**Port par défaut**: 3000

