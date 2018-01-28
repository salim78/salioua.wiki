### **Introduction**
Le présent travail consiste à mettre en oeuvre une intégration continue (CI) en utilisant un service web d'hébergement et de gestion de développement de logiciels **(GITHUB)**, un système d'intégration continue **(TARVIS-CI)** et un système de déploiement **(HEROKU)**. cette intégration continue sera appliquée sur une partie d'un projet Maven conçu et développé auparavant en langage Java, pour la création des enveloppes à partir d'un nuage de points, la partie sélectionnée pour ce travail consiste à la création de l'enveloppe Bounding Box pour un nuage de points.
***
### **Information sur le projet**
* GitHub: https://github.com/salim78/salioua
* Travis: https://travis-ci.org/salim78/salioua
* Heroku: j'ai mis une image montrant le déploiement sur Héroku **(Figue-5)**.
***
### **Démarche:**
L'intégration continue objet de ce travail, sera une pipeline qui assure les principales étapes : compiler--> Tester --> Package --> Vérifier --> déployer, les premiers étapes sont assurés par le Travis-CI, alors que le dernier étape est assuré par le Heroku. **Figure-1**

**Figure-1**

![Image Pipline](https://github.com/salim78/salioua/blob/master/images/pipline.png)
***

Comme cité-supra, le travail est effectué autour des trois outils Github, Tarvis-ci et Heroku : 
### GitHub
***
* Pousser le projet dans github.
* Création d'un fichier .travis.yml dans la racine de mon projet, qui sera utilisé comme un fichier de configuration par Travis-ci.
### Tarvis-ci
***
_Travis CI est un logiciel libre d'intégration continue. Il fournit un service en ligne utilisé pour compiler, tester et déployer le code source des logiciels développés, notamment en lien avec le service d'hébergement du code source GitHub. Le logiciel est publié sous licence MIT. Sa configuration s'effectue en YAML._  wikipédia
* Connexion au site https://travis-ci.org/ on utilisant le compte Github.
* Choix de mon répertoire Github liés à mon projet.
* Activation des deux options **_Build Pushed Braches_** et **_Build Pushed Pull Requests_**. comme montré dans la **Figure-2**
***
**Figure-2**

![Image Pipline](https://github.com/salim78/salioua/blob/master/images/Travis.png)
***
* Configuration du Tarvis-ci au travers le fichier .travis.yml. **Figure-3**

***
**Figure-3**

![Fichier Travis-ci.yml](https://github.com/salim78/salimAl/blob/master/images/yml.png)
***
Dans ce fichier de configuration j'ai mis **une condition** : le déploiement se fait uniquement si le push est fait sur la branche master ou bien après un merge sur la branche matser.

### Heroku 
***

* Dans le site https://www.heroku.com/, création d'un nouveau compte.
* Installation d'une version compatible du Heroku Command Line Interface (CLI) (j'ai utiliser version pour la plateforme Windows)
* Connexion au serveur on utilisant l'adresse Email et le mot de passe (un compte Heroku crée dans l'étape 1).
* Création d'une application Heroku qui va recevoir notre code source.
### quelques configuration dans Heroku:
* Huroku offre la possibilité d'un déploiement automatique. Figure1.
* Il propose aussi l'option _"Wait for CI to passe befor deply"_, cette option oblige Huroku de ne pas procéder au déploiement jusqu’à ce que Tarvis-ci termine avec succées les différents étapes _"Build, Test, Package, Verify"_. Figure 4
***
**Figure-4**
![Fichier Travis-ci.yml](https://github.com/salim78/salioua/blob/master/images/heroku.png)
***
***
**Figure-5**
![Fichier Travis-ci.yml](https://github.com/salim78/salioua/blob/master/images/Heruko_Deploy.png)
***

