## Overview

SqlSet is a class designed to build and optionally execute SQL queries. It's a LINQ inspired query API that uses SQL instead of lambda expressions.

Let's take a look at the first example:

```csharp
DbConnection conn = Database.CreateConnection("name=Northwind");
SqlSet<Product> products = new SqlSet<Product>(new SqlBuilder("SELECT * FROM Products"), conn); 
```

SqlSet is constructed with a defining query, a database connection and optionally a result type. The above code uses the generic `SqlSet<TResult>`. There is also a non-generic `SqlSet` (inherited by `SqlSet<TResult>`) which is useful when you don't know the type you are mapping to until runtime, or when you don't need to execute and just want to build a query, and get back a `SqlBuilder` representation of it.

An alternative way to create an instance is using the From extension method:

```csharp
SqlSet<Product> products = conn.From<Product>(new SqlBuilder("SELECT * FROM Products")); 
```

What makes SqlSet very easy to use is its LINQ inspired API:

```csharp
bool All(string predicate, params object[] parameters);
bool Any();
bool Any(string predicate, params object[] parameters);
int Count();
int Count(string predicate, params object[] parameters);
TResult First();
TResult First(string predicate, params object[] parameters);
TResult FirstOrDefault();
TResult FirstOrDefault(string predicate, params object[] parameters);
long LongCount();
long LongCount(string predicate, params object[] parameters);
SqlSet<TResult> OrderBy(string columnList, params object[] parameters);
SqlSet<TResult> Select<TResult>(string columnList, params object[] parameters);
SqlSet<TResult> Select<TResult>(Func<IDataRecord, TResult> mapper, string columnList, params object[] parameters);
TResult Single();
TResult Single(string predicate, params object[] parameters);
TResult SingleOrDefault();
TResult SingleOrDefault(string predicate, params object[] parameters);
SqlSet<TResult> Skip(int count);
SqlSet<TResult> Take(int count);
TResult[] ToArray();
List<TResult> ToList();
SqlSet<TResult> Where(string predicate, params object[] parameters);
```

What this API provides is a way to execute the most common queries without having to:
- Write the complete SQL query yourself
- Handle SQL dialtects differences (e.g. pagination)

For instance, to find out if there are any products:

```csharp
bool haveProducts = products.Any();
```

...which executes the following query:

```sql
SELECT (CASE WHEN EXISTS (
        SELECT * FROM Products) THEN 1 ELSE 0 END)
```

Or, to find the number of products:

```csharp
int productCount = products.Count();
```

...which executes:

```sql
SELECT COUNT(*)
FROM (
   SELECT * FROM Products) AS dbex_count
```

SqlSet uses the defining query as a sub-expression in a new query that is created, depending of which method you call.

## Composability
There are methods that in turn return a new SqlSet, like OrderBy and Take:

```csharp
Product[] topFiveWithLeastStock = products
   .OrderBy("UnitsInStock")
   .Take(5)
   .ToArray();
```

...which, against SQL Server, executes:

```sql
SELECT TOP(@p0) *
FROM (
        SELECT * FROM Products) AS dbex_set2
ORDER BY UnitsInStock
-- @p0: Input Int32 (Size = 0) [5]
-- [-1] records affected.
```

...and, against MySQL, executes:

```sql
SELECT *
FROM (
        SELECT * FROM Products) AS dbex_set2
ORDER BY UnitsInStock
LIMIT @p0
-- @p0: Input Int32 (Size = 0) [5]
-- [-1] records affected.
```

Unlike SqlBuilder, SqlSet is **immutable**. If a SqlSet method returns `SqlSet`, it will always be a new instance.

## One API, many RDBMS

The previous example also shows how SqlSet can generate the appropiate SQL, depending on the database connection specified at construction.

## This article is not finished