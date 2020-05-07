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

 - **Adrien Deblock** : Chargé de l'OPS et du développement de la solution
 - **Valentin Tartare** : Chargé de la chefferie de projet technique et du développement de la solution
 - **Axel Coeuret** : Chargé de l’émission de message RabbitMQ

L’équipe de réalisation n'a eu aucun compte à rendre au client directement puisqu'une équipe DSI à été désignée comme coordinateurs. Lors de la phase de conception, il a été établi que notre équipe serait dépendante d'un service de gestion des droits auprès duquel nous devions authentifier l'accès à nos routes. 

## <a id="objectifs"></a>Objectifs du projet

Dans le cadre de la réalisation des services, nous devions répondre aux Users Stories établies dans la documentation du projet No School suivantes : 

 - En tant que « administrateur », je peux créer un parcours de formation, dans le but d’ajouter une formation 
 - En tant que « administrateur », je peux créer un module de formation, dans le but d’ajouter un module à un parcours de formation existant 
 - En tant que « professeur », je peux créer un cours, dans le but d’ajouter un cours à un module de formation existant 
 -  En tant que « étudiant », je peux consulter les parcours, module et cours, afin de suivre un cours

Nous nous sommes également rendu disponibles pour ajouter certaines fonctionnalités plus spécifiques pour les utilisateurs de nos services et avons comme spécifié crée une insertion de message dans un broker de message RabbitMQ.

## <a id="gestion"></a>Gestion de projet

Afin de gérer ce projet, nous avons décider de fonctionner en agilité et avons adapté la méthodologie pour qu'elle corresponde à notre typologie de projet. En effet, la taille réduite de l'équipe et la taille relativement petite du projet nous à permis d'ajouter des ticket techniques et d'ajuster certains tickets sans pour autant effectuer des itérations. Nous avons donc crée un système de ticketing sur Trello afin que chacun ai connaissance de l'avancement et le domaine d'étude de chacun. 

<img class="Trello"
     src="https://zupimages.net/up/20/19/7yyd.png"
     alt="">

En plus des weekly meeting mis en place par l'équipe DSI, nous effectuions des weekly meetings juste après la rencontre précédemment citée afin de nous ajuster sur les objectifs pris lors de cette réunion. 

<img class="discord channel"
     src="https://www.zupimages.net/up/20/19/6sq2.png"
     alt="Discord, notre outil de communication privilégié">

Nous avons également mis en place un suivi plus approfondi pour les sujets jugés à risques avec des rencontres plus nombreuses afin d'établir les blocages et les régler promptement. Nous avons effectué ces rencontres sur Messenger ou Discord lorsque cela était nécessaire. 

## <a id="realisation"></a>Réalisation technique
### <a id="real"></a>Réalisation

Afin de réaliser l'API de gestion des cours, nous avons opté pour la réalisation d'une API écrite en ReasonML et compilé en Javascript avec Bucklescript et NPM pour gestionnaire de dépendance. La réalisation initialement prévue en s'abstrayant des controllers grâce à GraphQL étant trop mal connue par notre équipe, nous nous sommes orientés vers une solution REST classique. 

Nous nous sommes aidés de certaines librairies afin de réaliser cette API, notamment express pour la réalisation des controllers ou bien encore Knex pour simplifier les transactions avec la Base de données. Nous avions le choix entre plusieurs SGBD mais l'implémentation de notre stack technique ne nous imposant pas de choix particulier, nous avons choisi d'utiliser MySQL puisque gratuite et bien connue de nos équipes.

Nous avons rencontré quelques problématiques au niveau de l'intégration, notamment du fait que certaines équipes étaient en retard sur leur travail et ne permettait pas un intégration optimale de nos fonctionnalités. En effet, l'intégration des rôles sur nos routes est resté en attente d'intégration car la route d'élévation de droit coté API d'authentification n'existait pas. Nous avons donc décidé de patienter afin de ne pas complètement bloquer les équipes devant se servir de notre API et ne disposant pas des tokens nécessaires au fonctionnement authentifié de notre API.

 ### <a id="quality"></a>Qualité du code

Afin d'assurer nos développements et de les versionner correctement, nous avons décidé de nous baser sur la méthodologie Git Flow et nous sommes appuyés sur la norme de rédaction de commit Karma. Nous n'avons pas poussé la méthodologie a son maximum puisque le projet était relativement court et nous n'étions pas nombreux à travailler dessus. Néanmoins, nous avons tenu a différencier nos features impactantes dans des branches distinctes afin de ne pas impacter le travail des autres développeurs.

<img class="discord channel"
     src="https://zupimages.net/up/20/19/l6mw.png"
     alt="Discord, notre outil de communication privilégié">

Afin de nous assurer de la pérennité et la non régression de nos routes, nous avons décidé de mettre en place des tests d'intégration nous assurant que les codes de retour, que le format de retour et que le contenu de la réponse correspondent à ce qui est attendu. Pour ce faire, nous avons décidé d'utiliser les collections de tests d'intégration de Postman.
<img class="postman"
     src="https://r00t4bl3.com/uploads/postman-295a12547c5f7c3320143dd0dbe54084.png"
     alt="Postman nous a permis de réaliser nos tests en toute simplicité">
En effet, ces tests se prêtaient parfaitement à une inclusion à un pipeline d'intégration continue et nous permettait de les réaliser dans un langage connu, soit le Javascript. Les tests sont ensuite externalisés dans un fichier json nous permettant de recréer ces tests n'importe ou, dans un postman client aussi bien que dans une brique postman containérisée. 

Afin d'assurer la qualité de code, nous avons également effectué de la relecture par les pairs, nous permettant de nous assurer que le code était correct et qu'aucune erreur ne s'y était glissée par inattention. Nous avons également mis en place un process de déploiement continu nous permettant de vérifier automatiquement le code poussé. Ce pipeline faisant également parti de la qualité mise en place sur le projet sera détaillé dans la prochaine partie. 

 ### <a id="integration"></a>Intégration

Le choix de l’intégration ayant été largement conditionné par les problèmes techniques, nous nous sommes tourné vers la solution de GitLab nous permettant de lancer un job de déploiement. En effet, celle ci nous permettant de nous baser sur des conteneurs docker nous à très largement simplifié la tache et nous a permis de contourner les problèmes apporté par d'autres système de CI.

<img class="CI gitlab"
     src="https://zupimages.net/up/20/19/wz0a.png"
     alt="">

Notre CI se compose de 5 étapes : 

- Une étape de build afin de s'assurer de la compilation du code poussé lors de nos développements. 
- Une étape de déploiement sur un serveur de pré-production.
- Le lancement des tests d'intégration POSTMAN
- La poussée du code sur Github afin de le rendre disponible à l'organisation
- Finalement, le déploiement sur un serveur de production.

Etant donné la forte sollicitation de notre API, notre objectif était de maintenir un service viable sans discontinuitée.
Nous avons donc décidé de créer ce pipeline de la sorte afin de disposer d'un environnement de recette sur lequel exécuter nos tests d’intégration qui valident de manière globale si il n'y a pas eu de régression et si le code devant être déployé est viable pour la production. Nous avons également distingué nos branches afin de ne pas déployer de travaux en cours ou des features non-intégrées au tronc commun (Qui ici était la branche master).


 ### <a id="exploit"></a>Exploitation et Infrastructure

Notre équipe ayant eu le choix de l'infrastructure de déploiement, nous nous sommes tourné vers une solution d’hébergement IaaS avec le provider de solution cloud d'Amazon, Amazon Web Services. 

<img class="aws"
     src="https://a0.awsstatic.com/libra-css/images/logos/aws_logo_smile_1200x630.png"
     alt="">

Notre choix c'est tourné vers ce provider pour des raisons d'habitude et de connaissance puisque notre DevOPS était familier avec les offres cloud de AWS. Cela nous a permis de faire tourner notre API sans coûts de maintien de l'infrastructure et nous a également permis d'avoir le contrôle total de notre infrastructure. Afin de garantir une stabilité dans nos environnements, nous avons utilisé deux serveurs AWS servant à la production et la préproduction. 

Nous souhaitions également disposer d'une liberté totale au niveau du déploiement de notre solution. En effet, nous avons mis en place une stack Docker afin d'être en mesure de déployer notre application sur de multiples environnements sans soucis de dépendances. 

<img class="docker"
     src="https://humancoders-formations.s3.amazonaws.com/uploads/course/logo/75/formation-docker.png"
     alt="">

Nous avons donc mis en place une brique docker pour l'API ainsi que pour la base de données et déployons nos deux containers à l'aide d'un fichier docker-compose. 

## <a id="bilan"></a>Bilan du projet

Après la fin de ses quatre mois pour développer le projet. Nous avons pu monter en compétence sur plusieurs points. 
D'une part au niveau technologique, effectivement, nous avons prit connaissance d'un nouveau langage de programmation qui est ReasonML. Nous avons pu, grâce à ça, apprendre à chercher par nous même des solutions, mais également à discuter avec la communauté qui est très présente, notamment sur Discord. 

Nous avons aussi appris à gérer nos moments de blocage, comme par exemple, au niveau de la CI, nous avons réussit à contourner les problèmes pour trouver des solutions adaptés.

D'une autre part, chacun de nous a pu prendre part au projet en ayant un rôle bien précis. Ce qui nous a permit de nous d'être chacun autonome mais également d'avoir une part de responsabilité au sein de ce projet comme si nous étions à même une entreprise. 

Enfin, nous avons appris au niveau des relations humaines, nous avons eux certains moments critiques pendant le projet que nous avons su gérer avec parcimonie.