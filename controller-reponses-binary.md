**Les réponses binaire**

Cette réponse vous permet de renvoyer un fichier binaire (pdf, zip, Excel, Word, etc ...)

```
$rep = $this->getResponse('binary');
$rep->doDownload = false;
$rep->fileName = 'CheminDuFichier';
return $rep;
```

  * Nom de fichier de sortie
La propriété "outputFileName" vous permet de redéfinir le nom du fichier visible par l'utilisateur, par défaut il prend le nom du fichier de la propriété filename.

  * Téléchargement de fichier
La propriété "doDownload" vous permet de forcer le téléchargement du fichier (true => téléchargement, false => affichage dans le navigateur si possible)

  * Type de contenu

Le système détecte automatiquement le type du fichier. 
Vous pouvez le définir par vous même via la propriété : "mimeType";