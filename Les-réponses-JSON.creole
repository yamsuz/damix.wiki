**Les réponses JSON**

Génération d'un résultat au format json

la valeur retourné peut être soit un tableau soit un objet (array | object)

```
$rep = $this->getResponse('json');
$out = new monObjet();
$out->tab = array();
$out->tab['param1'] = 'value1';
$rep->data = $out;
return $rep;
```