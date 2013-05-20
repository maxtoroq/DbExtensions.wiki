SqlSet is a class designed to build and optionally execute SQL queries. It's a LINQ inspired query API that uses SQL instead of lambda expressions.

Let's take a look at the first example:

```csharp
DbConnection conn = Database.CreateConnection("name=Northwind");
SqlSet<Product> products = new SqlSet<Product>(new SqlBuilder("SELECT * FROM Products"), conn); 
```

SqlSet is constructed with a defining query, a database connection and optionally a result type. The above code uses the generic `SqlSet<TResult>`. There is also a non-generic `SqlSet` (inherited by `SqlSet<TResult>`) which is useful when you don't know the type you are mapping to until runtime, or when you don't need to execute and just want to build a query, and get back a `SqlBuilder` representation of it.

An alternative way to create an instance is using the Set extension method:

```csharp
SqlSet<Product> products = conn.Set<Product>(new SqlBuilder("SELECT * FROM Products")); 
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

## This article is not finished