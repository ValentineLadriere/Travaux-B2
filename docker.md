TP– DOCKER

**INSALLATION DE DOCKER**

**Définition**: Docker est une plateforme de développement qui permet de créer, déployer et exécuter
des applications dans des conteneurs, offrant ainsi un environnement isolé et portable. Les
conteneurs regroupent tout le nécessaire pour faire fonctionner une application, garantissant la
cohérence entre différents environnements. Docker facilite la gestion des dépendances et
simplifie le déploiement des applications.


**TUTO INSTALLATION DOCKER SUR PROXMOX:  https://belginux.com/installer-docker-sous-debian-12/**

Vérifions la version de docker: 

![alt text](<Capture du 2025-11-19 09-14-37.png>)

Version de docker compose:

![alt text](<Capture du 2025-11-19 09-15-54.png>)


**UTILISATION DE DOCKER**

Pour vérifier si votre Docker fonctionne lancer votre premier conteneur:

![alt text](<Capture du 2025-11-19 09-17-40.png>)

Cela fonctionne.

**IMAGE ET CONTAINERS**

![alt text](<Capture du 2025-11-19 09-18-46.png>)

![alt text](<Capture du 2025-11-19 09-19-20.png>)

docker ps: Affiche la liste des conteneurs en cours d’exécution sur le système Docker.

![alt text](<Capture du 2025-11-19 09-20-25.png>)

docker ps -a: Affiche tous les conteneurs, qu’ils soient en cours d’exécution, arrêtés ou terminés.

![alt text](<Capture du 2025-11-19 09-20-51.png>)

docker images: Affiche la liste des images Docker présentes localement sur la machine.

![alt text](<Capture du 2025-11-19 09-21-36.png>)

Arrêter un conteneur: docker stop <nom_du_conteneur>  ou docker stop <ID_du_conteneur>

![alt text](<Capture du 2025-11-19 09-22-29.png>)

Supprimer un conteneur: docker rm <nom_du_conteneur> ou docker rm <ID_du_conteneur>

Supprimer une image: docker rmi -f <nom_de_l_image> ou docker rmi -f <ID_de_l_image>

![alt text](<Capture du 2025-11-19 09-27-02.png>)

Télécharger l’image d’Apache: docker pull httpd

Lancer le conteneur (en mode détaché) avec l’image Apache et mapping du port 8081 → 80:
docker run -d -p 8081:80 --name apache-server httpd

On pourra accéder à Apache depuis le navigateur avec http://localhost:8081

![alt text](<Capture du 2025-11-19 09-27-59.png>)

**CREATION DE VOTRE IMAGE**

Créer le dossier de travail: 

![alt text](<Capture du 2025-11-19 09-28-41.png>)

Créer le fichier Dockerfile et saisir les valeurs:

![alt text](<Capture du 2025-11-19 09-29-28.png>)
![alt text](<Capture du 2025-11-19 09-29-50.png>)

Création de votre image : docker build -t btssio:v1.0 .

![alt text](<Capture du 2025-11-19 09-30-30.png>)

Vérifications: La taille de l’image est 91.1MB
![alt text](<Capture du 2025-11-19 09-31-33.png>)

Lancer votre container à partir de votre image : docker run -tid --name sisr btssio:v1.03

![alt text](<Capture du 2025-11-19 09-32-13.png>)

Entrer dans le container puis vérifier le bon fonctionnement de vos applis : docker exec -ti sisr bash

![alt text](<Capture du 2025-11-19 09-32-43.png>)

Vérification du bon fonctionnement:

![alt text](<Capture du 2025-11-19 09-33-22.png>)

Créer une version plus légère:
Crée un nouveau Dockerfile basé sur alpine:

![alt text](<Capture du 2025-11-19 09-35-20.png>)

Construire nouvelle image légère: docker build -t btssio:light .

![alt text](<Capture du 2025-11-19 09-36-05.png>)

Comparons les deux images: Ca a fonctionné

![alt text](<Capture du 2025-11-19 09-36-45.png>)

**RAPPEL DE COMMANDES:**

FROM : qui vous permet de définir l'image source

RUN : qui vous permet d’exécuter des commandes dans votre conteneur

ADD : qui vous permet d'ajouter des fichiers dans votre conteneur

WORKDIR : qui vous permet de définir votre répertoire de travail

EXPOSE : qui permet de définir les ports d'écoute par défaut

VOLUME : qui permet de définir les volumes utilisables

CMD : qui permet de définir la commande par défaut lors de l’exécution de vos conteneurs Docker

![alt text](<Capture du 2025-11-19 09-37-40.png>)

**ORCHESTRER DES CONTAINERS**

Étape 1 : Créer le répertoire de projet

![alt text](<Capture du 2025-11-19 09-38-24.png>)

Étape 2 : Créer les fichiers nécessaires

a) app.py

![alt text](<Capture du 2025-11-19 09-39-06.png>)

Ce code :
se connecte à Redis,
lit et incrémente un compteur visits,
affiche : ton nom, le hostname du conteneur et le nombre de visites

b) requirements.txt

![alt text](<Capture du 2025-11-19 09-39-58.png>)

Étape 3 : Créer le Dockerfile

![alt text](<Capture du 2025-11-19 09-40-44.png>)

Étape 4 : Construire l’image personnalisée

![alt text](<Capture du 2025-11-19 09-41-13.png>)

![alt text](<Capture du 2025-11-19 09-41-43.png>)

Étape 5 : Créer le fichier docker-compose.yml

![alt text](<Capture du 2025-11-19 09-42-10.png>)

![alt text](<Capture du 2025-11-19 09-42-37.png>)

Étape 6 : Lancer l’orchestration

![alt text](<Capture du 2025-11-19 09-43-09.png>)

Étape 7 : Tester dans ton navigateur

http://localhost