# TP : Service REST avec Spring Boot (JSON et XML)

## Objectif

L'objectif de ce TP est de créer une API REST avec Spring Boot pour gérer des comptes bancaires. L'API permet de lire, créer, modifier et supprimer des comptes (CRUD), avec des échanges en JSON et en XML. Les données sont stockées dans une base H2 en mémoire, l'API est documentée avec Swagger et testée avec Postman.


## Captures d'écran

### 1. Liste des comptes dans le navigateur

Le navigateur affiche en XML les trois comptes créés au démarrage de l'application.

![Liste des comptes dans le navigateur](Screenshots/Image1.png)

### 2. Documentation Swagger

Swagger UI affiche les cinq endpoints de `CompteController` : deux GET, un POST, un PUT et un DELETE.

![Swagger UI](Screenshots/Image2.png)

### 3. Console H2

La requête `SELECT * FROM COMPTE` montre que les trois comptes sont bien enregistrés dans la base `banque`.

![Console H2](Screenshots/Image3.png)

### 4. GET : liste des comptes en JSON

Avec l'en-tête `Accept: application/json`, l'API retourne la liste en JSON avec le statut 200 OK.

![GET en JSON](Screenshots/GET.png)

### 5. GET : liste des comptes en XML

Avec l'en-tête `Accept: application/xml`, la même URL retourne la liste en XML avec le statut 200 OK.

![GET en XML](Screenshots/Image4.png)

### 6. POST : création d'un compte en JSON

Un nouveau compte est envoyé en JSON. L'API retourne le statut 201 Created et le compte créé avec l'id 4.

![POST en JSON](Screenshots/Image5.png)

### 7. POST : création d'un compte en XML

Un nouveau compte est envoyé en XML. L'API retourne le statut 201 Created et le compte créé avec l'id 5.

![POST en XML](Screenshots/Image6.png)

### 8. PUT : modification d'un compte en JSON

Le solde du compte 5 est mis à 2000.0 avec une requête en JSON. L'API retourne le statut 200 OK et le compte modifié.

![PUT en JSON](Screenshots/Put-json.png)

### 9. PUT : modification d'un compte en XML

La même modification est envoyée en XML. L'API retourne le statut 200 OK et le compte en XML.

![PUT en XML](Screenshots/Put-xml.png)

### 10. DELETE : suppression d'un compte

Le compte 5 est supprimé. L'API retourne le statut 200 OK avec un corps vide.

![DELETE](Screenshots/delete.png)

### 11. GET : compte supprimé

La recherche du compte 5 après sa suppression retourne le statut 404 Not Found, ce qui confirme qu'il n'existe plus.

![GET 404](Screenshots/Get-404.png)

## Conclusion

Ce TP a permis de réaliser une API REST complète avec Spring Boot. Toutes les opérations CRUD fonctionnent, et le format de la réponse (JSON ou XML) dépend de l'en-tête `Accept` envoyé par le client.