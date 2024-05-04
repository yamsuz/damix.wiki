**Les réponses Redirection**

Cette réponse vous permet d'effectuer une redirection interne à l'application.

Les paramètres sont passés en GET via la fonction php "header('Location ...')"

  * string $selecteur : vous permet de définir le sélecteur qui sera appelé
  * array $params : vous permet de définir les paramètres qui seront passé
  * bool $temporary : vous permet de stipuler au navigateur si la redirection est permanente ou temporaire. Par défaut : la réponse est temporaire.
  * string $anchor : vous permet de définir une ancre.


