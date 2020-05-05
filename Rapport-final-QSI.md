## Sommaire
1. [Contexte du projet](#contexte)
2. [Objectifs du projet](#objectifs)
3. [Gestion de projet](#gestion)
4. [Réalisation technique](#realisation)
  <br>4.1. [Réalisation](#real)
  <br>4.2. [Qualité de code](#quality)
  <br>4.3. [Intégration](#integration)
  <br>4.4. [Exploitation et Infrastructure](#exploit)
5. [Bilan du projet](#bilan)

## <a id="contexte"></a>Contexte du projet

Dans le cadre de la réalisation de sa plateforme de cours à distance, l'entreprise Not-Only-A-School à pris la decision de répartir la charge de réalisation sur différentes ESN. L'entreprise MIAGE-IT, spécialiste de la réalisation de projets WEB à été chargée de la conception d'une API chargée de fournir un service d'insertion et de consultation de cours. MIAGE-IT, après étude du besoin et de la charge de travail, à décidé d'affecter trois personnes à la réalisation de cette API. 

 - **Adrien Deblock** : Chargé de l'OPS
 - **Valentin Tartare** : Chargé de la chefferie de projet technique
 - **Axel Coeuret** : Chargé de l'analyse et de la programmation de la solution

L’équipe de réalisation n'a eu aucun compte à rendre au client directement puisqu'une équipe DSI à été désignée comme coordinateurs. Lors de la phase de conception, il a été établi que notre équipe serait dépendante d'un service de gestion des droits auprès duquel nous devions authentifier l'accès à nos routes. 

## <a id="objectifs"></a>Objectifs du projet

Dans le cadre de la réalisation des services, nous devions répondre aux Users Stories établies dans la documentation du projet No School suivantes : 

 - En tant que « administrateur », je peux créer un parcours de formation, dans le but d’ajouter une formation 
 - En tant que « administrateur », je peux créer un module de formation, dans le but d’ajouter un module à un parcours de formation existant 
 - En tant que « professeur », je peux créer un cours, dans le but d’ajouter un cours à un module de formation existant 
 -  En tant que « étudiant », je peux consulter les parcours, module et cours, afin de suivre un cours

Nous nous sommes également rendu disponibles pour ajouter certaines fonctionnalités plus spécifiques pour les utilisateurs de nos services

## <a id="gestion"></a>Gestion de projet

Afin de gérer ce projet, nous avons décider de fonctionner en agilité et avons adapté la méthodologie pour qu'elle corresponde à notre typologie de projet. En effet, la taille réduite de l'équipe et la taille relativement petite du projet nous à permis d'ajouter des ticket techniques et d'ajuster certains tickets sans pour autant effectuer des itérations. Nous avons donc crée un système de ticketing sur Jira afin que chacun ai connaissance de l'avancement et le domaine d'étude de chacun. 

(Image du Jira)

En plus des weekly meeting mis en place par l'équipe DSI, nous effectuions des weekly meetings juste après la rencontre précédemment citée afin de nous ajuster sur les objectifs pris lors de cette réunion. 
<img class="discord channel"
     src="https://zupimages.net/viewer.php?id=20/19/6sq2.png"
     alt="Discord, notre outil de communication privilégié">

Nous avons également mis en place un suivi plus approfondi pour les sujets jugés à risques avec des rencontres plus nombreuses afin d'établir les blocages et les régler promptement. Nous avons effectué ces rencontres sur Messenger ou Discord lorsque cela était nécessaire. 

## <a id="realisation"></a>Réalisation technique
### <a id="real"></a>Réalisation

Afin de réaliser l'API de gestion des cours, nous avons opté pour la réalisation d'une API écrite en ReasonML et compilé en Javascript avec Bucklescript et NPM pour gestionnaire de dépendance. La réalisation initialement prévue en s'abstrayant des controllers grâce à GraphQL étant trop mal connue par notre équipe, nous nous sommes orientés vers une solution REST classique. 

Nous nous sommes aidés de certaines librairies afin de réaliser cette API, notamment express pour la réalisation des controllers ou bien encore Knex pour simplifier les transactions avec la Base de données. Nous avions le choix entre plusieurs SGBD mais l'implémentation de notre stack technique ne nous imposant pas de choix particulier, nous avons choisi d'utiliser MySQL puisque gratuite et bien connue de nos équipes.

Nous avons rencontré quelques problématiques au niveau de l'intégration, notamment du fait que certaines équipes étaient en retard sur leur travail et ne permettait pas un intégration optimale de nos fonctionnalités. En effet, l'intégration des rôles sur nos routes est resté en attente d'intégration car la route d'élévation de droit coté API d'authentification n'existait pas. Nous avons donc décidé de patienter afin de ne pas complètement bloquer les équipes devant se servir de notre API et ne disposant pas des tokens nécessaires au fonctionnement authentifié de notre API.

 ### <a id="quality"></a>Qualité du code

Afin de nous assurer de la pérennité et la non régression de nos routes, nous avons décidé de mettre en place des tests d'intégration nous assurant que les codes de retour, que le format de retour et que le contenu de la réponse correspondent à ce qui est attendu. Pour ce faire, nous avons décidé d'utiliser les collections de tests d'intégration de Postman.
<img class="postman"
     src="https://r00t4bl3.com/uploads/postman-295a12547c5f7c3320143dd0dbe54084.png"
     alt="Postman nous a permi de réaliser nos tests en toute simplicité">

 ### <a id="integration"></a>Intégration
 ### <a id="exploit"></a>Exploitation et Infrastructure
## <a id="bilan"></a>Bilan du projet
