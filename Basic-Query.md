```json
{
  "server": "openstreet",
  "schema": "public",
  "query": {
    "yollar": {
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


* **Type**

   `table` Used to search the table in the database

* **AddGeometry**
   
   Geometry data is added to the query result



* **Field**

   The fields to be displayed in the query result are specified

* **Find**