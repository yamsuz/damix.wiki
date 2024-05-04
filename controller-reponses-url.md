**Les réponses URL**

Cette réponse vous permet d'effectuer une redirection sur un site extérieur

Les paramètres sont passés dans l'URL avec la méthode GET

```
$rep = $this->getResponse('redirecturl');	
$rep->url = 'URL Externe';
$rep->params = array( 'param1' => 'value1', 'param2' => 'value2' );	
return $rep;
```