```json
{
  "server": "test",
  "schema": "public",
  "query": {
    "table1": {
      "type": "table",
      "field": [
        "objectid",
        "name"
      ],
      "find": [
        {
          "table2id": 4,
          "table3id": 5
        },
        {
          "table3id": 4
        }
      ]
    },
    "table2": {
      "type": "table",
      "field": [
        "name => name2"
      ]
    },
    "table3": {
      "type": "table",
      "field": [
        "name => name3"
      ]
    }
  },
  "join": {
    "inner": {
      "table2.objectid": "table1.table2id"
    },
    "left": {
      "table3.objectid": "table1.table3id"
    }
  }
}
```