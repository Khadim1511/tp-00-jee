# Gestion d'Inventaire — Jakarta EE 9.1 (JSP, Servlet, Hibernate, H2)

Ce projet est une application de gestion d'inventaire développée avec **Jakarta EE 9.1**. Elle utilise des Servlets pour le contrôle, JSP pour la vue, et Hibernate pour la persistance des données dans une base de données **H2** (en mémoire).

## Aperçu de l'interface

### Page d'accueil
L'écran d'accueil permet de naviguer vers la gestion des utilisateurs et des produits.
![Accueil](screenshots/home-page.png)

### Gestion des Utilisateurs
Liste et gestion (CRUD) des utilisateurs de l'application.
![Liste des Utilisateurs](screenshots/user-list.png)

### Gestion des Produits
Liste et gestion (CRUD) des produits en stock.
![Liste des Produits](screenshots/product-list.png)

### Structure du projet dans l'IDE
Le projet est organisé suivant les standards Maven et Jakarta EE.
![Structure du projet](screenshots/intellij-project.png)

## Architecture technique
- **Vue**: JavaServer Pages (JSP) + JSTL (Jakarta standard)
- **Contrôleur**: Jakarta Servlets
- **Modèle**: Entités JPA/Hibernate
- **DAO**: implémentation générique `GenericDAO`
- **Base de données**: H2 (en mémoire, aucune installation requise)
- **Serveur**: Glassfish 6/7 ou Jetty 11+ (Compatible Jakarta EE 9)

## Prérequis
- **JDK 11** ou supérieur (testé avec Java 25)
- **Maven 3.x**

## Installation et Lancement

### 1. Build du projet
Exécutez la commande suivante pour compiler et générer le fichier .war :
```bash
mvn clean package
```

### 2. Lancement avec Jetty
Comme le projet utilise Jakarta EE 9 (`jakarta.*`), vous pouvez le lancer directement avec le plugin Jetty :
```bash
mvn org.eclipse.jetty:jetty-maven-plugin:11.0.10:run
```
L'application sera accessible sur : **http://localhost:8080/**

## Configuration
Les paramètres de la base de données (H2 par défaut) se trouvent dans `src/main/resources/hibernate.cfg.xml`.

---
*Réalisé pour le TP JEE.*
