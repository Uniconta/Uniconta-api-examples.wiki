When querying using the CrudAPI it is possible to to filtering of results as well. The filters used by Uniconta's API is called `PropValuePair`s and are used like this:

### Simple filtering
Simple filtering in the Uniconta API can be done by using the `PropValuePair.GenerateWhereElement` method, providing the field and a value as well as how they should be compared.

"AND" statements can be created by adding multiple `PropValuePairs` to the filters.
``` C#
var filters = new List<PropValuePair>();
filters.Add(PropValuePair.GenereteWhereElement("Account", "1003", compareOperator.Equal));

var result = await crudAPI.Query<DebtorClient>(filters);
```

### "OR" statements and NULL checks
Regular SQL can be used by utilizing the `PropValuePair.GenerateWhere` method for creating more advanced queries such as "OR" and NULL checks
``` C#
var filters = new List<PropValuePair>();
filters.Add(PropValuePair.GenereteWhere("Address1 = NULL OR Account = \"1003\""));

var result = await crudAPI.Query<DebtorClient>(filters);
```

### Sorting results
The results of a query can be ordered by adding a `PropValuePair.GenerateOrderByElement` to the filters list. This takes the field which the result will be ordered by and a boolean indicating if its in desceding order `false` meaning ascending.
```C#
List<PropValuePair> filters = new List<PropValuePair>();
filter.Add(PropValuePair.GenereteOrderByElement("Account", false));

var result= await crudAPI.Query<DebtorClient>(filters);
```