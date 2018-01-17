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

## Cuerpo de petición
```json
{
  "clientId": 4,
  "dateFrom": "2017-09-01",
  "dateAt": "2017-11-30"
}
```
## Especificación (En el caso de no pasar ninguno de los parámetros el servicio enviara el profit del día actual
|Atributo     | Tipo de dato   | Descripción                | Requerido   |
|:------------|:---------------|:---------------------------|:-----------:|
|clientId| int| Corresponde al id del cliente  | no (opcional) |
|dateFrom| string | Corresponde al la fecha de inicio de la consulta  | no (opcional) |
|dateAt| string | Corresponde al la fecha final de la consulta  | no (opcional)  |

## Respuesta (OK)
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 200,
            "description": "OK",
            "timestamp": 1515785721
        },
        "content": {
            "profit": {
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