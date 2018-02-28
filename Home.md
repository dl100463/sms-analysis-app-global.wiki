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