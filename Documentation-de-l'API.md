Routes de navigation
Ces routes servent à afficher les différentes pages du site. Elles utilisent la méthode GET et renvoient du HTML.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Route | Description
-- | --
/ | Page de connexion (Login)
/teacher-dashboard | Tableau de bord enseignant
/student-area | Espace élève
/exercises_creation | Menu de création d'exercices
/play/classification[1-4]/:id | Pages de jeu spécifiques pour chaque exercice

</body></html><!--EndFragment-->
</body>
</html>

Authentification et Utilisateurs
Routes gérées par nos modules externes (auth.js, classes.js et students.js)

Auth : POST /api/login, POST /api/register

Classes : GET /api/classes, POST /api/classes

Students : GET /api/students, POST /api/students

Ressources de jeu (Données)
Routes permettant de récupérer les éléments nécessaires à la construction des exercices.
GET /api/shapes-images
Description : Récupère la liste de toutes les images de formes disponibles.

Retour : Array<{id: int, url: string, ...}>

GET /api/categories
Description : Liste les catégories d'exercices (ex: Classification).

Retour : Array<{id: int, name: string}>

GET /api/exercises/:name/levels
Description : Récupère tous les niveaux liés à un nom d'exercice (ex: "Pareils ou différents ?").

Création d'exercices (POST)
Routes utilisées par l'enseignant pour sauvegarder de nouveaux niveaux en base de données.</p>
Endpoint | Payload (JSON) | Description
-- | -- | --
/api/create/classification1 | {image1Id, image2Id, correctAnswer} | Exercice "Pareils ou différents"
/api/create/classification2 | {image1Id, image2Id, correctAnswer} | Exercice "Point commun"
/api/create/classification3 | {exercise_id, category_id, image_id_1...} | Exercice à 4 images
/api/create/classification4 | {startImageId, handImageIds: []} | Exercice "Sur la pile"

Suivi et progression
GET /api/level/:id
Récupère les détails d'un niveau spécifique pour l'affichage côté client.

POST /api/progress
Enregistre le résultat d'un élève.

Body :

JSON

{
  "studentId": 1,
  "levelId": 10,
  "isSuccess": true
}