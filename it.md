00:02:15,840 --> 00:02:26,300 [Donatien]
OK, les types. Et pour ce sujet, bon, peut-être t'as pas suivi, mais en fait, euh, du coup, tu sais bien qu'on est actuellement sur Postgre. On est d'accord ? 

00:02:26,320 --> 00:02:26,980 [Anouar (moi)]
Oui, oui. Oui, oui. 

00:02:27,360 --> 00:02:34,700 [Donatien]
Ouais. Et donc, du coup, on doit-- en fait, la partie, la base Postgre, en fait, n'est, euh, ne supporte pas du, euh, 

00:02:35,840 --> 00:02:50,120 [Donatien]
du T2. OK ? Euh, parce qu'on est, on a des, on a des données C4, euh, du coup, sur le, sur le, sur la base. Et, euh, l'idée, c'était de basculer sur du SQL Server, euh, justement pour, euh, 

00:02:51,880 --> 00:03:13,500 [Donatien]
parce que la SQL Server, c'est ce qui est recommandé, euh, par notre, notre sécurité. Et l'idée, c'était de, de, de faire la bascule. Et, euh, du coup, bon, ça va, ça va avoir des impacts. Donc, il faut justement revoir un peu tous les scripts, en fait, qui sont là actuellement sur, euh, la partie, euh, la partie Postgre. Et, euh, 

00:03:14,900 --> 00:03:18,220 [Donatien]
du coup, ben les migrer sur la-- parce que les syntaxes sont- 

00:03:18,640 --> 00:03:19,420 [Anouar (moi)]
Oui, sont différents 

00:03:19,420 --> 00:03:54,300 [Donatien]
...sont différents. Donc, il faut justement commencer. Donc, les, la livraison des serveurs, euh, va potentiellement se faire peut-être, on va dire, euh, à la fin peut-être de cette semaine. Donc, il y a un DBA qui, qui va nous être attribué, où on doit en fait définir un peu la stratégie, euh, le temps, bandwidth et tout ça. Donc, c'est, c'est quelque chose que je vais te laisser un peu, un peu suivre. Donc, je pense que t'es dans, t'es dans la boucle, hein, des, des, des différents, euh, des différents échanges. [sonnerie] Normalement, je sais pas si t'as vu les mails passés. 

00:03:55,440 --> 00:03:56,380 [Anouar (moi)]
Euh, oui, oui, oui. 

00:03:57,560 --> 00:03:59,640 [Donatien]
Euh, ouais, juste un instant, je vais... 

00:04:03,300 --> 00:04:07,180 [Anouar (moi)]
Oui, juste de mon côté, donc je, je vais, je vais vérifier, en fait, les- 

00:04:08,520 --> 00:04:08,680 [Donatien]
Ouais 

00:04:08,680 --> 00:04:11,360 [Anouar (moi)]
...donc les, les, les accès, tout ça. 

00:04:12,320 --> 00:04:17,640 [Donatien]
Donc, euh, par exemple, euh, ouais, tu vas voir qu'ici, bon, tu t'es mis dans la boucle. Euh, 

00:04:19,300 --> 00:04:30,700 [Donatien]
en fait, on doit préparer d'abord une liste de courses au DBA sur les tables qu'on a, qu'on doit migrer. Donc, euh, actuellement, on a-- je pense que tu as accès à, aux bases de données ou pas ? 

00:04:30,700 --> 00:04:42,160 [Anouar (moi)]
Euh, oui, pour le PostgreSQL, oui. Euh, bon, juste, laisse-moi un peu de temps juste pour vérifier. Normalement, t'as, t'as une réunion à 11 heures. C'est ça ? 

00:04:42,200 --> 00:04:46,480 [Donatien]
Euh, oui, oui, mais après, tu peux, tu peux vérifier en off tranquillement. Si t'as pas les accès- 

00:04:46,740 --> 00:04:49,460 [Anouar (moi)]
Je, je vérifie et je reviens vers toi. D'accord. 

00:04:49,960 --> 00:04:58,820 [Donatien]
Ouais, tu demanderas à Manel, mais l'idée, c'est de, de, de lister un peu les schémas qu'on a sur Postgre, les tables, on va dire tout ça. Euh- 

00:04:58,920 --> 00:04:59,220 [Anouar (moi)]
D'accord 

00:04:59,220 --> 00:05:29,220 [Donatien]
...et par, on va dire, de par ça, on va le fournir au DBA qui va nous aider à faire la migration, notamment des données sur, sur les nouvelles bases, en fait. Donc, en fait, il faut aussi qu'on définisse une stratégie, euh, de migration, euh, avec le DBA, euh, parce qu'il va faire prendre les données de la, de la Postgre pour la basculer sur la, sur la MS SQL. Donc, principalement, c'est, c'est quelque chose que je vais te demander de suivre, euh, pour qu'on puisse, euh, 

00:05:30,280 --> 00:05:33,980 [Donatien]
réussir à, à le faire, euh, correctement. OK ? 

00:05:34,480 --> 00:05:36,020 [Anouar (moi)]
D'accord, ça marche. 

00:05:37,540 --> 00:06:10,780 [Donatien]
Donc, ouais, c'est, c'est, on va dire, c'est, c'est quelque chose que je voulais que tu, tu comprennes parce que, on va dire, on, on, on espère pouvoir, euh, on va dire, si les bases sont livrées, on va dire, d'ici là, euh, si on arrive à migrer les données, l'idée, c'est de, de pouvoir, euh, faire les, les déploiements sur les environnements hors prod, donc dev, int et, et préprod, euh, peut-être d'ici la fin de l'année, quoi, tu vois. Mais la prod, ça sera plus le plan pour l'année prochaine. Donc, c'est plus aussi d'étudier si justement, euh, 

00:06:11,840 --> 00:06:28,640 [Donatien]
en changeant de script et tout, est-ce que ça a des, ça a des régressions ou pas du tout, ou ça fonctionne plutôt bien. C'est de mesurer aussi la, la performance, si avec le changement de base de données, est-ce qu'on est, euh, est-ce qu'on n'a pas de soucis particuliers, quoi. 

00:06:29,900 --> 00:06:31,400 [Anouar (moi)]
D'accord, oui, je comprends, oui. 

00:06:33,100 --> 00:06:48,500 [Donatien]
Donc, euh, voilà, bon, c'est principalement ça, mais bon, euh, une fois que les bases seront livrées et tout, bon, euh, on va, on va suivre au fur et à mesure, mais bon, je voulais te briefer sur ça, euh, pour que tu saches que, bon, je, j'aurais aimé que, que tu nous aides à, à t'en occuper. 

00:06:49,580 --> 00:06:50,700 [Anouar (moi)]
D'accord, ça marche. 

00:06:51,300 --> 00:06:51,540 [Donatien]
Mmh. 

00:06:52,580 --> 00:07:03,980 [Donatien]
Euh, après, par la suite, pour le côté legal, j'aurai un truc à voir avec toi pour te montrer un truc, mais ça, on pourra voir après. Euh, y a pas, y a pas d'urgence. Je te, je te contacterai après pour te, pour te montrer. 

00:07:04,600 --> 00:07:07,540 [Anouar (moi)]
D'accord, donc je commence à regarder ça. D'accord. 
