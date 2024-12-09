**L'authentification

#Configuration

## Driver DB

Vous devez rajouter 5 tables, pour cela vous rajouter les ormdefines

```
  <define name="ORM_USERS" value="auth~tormusers" class=""/>
  <define name="ORM_SUBJECTS" value="auth~tormaclsubjects" class=""/>
  <define name="ORM_RIGHTS" value="auth~tormaclrights" class=""/>
  <define name="ORM_GROUPS" value="auth~tormaclgroups" class=""/>
  <define name="ORM_USERS_GROUPS" value="auth~tormaclusersgroups" class=""/>
```

N'oubliez pas de jouer votre script de [[création des tables|script|]]
