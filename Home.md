Basil Huwart, le 18/12/2023, 2TL1
# TroubleShooting Web Scénario 1
J’ai d’abord lancé tous les postes, le DHCP, resolver et SOA. Ensuite j’ai testé la connectivité DNS avec l’outil Dig depuis le poste client 2.
D’abord un dig du nom de la machine web, en l’occurrence dig www.formation.lab

![Capture d'écran 2023-12-18 133313](https://github.com/bahuwart/Troubleshooting-Web-sc-nario-1/assets/116923453/3ec506bb-d750-419a-a44f-52a0356d80bb)

Ensuite un reverse dig avec la commande dig -x

![Capture d'écran 2023-12-18 133454](https://github.com/bahuwart/Troubleshooting-Web-sc-nario-1/assets/116923453/8c36c2d0-0540-492d-a4e8-bc8039d36ddb)

Le service dns fonctionnait parfaitement.

Ensuite j’ai lancé le poste www mais il manquait des dossiers nécessaires à la configuration du service web. J’ai donc ajouté ces dossiers et activez les modules nécessaires :

`mkdir /etc/apache2/mods-enabled`

`mkdir /etc/apache2/sites-enabled`

`a2enmod mpm_prefork`

`a2enmod authz_core`

`a2enmod dir`

`a2enmod mime`

Le service tourne maintenant, il est donc temps de tester la connectivité entre les postes client et le service web.
Pour ce faire nous testons l’accès à la page web avec l’outil links, on l’utilise en faisant la commande --> links http://www.formation.lab/.
Cependant une erreur s’est affichée :
![Capture d'écran 2023-12-18 134840](https://github.com/bahuwart/Troubleshooting-Web-sc-nario-1/assets/116923453/9a45eb8e-da2a-4fc6-82ca-b870b3484ea7)

Lançons une trace Wireshark entre le poste client et le switch pour voir d’où vient le problème :

![Capture d'écran 2023-12-18 134741](https://github.com/bahuwart/Troubleshooting-Web-sc-nario-1/assets/116923453/08bf1546-ae00-4094-aa0c-e4c58fc4a2d2)

Il semblerait que le problème vienne de la couche transport avec TCP, en effet la connexion ne se fait pas, le flag Syn indique que la connexion a été brutalement arrêtée.

Grâce à l'outil netstat qui permet d'analyser les problèmes lié à TCP, nous allons analyser le problème en profondeur.

![Capture d'écran 2023-12-18 153511](https://github.com/bahuwart/Troubleshooting-Web-sc-nario-1/assets/116923453/a27a1f89-c0c6-47ee-9cff-00c6d495b50c)

Nous voyons que le problème est dû au port qui n'est pas le bon. En effet, sur la Trace Wireshark le poste client essayait de se connecter sur le port 80 or le service web est configuré sur le port 8080. Le service fait des requêtes TCP sur le mauvais port.
L’erreur vient donc du fichier apache2.conf, je modifie la ligne Listen 8080 dans le fichier de configuration en la changeant par Listen 80.
Maintenant tout fonctionne parfaitement. (j’ai aussi modifié le code de index.html pour avoir une page plus simple) 

![Capture d'écran 2023-12-18 145714](https://github.com/bahuwart/Troubleshooting-Web-sc-nario-1/assets/116923453/709b24eb-1c13-4fb8-a480-4f858ff53fcc)
