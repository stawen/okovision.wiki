### Pré-requis

Vous devez tout d'abord vous créez un compte chez hostinger : www.hostinger.com

### Creation d'un espace gratuit

Choisissez l'offre gratuite
![](http://okovision.dronek.com/wiki/hostinger/host-0010.png)

Ensuite, vous devez definir le nom de votre sous-domaine (c'est par quelle url vous allez y acceder). Dans l'exemple j'ai mis demo-okovision, j'accederai à l'application par l'url http://demo-okovision.esy.es

![](http://okovision.dronek.com/wiki/hostinger/host-0020.png)

Soit vous saisissez le mot de passe, soit vous le generer. Pensez a le noter quelque part il pourra vous etre utile. Pour l'installation d'Okovision, il ne sera pas utilisé.

![](http://okovision.dronek.com/wiki/hostinger/host-0030.png)

Cliquez sur continuer pour finaliser la création de votre sous-domaine

Vous devrez attendre que la creation du sous-domaine soit terminée. Lorsque vous verrez le statut a Actif, le creation sera terminée

![](http://okovision.dronek.com/wiki/hostinger/host-0040.png)

### Installation d'okovision

Aller sur le site des sources d'okovision https://github.com/stawen/okovision
Cliquez sur l'icone entourée en rouge. Cela va mettre en memoire l'url des sources de l'application (utile pour les etapes suivantes)

![](http://okovision.dronek.com/wiki/hostinger/host-0050.png)


Dans sur hostinger, cliquez sur l'icone + et faite "Gerer"

![](http://okovision.dronek.com/wiki/hostinger/host-0070.png)

Aller dans le menu GIT

![](http://okovision.dronek.com/wiki/hostinger/host-0060.png)


Dans le champ "repository adress" vous faites coller (ctrl + v), puis creer.

![](http://okovision.dronek.com/wiki/hostinger/host-0080.png)

Automatiquement vous êtes dans l'espace GIT / Manage repositories, vous cliquez sur DEPLOY

![](http://okovision.dronek.com/wiki/hostinger/host-0090.png)

Vous confirmez

![](http://okovision.dronek.com/wiki/hostinger/host-0100.png)

Lorsque vous voyez succes comme ci-dessous, la copie des fichiers est terminée

![](http://okovision.dronek.com/wiki/hostinger/host-0110.png)

Via le menu de droite, cliquez sur Base de données MySQL

![](http://okovision.dronek.com/wiki/hostinger/host-0120.png)

le numéro uxxxxxx sera différent pour vous, cela est normal il est unique par utilisateur. rajouter oko et usr comme sur l'image ci-dessous. Générer un mot de passe.
Attention, notez bien le nom de la base, le nom de l'utilisateur Mysql et son mot de passe, nous en auront besoin juste après.

![](http://okovision.dronek.com/wiki/hostinger/host-0130.png)

Apres avoir cliquez sur "Creer" vous devez voir cela, la liste des bases de données

![](http://okovision.dronek.com/wiki/hostinger/host-0140.png)

Dans le fils d'ariane en haut de la page du tableau de bord, vous pouvez voir l'url de connexion 

![](http://okovision.dronek.com/wiki/hostinger/host-0150.png)

Saisissez la dans votre navigateur

![](http://okovision.dronek.com/wiki/hostinger/host-0160.png)

Si tout va bien, le setup d'okovision se lance.
Vous devez saisir les informations demandées (le nom du serveur de la base = hote Mysql, la nom de la base de données, l'utilisateur et le mot de passe)


![](http://okovision.dronek.com/wiki/hostinger/host-0170.png)

Cliquez sur tester, et si okovision vous dit OK, alors vous pouvez terminer le setup et vous rendre sur [la page de configuration](https://github.com/stawen/okovision/wiki/3.1.-Setup---installation)
