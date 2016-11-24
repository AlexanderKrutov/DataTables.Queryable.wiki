# Wanna to see how DataTables.Queryable helps to reduce boilerplate code?

## Before using DataTables.Queryable

Usually, if you use [datatables.net](https://datatables.net/) on a client side, your server-side code looks like this:

```
```

First you need to parse an incoming request and extract query parameters from it, like search string, columns ordering info, ordering direction, page number and etc.

Then you have to construct a query with tons of similar `if...else` constructions:

```cs

```

Finally, you need to execute the constructed query and get results:

```
```

But wait, what if you need to query data from another table with different model type and different properties?.. 

YOU HAVE TO WRITE SIMILAR CODE AGAIN.

It is a endless headpain, right?

## After using DataTables.Queryable

Everything you need is a couple of lines:

```cs
var request = new DataTablesRequest<Person>(Request.QueryString);
using (var ctx = new DatabaseContext())
{
    var persons = ctx.Persons.ToPagedList(request);
    return JsonDataTable(persons);
}
```

_Spend more time to write the business logic and enjoy!_