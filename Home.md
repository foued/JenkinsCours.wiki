Welcome to the JenkinsCours wiki!

Avec Jenkins on crée des jobs, on consulte un job on supprime un job ,on peut aussi consulter les logs d'un job.

Nous avons la notions Folder, on crée un Folder a la racine de notre Jenkins.

New item,Folder,Nom--> qui aura le nom de notre projet.

Dans ce Folder qui est notre projet on va créer des jobs Jenkins au tant qu'on veut pour la partie CI et CD.

C'est a dire sur un projet , nous avons un front angular, un back Java, du coup on va créer les jobs jenkins pour chaque partie

avec un CI / CD.

Comme ça on regroupe les jobs par projet, chaque projet a ces propres Jobs.

Nous avons les jobs géneriques par exemple qui sont utilisés par plusieurs projet ( copie dar,vérification presrequis,.....)

ce type de jobs sont des jobs avec parametres qui vont saisis ou renseigner par l'utilisateur qui va lancer le job.

Nous avons aussi des jobs pour la partie CI,des Jobs pour la partie CD.

Un job simple qui est le freestyle job avant tout chose on doit configurer ces parametre:

Configurer les credentials.

Parametrer /ajouter les plugins necessaires.

Se connecter a Git.

Un developpeur termines ces devs et fait un git push pour pousser son code du local vers le serveur Git

Notre Git va etre lié a notre Jenkins qui va detecter par exemple via webhook qu'un code a ete modifié.

Du coup jenkins va faire un Git clone de la branche pour lancer son build.

Jenkins utilise un repertoire workspace propre a lui pour récupere le code source et faire son build et ces ations.

Une fois terminé , il va tou supprimer pour liberer de l'espace.


Webhooks ?



***************************************Types des jobs******************************

Définir les types des jobs

