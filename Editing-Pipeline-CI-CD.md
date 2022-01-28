Nous utilisons les Github Actions pour tester(CI) et déployer(CD) notre projet.

## Continuous Integration (Tests)
L'application comporte plusieurs tests unitaires qui sont lancé grâce a Maven. Ceux-ci sont démarré après chaque push vers n'importe quelle branche du projet. Github informe l'équipe via Discord de l'état des tests. Ceci nous permet de vérifier que tous les tests passent avant de merge vers une branches plus générale.

## Continuous Deployment (Déploiement)
Le déployment se fait vers une machine EC2 AWS avec un serveur Tomcat 9. Lorsqu'un merge est effectué sur la branche main, La pipeline CI est lancée et si elle passe sans erreurs, nous lançons le build du projet sous forme de WAR. Ce WAR est ensuite uploadé sur github sous forme d'artefact pour le garder comme historique. Le script crée ensuite un tunnel vers la machine EC2 via la DMZ sur le port 8080.
Le script utilise ensuite le plugin Tomcat pour déployer le WAR sur le serveur EC2.

Tous les identifiants et clés sont stockés sous forme de secret sur github.

