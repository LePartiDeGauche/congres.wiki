DataBase
========

To update schema we use doctrine-migration,
Don't use 

    app/console doctrine:schema:update

to update your schema,
instead, use : 

    app/console doctrine:migration:diff

and 

    app/console doctrine:migration:migrate

Push only migrations class that does not break the production schema !

Be extra careful if you want to rename an entity / table / column.
The migration script must rename the existing column and not create an new one.

If you change a relation between table, you must write yourself the migration script from the previous database, to avoid data lost. (example : From manytomany to OneToMany-IntermediateEntity-ManyToOne)


