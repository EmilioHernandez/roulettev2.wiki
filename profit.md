# profit [Ir al landing pages](./landing-pages)

## Url de la petición
http://http_path_to_url/api/client/profit

## Cuerpo de petición  (POST)
```json
{
	"dateFrom": "2017-09-01",
	"dateAt": "2017-11-30"
}
```
## Especificación (En el caso de no pasarle ninguno de los parámetros enviara la consulta en el día actual
|Atributo     | Tipo de dato   | Descripción                | Requerido   |
|:------------|:---------------|:---------------------------|:-----------:|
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
            "timestamp": 1515785469
        },
        "content": {
            "profit": {
                "tickets": "0",
                "grossSales": "0",
                "null": "0",
                "cancelled": "0",
                "netSale": "0",
                "paid": "0",
                "profit": "0"
            }
        }
    }
}
```
