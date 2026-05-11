================================================
  AEROCLUB - GUIDE DE DÉPLOIEMENT
  Aéroclub de la Lys et de l'Artois
  BTS SIO SLAM — Baude Enzo
================================================

PRÉREQUIS
---------
- WAMP Server (ou XAMPP) installé
- Java 17 ou supérieur installé (vérifier avec : java -version)
- Navigateur web (Chrome, Firefox...)


================================================
  ÉTAPE 1 — BASE DE DONNÉES
================================================

1. Démarrer WAMP (icône verte dans la barre des tâches)
2. Ouvrir phpMyAdmin : http://localhost/phpmyadmin
3. Cliquer sur "Nouvelle base de données"
4. Nom : aeroclub — Cliquer "Créer"
5. Cliquer sur "Importer" (onglet en haut)
6. Choisir le fichier : aeroclub.sql
7. Cliquer "Importer" en bas de page

✅ La base est prête avec 4 comptes de test.


================================================
  ÉTAPE 2 — APPLICATION WEB (PHP)
================================================

1. Copier le dossier "AeroClub_PHP" dans :
   C:\wamp64\www\aeroclub\
   (ou C:\xampp\htdocs\aeroclub\ si XAMPP)

2. Ouvrir un navigateur et aller sur :
   http://localhost/aeroclub/connexion.php

COMPTES DE TEST :
  Email                       Mot de passe   Rôle
  jean.dupont@email.com       password       Administrateur
  sophie.martin@email.com     password       Administrateur
  lucas.bernard@email.com     password       Membre
  marie.leroy@email.com       password       Consulteur


================================================
  ÉTAPE 3 — APPLICATION LOURDE (Java)
================================================

LANCER LE JAR :
1. Double-cliquer sur AeroclubApp.jar
   — OU —
   Ouvrir un terminal dans le dossier et taper :
   java -jar AeroclubApp.jar

⚠️  WAMP doit être démarré avant de lancer le JAR
    (l'appli se connecte à la BDD MariaDB locale)

COMPTES DE TEST (mêmes identifiants) :
  Email                       Mot de passe   Rôle
  jean.dupont@email.com       password       Administrateur
  sophie.martin@email.com     password       Administrateur
  marie.leroy@email.com       password       Consulteur

  ⚠️  lucas.bernard@email.com est un simple membre :
      il sera automatiquement redirigé vers le site web.


================================================
  GÉNERER LE JAR (si besoin de recompiler)
================================================

1. Ouvrir le projet AeroclubApp dans IntelliJ IDEA
2. Ouvrir un terminal dans IntelliJ
3. Taper : mvn clean package
4. Le JAR se génère dans : target/AeroclubApp.jar


================================================
  STRUCTURE DES FICHIERS
================================================

aeroclub.sql              → Script SQL de la base de données
AeroClub_PHP/             → Application web (PHP + CSS)
  connexion.php           → Page de connexion
  connexiondb.php         → Connexion BDD
  dashboard_membre.php    → Espace membre
  vols.php                → Historique des vols
  dashboard_admin.php     → Espace administration
  membres.php             → Liste des membres
  style.css               → Feuille de style
AeroclubApp.jar           → Application lourde Java (exécutable)
AeroclubApp/              → Code source Java (IntelliJ/Maven)


================================================
  PROBLÈMES FRÉQUENTS
================================================

❌ "Erreur de connexion BDD" au lancement du JAR
   → Vérifier que WAMP est bien démarré (icône verte)
   → Vérifier que la BDD "aeroclub" existe dans phpMyAdmin

❌ Page blanche sur le site PHP
   → Vérifier que les fichiers sont dans le bon dossier WAMP
   → URL correcte : http://localhost/aeroclub/connexion.php

❌ "Java n'est pas reconnu"
   → Installer Java 17+ depuis https://adoptium.net
   → Redémarrer le terminal après installation

================================================
