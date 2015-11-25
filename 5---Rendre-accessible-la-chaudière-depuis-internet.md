## Avec Livebox orange

### Creer un nom de domaine dynamique avec No-ip

Votre livebox (si vous n'avez pas une livebox pro) changed d'adresse ip regulierement. Cela n'est pas pratique. Alors orange a implementé dans leur box  un plugin permettant d'utiliser le service DynDns.

Tout d'abord, allez sur le site https://www.noip.com/sign-up , creez un compte. Si vous vous appeler DUPOND, vous pouvez demander un nom de domaine dynamique du style "dupond.ddns.net". MAis vous faites comme vous voulez, il faut juste se rappeler du nom de domaine dynamique que vous allez choisir. 
Dans le wiki je le nommerai dupond.ddns.net

et choisissez l'offre gratuite (free sign-up)
Une fois le compte validé et créé, il vous faut parametrer la livebox

### Configurer la livebox pour le serice no-ip

loggez-vous sur votre livebox http://livebox.home/
Aller dans le menu "Configuration avancée"

![](http://okovision.dronek.com/wiki/livebox/forward-0010.png)

### Reperer l'adresse IP sur votre chaudiere
voir la doc okofen. Je vous conseil de choisir l'option IP statique et pas DHCP sur la chaudiere. En effet, dans le cas d'un coupure de courant, la chaudiere redemarre + vite que la live box et donc la livebox ne peut pas lui repondre pour lui donner un IP. Il est donc plus simple de fixer l'ip.

Noter l'adresse ip de votre chaudiere, c'est du style : 192.168.xxx.xxx

## Mise sur internet de votre chaudiere (Forwarding de port)

votre nom de domaine <nom>.ddns.net pointe sur votre livebox, donc sur rien. Pour rendre accessible votre chaudiere a partir de l'adresse <nom>.ddns.net, vous devez indiquez à la livebox de rediriger les flux (venant de l'exterieur) du port 80 de la livebox vers votre chaudiere sur le port 80

**Attention**, vous pouvez choisir de mettre n'importe quel port (superieur à 1024) de la livevox vers le 80, mais si vous avez mise okovision chez hostinger, il est imperative de faire 80 -> 80



![](http://okovision.dronek.com/wiki/livebox/forward-0020.png)
![](http://okovision.dronek.com/wiki/livebox/forward-0030.png)
![](http://okovision.dronek.com/wiki/livebox/forward-0040.png)
![](http://okovision.dronek.com/wiki/livebox/forward-0050.png)
![](http://okovision.dronek.com/wiki/livebox/forward-0060.png)
![](http://okovision.dronek.com/wiki/livebox/forward-0070.png)
