****Mise en route****

**Prérequis**
Vous devez installer un serveur Web comme Apache, Nginx, IIS etc ...

Le framework fonctionnant sur Php8.2 minimum.

**Mon Hello World**

Télécharger le framework et déployez le dans le dossier de votre choix que nous nommerons RACINE.

Php doit être accessible depuis votre dossier RACINE, n'oubliez pas de mettre en variable d'environnement.

En mode console (Windows, Linux), positionnez vous dans votre dossier RACINE et lancer la commande 
```
php damix\script\damix.php -a monhelloworld -e appcreate
```

Cette action va créer une application dans RACINE\apps\monhelloworld.

Vous pouvez configurer votre serveur Web afin que le DocumentRoot pointe sur votre dossier RACINE\apps\monhelloworld\www

