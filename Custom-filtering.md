## When to use custom filtering

Sometimes it's needed to pass additional parameters anlong with datatables.net request and filter an `IQueryable` with these parameters' values. DataTables.Queryable supports such functionality too.

For example, we need to pass a value of checkbox with meaning 'OnVacation' and filter persons by this flag.

First you need to add extra parameter to the datatables.net request as described here: ...
```jscript
// client-side code (JavaScript)
```

Then we need to specify custom filter predicate for the DataTables.Queryable request:

```cs
// server-side code (C#)
var checkboxValue = request["onVacation"] == "on";
request.CustomFilterPredicate = p => p.OnVacation == checkboxValue;
```

## Difference between `CustomFilterPredicate` and `GlobalSearchPredicate`

1. `CustomFilterPredicate` will be applied even if global search value is not specified;
1. `CustomFilterPredicate` applied even when columns are non-searchable;
1. `CustomFilterPredicate` does not belong to any column.

The difference can be easily seen on the example how the resulting LINQ query is costructed (pseudocode):

```cs
var queryable = ctx.Persons
   .Where(p => customSearchPredicate(p))              // CustomFilterPredicate 
   .Where(p =>
       p.Name.StartsWith(globalSearchValue)     ||    // GlobalSearchPredicate 
       p.Position.StartsWith(globalSearchValue) ||    // GlobalSearchPredicate 
       p.Office.StartsWith(globalSearchValue)         // GlobalSearchPredicate
   );       
```

As you can see the `CustomFilterPredicate` applied first and foremost.