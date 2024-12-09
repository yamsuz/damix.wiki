**ORM - Modélisation du schéma**


Une méthode statique vous permet de récupérer l'objet héritant de FactoryBase à partir d'un sélecteur ''SORM'' ou ''TORM'' :
```
$orm = \damix\engines\orm\Orm::get('[votreModule]~[monfichier]' );
```

L'utilisation des fichiers XML permet de créer dynamiquement les fichiers orm vous permettant d'interagir avec la BDD.

Deux types de fichier vous permettront de gérer votre base.
  * Torm : Fichier intégrant la structure d'une table
  * Sorm : Fichier intégrant les requêtes SQL de type SELECT


# TORM

Les "torm" sont des fichiers XML permettant de représenter la structure d'une table.

Chaque fichier comporte la structure d'une table.

Le fichier XML s'enregistre dans le dossier du module : [votreModule]/orm/torm/[monfichier].orm.xml


Exemple :
```
<?xml version="1.0" encoding="UTF-8"?>
<orm>
<table name="film" realname="film">
		<record>
			<property name="idfilm" realname="idfilm" datatype="bigint" format="string" locale="video~lclorm.tormfilm.idfilm" default="NULL" unsigned="true" autoincrement="true"/>
			<property name="titre" realname="titre" datatype="varchar" size="255" null="true" locale="video~lclorm.tormfilm.titre" default="NULL" unsigned="false"/>
			<property name="annee" realname="annee" datatype="int" format="string" null="true" locale="video~lclorm.tormfilm.annee" default="NULL" unsigned="true"/>
			<property name="duree" realname="duree" datatype="time" null="true" locale="video~lclorm.tormfilm.duree" default="NULL" unsigned="true"/>
			<property name="resume" realname="resume" datatype="text" null="true" locale="video~lclorm.tormfilm.resume" default="NULL" unsigned="true"/>
			<property name="idgenre" realname="idgenre" datatype="bigint" format="string" null="true" locale="video~lclorm.tormgenre.idgenre" default="NULL" combo="GENRE" unsigned="true"/>
			<property name="sortiesalle" realname="sortiesalle" datatype="bool" null="true" locale="video~lclorm.tormfilm.sortiesalle" default="NULL"/>
			<property name="sortiedate" realname="sortiedate" datatype="date" null="true" locale="video~lclorm.tormfilm.sortiedate" default="NULL"/>
			<property name="interdit" realname="interdit" datatype="enum" enumerate="douze;seize;dixhuit" null="true" locale="video~lclorm.tormfilm.interdit" default="NULL" unsigned="false"/>
		</record>
		<primarykeys>
			<primarykey name="idfilm"/>
		</primarykeys>
		<foreignkeys>
			<foreignkey name="fk_consultant_idgenre" property="idgenre" ref="{GENRE}:idgenre"/>
		</foreignkeys>
		<indexes>
			<index realname="fk_consultant_idgenre" type="index">
				<property name="idgenre"/>
			</index>
		</indexes>
		<triggers/>
		<options>
			<option driver="mariadb" name="engine" value="InnoDB"/>
		</options>
	</table>
</orm>
```

## Defines
Chaque fichier torm doit être enregistré dans le fichier ormdefine : configuration/ormdefines/ormdefines.xml.

```
<?xml version="1.0" encoding="UTF-8"?>
<defines>
    <define name="[MonSelector]" value="[monModule]~[monfichier]" class="[votreModule]~[maClasseMetier]"/>
</defines>
```

Par exemple : 

```
<?xml version="1.0" encoding="UTF-8"?>
<defines>
    <define name="FILM" value="video~tormfilm" class="video~clsfilm"/>
</defines>
```

Cela vous permettra d'utiliser les Orm (torm, sorm) en utilisant uniquement le sélecteur, dans notre exemple FILM.

Le sélecteur dans les fichiers Orm (torm, sorm) doit être entouré par des accolades par exemple : {FILM}

## Options
Les options vous permettent de rajouter des fonctions en fonction de votre base de données. Dans le cas d'une option sur toutes les bases de données, vous pouvez spécifier comme driver : "*"

## Création des tables automatiquement
Un script existe : [[Bdd : Création des tables|script|]]

# SORM

Les "sorm" sont des fichiers XML permettant de représenter les requêtes SQL de type SELECT.

Chaque fichier peut comporter autant de méthode que vous le souhaitez.

Le fichier XML s'enregistre dans le dossier du module : [votreModule]/orm/sorm/[monfichier].orm.xml

Par exemple 
```
<?xml version="1.0" encoding="UTF-8"?>
<compiler version="1.0" driver="orm">
	<factory>
		<method type="select" name="videoliste">
			<display>
				<property ref="{FILM}:idfilm"/>
				<property ref="{FILM}:titre"/>
				<property ref="{FILM}:annee"/>
				<property ref="{FILM}:duree"/>
				<property ref="{FILM}:resume"/>
				<property ref="{FILM}:idgenre"/>
				
				<property ref="{GENRE}:idgenre"/>
				<property ref="{GENRE}:code"/>
			</display>
			<joins>
				<join type="from" ref="{FILM}" />
				
				<join type="join" ref="{GENRE}:idgenre" join="left">
					<condition ref="{GENRE}:idgenre" with="{FILM}:idgenre" />
				</join>
			</joins>
		</method>
		
		<method type="select" name="statfilmacteur">
			<display>
				<property ref="{ACTEUR}:nom"/>
				<property ref="{ACTEUR}:prenom"/>
				
				<function name="sum" alias="acteur_nbfilm">
					<property ref="{ROLE}:idrole"/>
				</function>
				
			</display>
			<joins>
				<join type="from" ref="{ACTEUR}" />
				
				<join type="join" ref="{ROLE}:idacteur" join="left">
					<condition ref="{ROLE}:idacteur" with="{ACTEUR}:idacteur" />
				</join>
			</joins>
			<groupby>
				<property ref="{ROLE}:idrole"/>
			</groupby>
		</method>

		<method type="select" name="videomin">
			<display>
				<function name="min" alias="film_annee">
					<property table="stat" name="annee"/>
				</function>
				
			</display>
			<joins>
				<join type="subrequest" name="ssfilm" selector="[votreModule]~[monfichier]" function="film_anneesubrequest" alias="stat"/>
			</joins>
		</method>
		
		<method type="select" name="film_anneesubrequest">
			<display>
				
				<property ref="{FILM}:annee" alias="annee"/>
				
			</display>
			<joins>
				<join type="from" ref="{FILM}" />
				
				<join type="join" ref="{GENRE}:idgenre" join="left">
					<condition ref="{GENRE}:idgenre" with="{FILM}:idgenre" />
				</join>
			</joins>
		</method>
		
	</factory>
</compiler>
```

## Les objets

### OrmBaseFactory

Chaque objet renvoyé par la fonction  get permet de renvoyer un FactoryBase

```
$orm = \damix\engines\orm\Orm::get('[votreModule]~[monfichier]' );
```

Voici la liste des fonctions disponibles 

### getConditions

```
public function getConditions( string $method ) : \damix\engines\orm\conditions\OrmConditions
```

### getConditionsClear

```
public function getConditionsClear( string $method ) : \damix\engines\orm\conditions\OrmConditions
```

### getGroups

```
public function getGroups( string $method ) : \damix\engines\orm\request\structure\OrmGroups
```

### getOrders

```
public function getOrders( string $method ) : \damix\engines\orm\request\structure\OrmOrders
```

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

### get
```
public function get($id):\damix\engines\orm\OrmBaseRecord
```

## OrmBaseProperties



### load
```
public function load( mixed $id ) : void
```

### loadrecord
```
public function loadrecord( $record, string $prefix = '' ) : void
```

### save
```
public function save() : bool
```

### delete
```
public function delete( mixed $id ) : bool
```

### deletein
```
public function deletein( array $pk ) : bool
```

### clear
```
public function clear() : void
```

### setArrayFormat
```
public function setArrayFormat( array $params ) : void
```

### getFormatArray
```
public function getFormatArray() : array
```

### getFormatObject
```
public function getFormatObject()
```

## OrmBaseStructure

```
$orm = \damix\engines\orm\Orm::getStructure('[votreModule]~[monfichier]' );
```

Cet objet vous permet de récuperer la structure la table