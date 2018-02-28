### Client Android

+ Cloner ce repository
+ Lancer Android Studio et importer le projet
+ Brancher le portable en USB
+ Autoriser les permissions de lecture de SMS dans les paramètres android
+ Lancer l'application sur un portable Android
+ Une fois le Cloud déployé, éditer le fichier app/src/main/java/unice/com/smsanalysis/JobSchedulerService.java pour modifier la fonction sendSmsDetails() en changeant l'adresse dans new MobileServiceClient("https://smsanalysisapp.azurewebsites.net", this); par l'adresse du serveur déployé

### Cloud (backend + frontend)

Non déployable avec les contraintes imposées pour le rendu final.<br>
Les raisons sont expliquées dans le fichier Limites demandé.<br>
Le déploiement développeur est expliqué dans la partie Développement.<br>