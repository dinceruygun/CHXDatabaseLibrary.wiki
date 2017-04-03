

```json
{
  "server": "test",
  "schema": "public",
  "query": {
    "tablename": {
      "type": "table",
      "addgeometry": true,
      "field": [
        "objectid",
        "name",
        "ref"
      ],
      "find": [
        {
          "ref": "D550"
        }
      ]
    }
  }
}
```

Query
--------

* **Tablename**

   The table name to be queried is specified

* **Type**

   `table` Used to search the table in the database

* **AddGeometry**
   
   Geometry data is added to the query result

* **Field**

   The fields to be displayed in the query result are specified

* **Find**

  Define query criteria

Additional Criteria
--------
* **Alias**

   Alias can be defined instead of column names

   `
   "field": [
     "column => alias"
   ]
   `

* **Count**

   Only the number of records is displayed as the result of the query

   `"countonly": true`

```json
{
  "server": "test",
  "schema": "public",
  "countonly": true,
  "query": {
    "tablename": {
      "type": "table",
      "addgeometry": true,
      "field": [
        "objectid",
        "name",
        "ref"
      ],
      "find": [
        {
          "ref": "D550"
        }
      ]
    }
  }
}
```


* **Limit**

   `"limit": 10`

```json
{
  "server": "test",
  "schema": "public",
  "limit": 10,
  "query": {
    "tablename": {
      "type": "table",
      "addgeometry": true,
      "field": [
        "objectid",
        "name",
        "ref"
      ],
      "find": [
        {
          "ref": "D550"
        }
      ]
    }
  }
}
```