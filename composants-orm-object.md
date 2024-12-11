# ORM


L'orm vous permet de générer les requêtes suivantes en utilisant directement les objets prévus à cet effet
  * [[Création d'une table|composants-orm-object-create]]
  * [[Modification d'une table|composants-orm-object-alter]]
  * [[Suppression d'une table|composants-orm-object-drop]]
  * [[Insertion des données|composants-orm-object-insert]]
  * [[Gestion des conditions|composants-orm-object-conditions]]
  * [[Gestion des ordres|composants-orm-object-ordres]]


## Les objets

### OrmBaseFactory

Chaque objet renvoyé par la fonction  get permet de renvoyer un FactoryBase

```
$orm = \damix\engines\orm\Orm::get('[monModule]~[monfichier]' );
```


### getConditions

```
public function getConditions( string $method ) : \damix\engines\orm\conditions\OrmConditions
```
Vous pouvez trouver plus d'information sur les [[Conditions|composants-orm-object-conditions]].

### getConditionsClear

```
public function getConditionsClear( string $method ) : \damix\engines\orm\conditions\OrmConditions
```
Vous pouvez trouver plus d'information sur les [[Conditions|composants-orm-object-conditions]].

### getGroups

```
public function getGroups( string $method ) : \damix\engines\orm\request\structure\OrmGroups
```

Vous pouvez rajouter des groupes lors de l'exécution. 
Attention les groupes ajoutés viennent compléter les groupes de la déclaration du sorm.

Par exemple 

```
$groups = $orm->getGroups('selectgroup');
$groups->clear();
		
$group = new \damix\engines\orm\request\structure\OrmGroup();
$group->setColumnField('{FILM}:idgenre', 'film', 'idgenre');
$groups->add($group);
``` 



### getOrders

```
public function getOrders( string $method ) : \damix\engines\orm\request\structure\OrmOrders
```
Vous pouvez trouver plus d'information sur les [[Ordres|composants-orm-object-ordres]].


### getLimits

```
public function getLimits( string $method ) : \damix\engines\orm\request\structure\OrmLimits
```

### insert

```
public function insert( \damix\engines\orm\OrmBaseRecord $record, bool $ignore = true ) : int
```

### update

```
public function update( \damix\engines\orm\OrmBaseRecord $record ) : int
```

### delete

```
public function delete( mixed $pk = null ) : int
```

### createTable

```
public function createTable(bool $ignore) : bool
```

### dropTable

```
public function dropTable() : bool
```

### createRecord

```
public function createRecord():\damix\engines\orm\OrmBaseRecord;
```


### select
```
public function select():?\damix\engines\databases\DbResultSet
```

Par exemple

```
$orm = \damix\engines\orm\Orm::get('[monModule]~[monfichier]' );
$liste = $orm->select();
foreach( $liste as $record)
{
   \damix\engines\logs\log::dump( $record->film_titre );
}
```

Des alias sont insérés automatiquement lors de l'exécution des requêtes de type select. L'alias prend la forme : [table]_[propriété]

### get
```
public function get($id):\damix\engines\orm\OrmBaseRecord
```
Par exemple : 

```
$orm = \damix\engines\orm\Orm::get('[monModule]~[monfichier]' );

$record = $orm->get('[maValeur]');
	
$montite = $record->titre;
```


## OrmBaseProperties

Une classe de type OrmBaseProperties est créé automatiquement.

vous pouvez héritez de cette classe via des classes métier

Cette classe doit hériter de la classe \[application]\[monModule]\cOrmProperties_[monModule]_[monfichier]
```
declare(strict_types=1);
namespace hello\hello;

\damix\engines\orm\Orm::inc( 'hello~tormfilm' );

class clsfilm
	extends \hello\hello\cOrmProperties_hello_tormfilm
{
	
}
```

### load

Cette fonction permet de charger dans la classe métier les données


```
public function load( mixed $id ) : void
```

### loadrecord

Cette fonction permet de charger dans la classe métier les données

```
public function loadrecord( $record, string $prefix = '' ) : void
```

### save

Cette fonction permet d'enregistrer les données dans la base de données

```
public function save() : bool
```

### delete

Cette fonction permet de supprimer l'enregistrement
```
public function delete( mixed $id ) : bool
```

### deletein
Cette fonction permet de supprimer plusieurs enregistrements
```
public function deletein( array $pk ) : bool
```

### clear
Cette fonction permet de vider la classe métier
```
public function clear() : void
```

### setArrayFormat
Cette fonction permet de charger les données au format de l'utilisateur dans la classe métier

```
public function setArrayFormat( array $params ) : void
```

### getFormatArray

Cette fonction permet de retourner les données au format de l'utilisateur sous forme de tableau
```
public function getFormatArray() : array
```

### getFormatObject
Cette fonction permet de retourner les données au format de l'utilisateur sous forme d'objet
```
public function getFormatObject()
```


### Exemples

```

$params['titre'] = 'Mon nouveau film';

$clsfilm = \damix\core\classes\Classe::get( 'hello~clsfilm' );
if( is_null( $idfilm ) || empty( $idfilm ) )
{
	$clsfilm->clear();
}
else
{
	$clsfilm->load( $idfilm );
}
$clsfilm->setArrayFormat($params);
$clsfilm->save();
$out = $clsfilm->getFormatArray();

```

## OrmBaseStructure

```
$orm = \damix\engines\orm\Orm::getStructure('[monModule]~[monfichier]' );
```

Cet objet vous permet de récuperer la structure la table

