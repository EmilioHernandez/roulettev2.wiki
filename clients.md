# Listado de clientes [Ir a Gestión de Clientes](./customer-services)

## Url de la petición
http://v2.api.roulette.dotworkers.com/api/client/all

## Encabezados (Headers)
|key     | value   | 
|:------------|:---------------|
|Accept| application/json | 
|Authorization| Bearer token-suministrado|
|Content-Type| application/json|

## Tipo de petición
GET

## Respuesta (OK)
```json
{  
   "Dotworkers":{  
      "header":{  
         "author":".dev SPACE",
         "status":200,
         "description":"OK",
         "timestamp":1516115028
      },
      "content":{  
         "clients":[  
            {  
               "id":19,
               "name":"First Client",
               "url":"http://v2.api.roulettev2.dotworkers.co",
               "token":"5020a414-62ec-4678-9008-f6db194ce7af"
            },
            {  
               "id":37,
               "name":"Test Client",
               "url":"http://test.url.com",
               "token":"bea47a36-282d-41a9-bc15-759726d3e86f"
            }
         ]
      }
   }
}
```