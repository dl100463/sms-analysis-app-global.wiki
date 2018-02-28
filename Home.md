# Wiki du projet Sms-Analysis-App

## Présentation du projet

Nom du Projet : Sms Analysis App <br>
Membre de l'équipe 1 : Loïc DALIAN <br> 
Membre de l'équipe 2 : Matthieu BARZELLINO  

## Courte description

Ce projet a permis de réaliser une application qui permet de savoir quelles sont les personnes avec lesquelles un utilisateur est le plus en contact par sms ainsi que le pourcentage du type d'échange qu'il a avec ces contacts, ici choisis comme type "Chat" (envois rapides sur la durée et/ou courts en contenu) et type "Mail" (envois lent sur la durée et/ou longs en contenu). L'application peut aussi déterminer quelle personne a le plus de chances d'être contactée dans une période de temps donnée (Matin / Midi / Après-midi / Soir) pour offrir un avantage par rapport à juste regarder sa liste de contacts.

## Un scénario d'illustration du Projet

Prenons un utilisateur lambda appelé Bob; Bob est en contact par sms avec plusieurs personnes différentes tout au long de la journée et doit souvent parcourir sa liste des contacts afin de trouver la bonne personne, car sa liste des derniers sms envoyés ne possède pas toujours les personnes les plus contactées par sms en haut de la liste. <br>
Il peut donc utiliser l'application pour obtenir directement les personnes qu'il va le plus probablement vouloir contacter en fonction de l'heure et du type d'échange qu'il a avec ses contacts favoris, de façon plus rapide que sans l'application. Il peut ensuite envoyer un message à une de ces personnes directement depuis l'application.

## Matériel disponbile

### Référence du SmartPhone : 
Motorola G3 2015
### Caractéristiques techniques :
+ [Lien vers les fiches techniques du constructeur](https://www.motorola.com/us/products/moto-g-gen-3) (vers le bas de la page)
+ Résumé des fiches techniques en terme de ressources du SmartPhone (capteurs mais aussi Data collectés par le Mobile) : Gps, Proximity sensor, Accelerometer, Ambient light sensor
### Caractéristiques de l'OS : 
Android 5.1.1
### Caractéristiques des environnements logiciels utilisables pour développer sur ce SmartPhone : 
Android studio, Visual Studio (Xamarin)

## Ressources utilisées dans le Projet

+ En terme de capteurs, est utilisé la sonde système permettant d'obtenir l'historique des sms utilisée par l'application de gestion des sms du télephone. Les données utiles pour notre projet obtenues par ces capteurs seront, une fois extraites de la base de donnée SQLite via un curseur :
    + le nom et numéro de la personne contactée par sms
    + la date et l'heure de l'envoi du sms
    + le type de sms (entrant ou sortant)
    + le nombre de caractères
+ En terme d'API, est utilisé android.provider.Telephony.Sms.Conversations ([Lien vers la doc](https://developer.android.com/reference/android/provider/Telephony.Sms.Conversations.html)) pour avoir accès aux sms envoyés.

## Faisabilité des choix

Le Projet est réalisable grâce à l'API Telephony.Sms.Conversations d'Android qui permet d'accéder à la base de données stockant tous les sms envoyés et reçus par l'application d'Android de gestion des sms. Il sera ainsi possible de récupérer toutes les informations dont nous avons besoin pour fournir suffisamment de données à l'algorithme d'apprentissage qui pourra alors déduire les personnes les plus fréquement contactées par sms.

## Gestion de l'énergie

La gestion de l'énergie étant un point important donné dans les guidelines de notre projet, nous avons utilisé une solution permettant une consommation minimum d'énergie. Ceci est possible grâce à l'utilisation de l'API 	android.app.job.JobScheduler ([Lien vers la doc](https://developer.android.com/reference/android/app/job/JobScheduler.html)). Cette Api permet de programmer un service android qui sera exécuté de manière régulière (ici nous faisons une mise à jour des sms de l'application toutes les 2 heures). Notre service gère également automatiquement la connexion réseau (la mise à jour ne se fait que si le smartphone est connecté) et la batterie (uniquement lorsque le smartphone est en charge). Ceci nous permet d'optimiser la gestion de l'énergie et des mises à jour de la base de donnée lors de l'utilisation de notre application.

## Déploiement

### Client Android

+ Cloner ce repository
+ Lancer Android Studio et importer le projet
+ Brancher le portable en USB
+ Autoriser les permissions de lecture de SMS dans les paramètres android
+ Lancer l'application sur un portable Android
+ Une fois le Cloud déployé, éditer le fichier app/src/main/java/unice/com/smsanalysis/JobSchedulerService.java pour modifier la fonction sendSmsDetails() en changeant l'adresse dans new MobileServiceClient("https://smsanalysisapp.azurewebsites.net", this); par l'adresse du serveur déployé

### Cloud (backend + frontend)

La façon la plus rapide de déployer le backend (coté serveur) et le frontend (affichage des informations) est de récupérer l'ensemble des services via Azure MarketPlace, mais pas de façon gratuite car non prévu pour et le temps de création d'un compte Marketplace (vérification des données personnelles, vérification des services, création du dossier) ne permet pas d'effectuer la livraison client prévue par Azure à temps pour la fin du bimestre. <br>
La façon la plus simple en dehors du déploiement ci-dessus est de créer un compte Azure car une trop grosse partie dépend d'Azure pour déployer en local ou sur un container. <br>
Les étapes pour déployer le backend/frontend Azure sont les suivantes : 
+ Création d'un compte Azure
  + Aller sur https://azure.microsoft.com/fr-fr/
  + Créer un compte gratuit (Appuyer sur Compte Gratuit -> Démarrer gratuitement)
  + Entrer vos informations personnelles
  + Accéder au dashboard du Cloud une fois le compte validé
+ Création d'un service Mobile (liaison Client et Backend)
    + Onglet App Services -> Ajouter -> Application Mobile -> Créer
    + Créer un nouveau groupe de ressources (entrer un nom significatif)
    + Créer un plan app service en Europe de l'Ouest
    + Une fois le service créé il faut créer les tables de la base de données : 
      + Sélectionner le service créé, et dans la page qui s'ouvre choisir Easy Tables parmi les onglets de gauche
      + Cliquer sur Ajouter et nommer la table SmsTable
      + Cliquer sur Ajouter et nommer la table ResultTable
    + Revenir a la page du service et choisir CORS parmi les onglets de gauche
      + Ajouter * dans le premier champ pour autoriser les headers cross-domain
+ Création de deux services web (Machine Learning et Frontend)
  + Pour le Machine learning :
    + Onglet App Services -> Ajouter -> Application Web -> Créer
    + Choisir le même groupe de ressources qu'au dessus
    + Choisir le même plan app service qu'au dessus
  + Pour le Frontend : 
    + Onglet App Services -> Ajouter -> Application Web -> Créer
    + Choisir le même groupe de ressources qu'au dessus
    + Choisir le même plan app service qu'au dessus
+ (optionnel) Création d'une VM

## Répartition des tâches

### Loïc

+ Backend :
  + Récupération des données via un backend NodeJS
  + Stockage dans une BD SQL après un premier traitement
  + Machine Learning sur les données des SMS après nettoyage
  + Interpretation des résultats et stockage dans une autre table de la BD
+ Frontend : 
  + Affichage des données après envoi sur le client affichant les résultats

### Matthieu

+ Client Android :
  + Récuperation des données de la sonde système pour les SMS
  + Construction des vecteurs utilisés par le Machine Learning dans une matrice
  + Envoi des données vers le Cloud
  + Gestion de la batterie et des connexions intermittentes
+ Frontend : 
  + Affichage responsive