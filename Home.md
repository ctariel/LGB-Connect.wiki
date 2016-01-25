Welcome to the LGB-Connect wiki!

LGB Connect est un module à installer sur les postes gérés par CyberGestionnaire.

Pour le moment, la version 0.1.1 permet seulement de bloquer le poste et gérer les statisitiques.

# Historique

LGB Connect a été écrit pour remplacer EPN-Connect. En effet, celui-ci est codé en Borland C++, qui devient obsolete et difficile à trouver. De plus EPN-Connect ne bloquait plus efficacement le poste avec les nouvelles limitations de Windows 10.

Il a donc été décidé de refaire le travail en C# avec Visual Studio.

# Fonctionnement

LGB connect est divisé en deux modules : 
- le service LGBServ : il tourne en arrière plan avec les droits LocalSystem. C'est lui qui se charge de toutes les manipulatios demandant des privilèges élevés.
- Le programme LGCConnect : il tourne en espace utilisateur. C'est lui qui fourni l'interface, et fait les demandes au service lorsque des droits sont requis.