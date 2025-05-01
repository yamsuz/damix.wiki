**ORM - Fonctions**


# Date
Permet de convertir une propriété en date
```
<function name="date" ref="{FILM}:date">
    <property ref="{FILM}:date"/>
</function>
```

# DateFormat
Permet de formater une date
* 'd' => Jour du mois, sur deux chiffres (avec un zéro initial)
* 'm' => Mois au format numérique, avec zéros initiaux
* 'Y' => Une représentation numérique complète d'une année, au moins 4 chiffres, avec - pour les années av. J.-C.
* 'H' => Heure, au format 24h, avec les zéros initiaux
* 'i' => Minutes avec les zéros initiaux
* 's' => Secondes avec zéros initiaux
```
<function name="dateformat" ref="{FILM}:date">
    <property ref="{FILM}:date"/>
    <raw value="Y-m-d"/>
</function>
```


# Extract
Permet de formater une date

```
<function name="extract" ref="{FILM}:date">
    <property ref="{FILM}:date"/>
    <raw value="month"/>
</function>
```