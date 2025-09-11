# 📚 Guide d’installation du site 10S25

## 📑 Table des matières
- [Prérequis](#-prérequis)
- [Étapes d’installation](#-étapes-dinstallation)
  - [1. Télécharger la dernière version du site](#1-télécharger-la-dernière-version-du-site)
  - [2. Extraire les fichiers de l’archive](#2-extraire-les-fichiers-de-larchive)
  - [3. Récupérer vos identifiants FTP](#3-récupérer-vos-identifiants-ftp)
  - [4. Configurer FileZilla](#4-configurer-filezilla-ou-autre-logiciel-ftp)
  - [5. Transférer les fichiers sur le serveur](#5-transférer-les-fichiers-sur-votre-serveur-web)
  - [6. Créer et transférer un fichier .htaccess](#6-créer-et-transférer-un-fichier-htaccess)
- [🎉 Vérification](#-vérification)

---

## 🔧 Prérequis
Avant de commencer, assurez-vous de disposer de :  
- ✅ Un hébergement web (OVH, page personnelle Freebox, …)  
- ✅ Un logiciel FTP pour transférer vos fichiers (exemple : [FileZilla](https://filezilla-project.org/download.php?type=client))  
- ✅ L’archive de la dernière version du site, téléchargeable sur le [GitHub du projet](https://github.com/10s25/site/releases/)  

---

## 🚀 Étapes d’installation

### 1. Télécharger la dernière version du site
Rendez-vous sur la page **Releases GitHub** du projet et téléchargez l’archive.  
<img width="1034" height="803" alt="image" src="https://github.com/user-attachments/assets/353ff18f-5a45-4ccb-a0a3-3a78aaae6fb0" />

---

### 2. Extraire les fichiers de l’archive
- Faites un clic droit sur l’archive → **Extraire tout**  
<img width="493" height="657" alt="image" src="https://github.com/user-attachments/assets/6a21fd6c-2b83-4b7e-900f-b1ebb230e9cf" />

- Validez l’extraction dans la fenêtre qui s’ouvre  
<img width="637" height="461" alt="Capture d'écran 2025-09-01 151907" src="https://github.com/user-attachments/assets/ba22052a-772d-4123-8ad1-d8e28f7d19ec" />

- Vous obtenez alors un dossier contenant tous les fichiers nécessaires  
<img width="542" height="339" alt="image" src="https://github.com/user-attachments/assets/1f3c53b9-f146-46b6-922f-824ea86e5f1d" />

---

### 3. Récupérer vos identifiants FTP

- **OVH** : identifiants disponibles dans votre espace client  
<img width="1623" height="674" alt="image" src="https://github.com/user-attachments/assets/b6ce1acb-9489-4a23-b674-ca3dd0a4391c" />

- **Free** :  
  - Hôte : ftpperso.free.fr
  - Port : 21
  - Utilisateur : votre identifiant espace personnel Free  
  - Mot de passe : celui de votre espace personnel Free

---

### 4. Configurer FileZilla (ou autre logiciel FTP)

1. Cliquez sur l’icône **Gestionnaire de sites** en haut à gauche.  
<img width="1192" height="946" alt="Capture d'écran 2025-09-01 153148" src="https://github.com/user-attachments/assets/2f432d4f-d55f-499f-b427-bd07e363b00c" />

2. Créez un **Nouveau site**.  
<img width="1032" height="512" alt="image" src="https://github.com/user-attachments/assets/b3ae334e-5638-4c08-9fa9-22e53eb80893" />

3. Renseignez les paramètres récupérés à l’étape 3 (exemple avec Free).  
<img width="1027" height="497" alt="image" src="https://github.com/user-attachments/assets/ddf42552-73bf-440b-9de0-9304ca23313d" />

4. Cliquez sur **Connecter**.  

---

### 5. Transférer les fichiers sur votre serveur web

- **Gauche (site local)** : fichiers présents sur votre ordinateur. Naviguez jusqu’au dossier extrait à l’étape 2.  
- **Droite (site distant)** : fichiers présents sur votre hébergement (probablement vide au départ).  
<img width="1526" height="1176" alt="image" src="https://github.com/user-attachments/assets/4c12b2e7-a6f1-41a2-9263-0a9b52b4ad2f" />

➡️ Faites **glisser les fichiers** de la gauche vers la droite pour les transférer sur le serveur.  
<img width="1524" height="1186" alt="image" src="https://github.com/user-attachments/assets/608403d9-3947-47bc-8552-173101042b03" />

---

### 6. Créer et transférer un fichier `.htaccess` sur votre serveur web 

Afin d’activer certaines fonctionnalités (comme les includes côté serveur), vous devez créer un fichier nommé **`.htaccess`** à la racine de votre site, contenant le code suivant :  

```apache
Options +Includes
AddType text/html .shtml
AddOutputFilter INCLUDES .shtml
AddHandler server-parsed .html

```

📌 Transférez ensuite ce fichier sur votre serveur web via FileZilla (comme pour les fichiers du site).

---

## 🎉 Vérification
Votre site est désormais en ligne !  
👉 Rendez-vous sur votre **nom de domaine** pour le visualiser.  
