Concernant la migration de Nexus vers JFrog, j’ai pris quelques notes pendant la réunion et j’ai commencé à creuser un peu les solutions proposées.

Sahar, est-ce qu’on peut se prévoir un petit point, peut-être avec Donatien aussi, pour que je comprenne mieux comment se passent les livraisons aujourd’hui, avant de contacter l’équipe JFrog pour la création du repository ?

Et juste une question, on a déjà une Jira pour ce sujet ou j’en crée une ?


------

« En gros, il y a deux solutions qu’on a évoquées pendant la réunion.

La première, c’est la solution cible, qui consiste à migrer vers JFrog et à adapter les jobs MasterDeploy existants.

Et la deuxième, c’est une solution temporaire, qui consiste à déposer les fichiers WAR et ZIP sur un serveur et à créer un job MasterDeploy pour les récupérer.

Il reste juste à définir comment sélectionner le bon fichier en fonction de la version à déployer. »

---

