# Profit del cliente [Ir a Gestión de Clientes](./customer-services)

## Url de la petición
http://v2.api.roulette.dotworkers.com/api/client/profit

## Encabezados (Headers)
|key     | value   | 
|:------------|:---------------|
|Accept| application/json | 
|Authorization| Bearer token-suministrado|
|Content-Type| application/json|

## Tipo de petición
POST

## Especificación (En el caso de no pasar las fechas se enviara el profit del día actual)
|Atributo     | Tipo de dato   | Descripción                | Requerido   |
|:------------|:---------------|:---------------------------|:-----------:|
|clientId| int| Corresponde al id del cliente  | no (opcional) |
|dateFrom| string | Corresponde al la fecha de inicio de la consulta  | no (opcional) |
|dateAt| string | Corresponde al la fecha final de la consulta  | no (opcional)  |

## Cuerpo de la petición, en el caso de querer el profit individual de ese cliente
```json
{
  "clientId": 4,
  "dateFrom": "2017-09-01",
  "dateAt": "2017-11-30"
}
```


## Respuesta para un cliente en particular(OK)
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 200,
            "description": "OK",
            "timestamp": 1516202001
        },
        "content": {
            "client": {
                "id": 4,
                "name": "This Client",
                "details": {
                    "tickets": "129,991",
                    "grossSales": "342,237,759",
                    "null": "0",
                    "cancelled": "300",
                    "netSale": "342,237,459",
                    "paid": "282,230,832",
                    "profit": "60,006,627"
                }
            }
        }
    }
}
```

## Cuerpo de la petición, en el caso de querer el profit general de todos los clientes
```json
{
  "dateFrom": "2017-09-01",
  "dateAt": "2017-11-30"
}
```

## Respuesta para todos los clientes(OK)
```json
{  
   "Dotworkers":{  
      "header":{  
         "author":".dev SPACE",
         "status":200,
         "description":"OK",
         "timestamp":1516202196
      },
      "content":{  
         "clients":[  
            {  
               "id":4,
               "name":"Client test one",
               "details":{  
                  "tickets":"151,991",
                  "grossSales":"256,237,759",
                  "null":"0",
                  "cancelled":"2500",
                  "netSale":"326,237,459",
                  "paid":"963,230,832",
                  "profit":"20,006,627"
               }
            },
            {  
               "id":5,
               "name":"Client test two",
               "details":{  
                  "tickets":"129,991",
                  "grossSales":"342,237,759",
                  "null":"0",
                  "cancelled":"300",
                  "netSale":"342,237,459",
                  "paid":"282,230,832",
                  "profit":"60,006,627"
               }
            }
         ]
      }
   }
}
```