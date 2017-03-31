* **URL**

   http://127.0.0.1:1453/api/settings/adddatabase

* **Method:**
  
   `POST`
  

* **Data**

```json
{
  "name": "test",
  "type" : "PostgreSql",
  "parameters" : {
    "Server":"127.0.0.1",
    "Port": "5432",
    "Database": "test",
    "User Id": "postgres",
    "Password": "****"
  }
}
```

* **Success Response**