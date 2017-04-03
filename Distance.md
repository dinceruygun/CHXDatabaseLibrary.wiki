```json
{
  "server": "test",
  "schema": "public",
  "query": {
    "my_spatial_table": {
      "type": "table",
      "addgeometry": true,
      "field": [
        "objectid",
        "adaparsel",
        "alan"
      ],
      "geo_shape": {
        "location": {
          "shape": {
            "type": "Point",
            "coordinates": [
              515458.256064797,
              4585609.61491352
            ]
          },
          "relation": "distance",
          "distance": 20
        }
      }
    }
  }
}
```