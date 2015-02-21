The main purpose of Poco.Sql is to help you generate your SQL statements easily and in an automated fashion and match your app business model. Poco.Sql has an extention method to help you turn your object to SQL.

To start generating SQL statements from plain objects, first include the `Poco.Sql.Extensions` namespace:

    using Poco.Sql.Extensions;

After including the Extensions namespace you can access the `PocoSql()` method from any object, which will return an instance of the [`QueryBuilder`](https://github.com/developer82/Poco.Sql/blob/master/poco.sql/QueryBuilder.cs) class:

    myObject.PocoSql()

The following are examples of generating all CRUD statements:

    myObject.PocoSql().Select().ToString();
    myObject.PocoSql().Insert().ToString();
    myObject.PocoSql().Update().ToString();
    myObject.PocoSql().Delete().ToString();

For more information read about:

* [Configuration](https://github.com/developer82/Poco.Sql/wiki/Configuration)
* [Object Mapping](https://github.com/developer82/Poco.Sql/wiki/Object-Mapping)