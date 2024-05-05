# ORM - Suppression d'une table


## Suppression

```
$drop = new \damix\engines\orm\request\OrmRequestDrop();
$drop->setTable('table1');
$sql = $drop->getSQL();
```