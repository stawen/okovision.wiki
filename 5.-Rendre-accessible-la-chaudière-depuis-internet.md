## Avec Livebox orange

### Créer un nom de domaine dynamique avec No-ip

Votre livebox (si vous n'avez pas une livebox pro) changed d'adresse ip régulièrement. Cela n'est pas pratique. Alors orange a implémente dans leur box  un plugin permettant d'utiliser le service DynDns.

Tout d'abord, allez sur le site https://www.noip.com/sign-up , creez un compte. Si vous vous appeler DUPOND, vous pouvez demander un nom de domaine dynamique du style "dupond.ddns.net". MAis vous faites comme vous voulez, il faut juste se rappeler du nom de domaine dynamique que vous allez choisir. 
Dans le wiki je le nommerai dupond.ddns.net

et choisissez l'offre gratuite (free sign-up)
Une fois le compte validé et créé, il vous faut paramétrer la livebox

### Configurer la livebox pour le service no-ip

loggez-vous sur votre livebox http://livebox.home/
Aller dans le menu "Configuration avancée"

![](http://okovision.dronek.com/wiki/livebox/forward-0010.png)

puis "DynDNS"

![](http://okovision.dronek.com/wiki/livebox/forward-0020.png)

* Saisissez le nom du domaine que vous avez choisi (ici dupond.ddns.net) 
* Sélectionnez le serice no-ip
* Renseignez votre email et mot de passe que vous avez défini lors de l'inscription sur noip.com

### Repérer l'adresse IP sur votre chaudiere
voir la doc okofen. Je vous conseil de choisir l'option IP statique et pas DHCP sur la chaudière. En effet, dans le cas d'un coupure de courant, la chaudière redémarre + vite que la live box et donc la livebox ne peut pas lui répondre pour lui donner un IP. Il est donc plus simple de fixer l'ip.

Noter l'adresse ip de votre chaudière, c'est du style : 192.168.xxx.xxx

ici le chaudière est PC30 (je le sais car j'ai été voir l'ip directement sur la chaudière)

![](http://okovision.dronek.com/wiki/livebox/forward-0030.png)


### Mise sur internet de votre chaudière (Forwarding de port)

votre nom de domaine dupond.ddns.net pointe sur votre livebox, donc sur rien. Pour rendre accessible votre chaudière à partir de l'adresse <nom>.ddns.net, vous devez indiquez à la livebox de rediriger les flux (venant de l'exterieur) du port 80 de la livebox vers votre chaudière sur le port 80

**Attention**, vous pouvez choisir de mettre n'importe quel port (supérieur à 1024) de la livevox vers le 80, mais si vous avez mis okovision chez hostinger, il est imperative de faire 80 -> 80

Allez sur NAT/PAT

![](http://okovision.dronek.com/wiki/livebox/forward-0040.png)

choisissez le service "web server http"
port interne : 80
port externe : 80
protocole : TCP
appareil : soit il est dans la liste, soit vous saisissez son adresse IP

et vous enregistrez.

![](http://okovision.dronek.com/wiki/livebox/forward-0050.png)
![](http://okovision.dronek.com/wiki/livebox/forward-0060.png)

si tout va bien, il doit apparaître dans la liste des services

![](http://okovision.dronek.com/wiki/livebox/forward-0070.png)

### Tester le bon fonctionnement

Depuis chez vous (votre connexion internet) vous ne pourrez pas tester ce qui vient d'etre mis en place. Par contre, si vous avez un téléphone portable en 3g ou 4g, vous pouvez faire le test.
En allant a l'adresse ddns que vous avez choisi (dans notre exemple dupond.ddns.net) vous devriez voir la page de login de la chaudiere.

![](http://okovision.dronek.com/wiki/livebox/forward-0080.png)

Si tout est OK, dans okovision vous indiquez dans "Informations générales" que l'adresse ip est dupond.ddns.net (ceci est un exemple bien évidement)