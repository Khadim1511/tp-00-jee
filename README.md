# TP 0 — JSP, Servlet, Hibernate avec DAO générique et Jakarta EE

## Prérequis
- JDK 11 ou supérieur
- Maven 3.x
- Apache Tomcat 10.x (compatible Jakarta EE)

## Structure du projet
```
src/
├── main/
│   ├── java/com/example/
│   │   ├── controller/   ← Servlets (User + Product CRUD)
│   │   ├── dao/          ← GenericDAO + GenericDAOImpl + UserDAO + ProductDAO
│   │   ├── listener/     ← HibernateListener
│   │   ├── model/        ← User.java + Product.java
│   │   └── util/         ← HibernateUtil.java
│   ├── resources/
│   │   └── hibernate.cfg.xml  ← Config H2 (base en mémoire)
│   └── webapp/
│       ├── WEB-INF/web.xml
│       ├── header.jsp / footer.jsp
│       ├── index.jsp
│       ├── user-list.jsp / user-form.jsp
│       ├── product-list.jsp / product-form.jsp
│       └── error.jsp
```

## Lancer l'application

### Option 1 : Via Maven + Tomcat embarqué
```bash
mvn tomcat7:run
```
Puis ouvrir : http://localhost:8080/inventory-management

### Option 2 : Déploiement sur Tomcat externe
```bash
mvn clean package
# Copier le fichier .war généré dans le dossier webapps/ de Tomcat
```

## Base de données
Ce projet utilise **H2** (base de données en mémoire).
- Aucune installation requise
- Les données sont réinitialisées à chaque redémarrage
- Pour passer à MySQL : modifier `hibernate.cfg.xml` (décommenter la section MySQL)
# tp-00-jee
