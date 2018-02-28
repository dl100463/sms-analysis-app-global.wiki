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
    + Cloner en local le repository https://github.com/dl100463/azurecompute
    + Changer l'adresse a la ligne 32 par l'adresse de l'App Service crée
    + Push les fichiers dans un nouveau repository
    + Dans les Options de déployement choisir Git -> entrer l'adresse du nouveau repository
  + Pour le Frontend : 
    + Onglet App Services -> Ajouter -> Application Web -> Créer
    + Choisir le même groupe de ressources qu'au dessus
    + Choisir le même plan app service qu'au dessus
    + Cloner en local le repository https://github.com/dl100463/azurefront
    + Changer l'adresse a la ligne 28 par l'adresse de l'App Service crée
    + Push les fichiers dans un nouveau repository
    + Dans les Options de déployement choisir Git -> entrer l'adresse du nouveau repository
+ (optionnel) Création d'une VM