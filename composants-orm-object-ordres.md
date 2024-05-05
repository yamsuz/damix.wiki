# ORM - Gestion des ordres 




## Récupérer les ordres 

### getOrdersClear 
La fonction ''getOrdersClear'' de l'objet des orm (FactoryBase) vous permet de récupérer l'ensemble des orders de cette fonction et de vider les ordres précédemment ajouter

Le paramètre ''$name'' permet de récupérer les ordres des sous requêtes.

```
public function getOrdersClear( string $method, string $name = 'default' ) : \damix\engines\orm\request\structure\OrmOrders
```

exemple : 

```
$orm = \damix\engines\orm\Orm::get('[monModule]~[monorm]' );
$c = $orm->getOrdersClear( '[maFonction]' );
```


### getOrders 

La fonction ''getOrders'' de l'objet des orm (FactoryBase) vous permet de récupérer l'ensemble des ordres de cette fonction.

Le paramètre ''$name'' permet de récupérer les ordres des sous requêtes.

```
public function getOrders( string $method, string $name = 'default' ) : \damix\engines\orm\request\structure\OrmOrders
```


exemple : 

```
$orm = \damix\engines\orm\Orm::get('[monModule]~[monorm]' );
$c = $orm->getOrders( '[maFonction]' );
```


## Gestions des Orders 

### clear ###
```
public function clear() : void
```



### addGroupBegin 
```
public function add( OrmOrder $property ) : void
```


exemple 

```
$c = $orm->getOrders();
$ormorder = new \damix\engines\orm\request\structure\OrmOrder();
$ormorder->setColumn( '[maPropriete]' );
$ormorder->setWay(\damix\engines\orm\request\structure\OrmOrderWay::WAY_ASC );
$c->add( $ormorder );

```
