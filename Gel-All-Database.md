* **URL**

   http://127.0.0.1:1453/api/settings/getalldatabase

* **Method:**
  
   `GET`
  

* **Data**

```json

```

* **Success Response**
```json
{
  "elapsed": "00:00:00.0050456",
  "data": [
    {
      "name": "test",
      "parameters": [
        {
          "Name": "test",
          "Value": "127.0.0.1"
        },
        {
          "Name": "Port",
          "Value": "5432"
        },
        {
          "Name": "Database",
          "Value": "test"
        },
        {
          "Name": "User Id",
          "Value": "postgres"
        },
        {
          "Name": "Password",
          "Value": "****"
        }
      ],
      "type": 1
    }
  ]
}
```