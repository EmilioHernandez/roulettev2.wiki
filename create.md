# Crear Cliente [Ir a Gestión de clientes](./customer-services)

## Url de la petición
http://v2.api.roulette.dotworkers.com/api/client/create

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
	"name": "Test Client",
	"url" : "http://test.url.com",
	"country": 349
}
```
## Especificación
|Atributo     | Tipo de dato   | Descripción                | Requerido   |
|:------------|:---------------|:---------------------------|:-----------:|
|name| string | Corresponde al nombre del cliente  | si |
|url| string | Corresponde a la url del cliente  | si |
|country| string | Corresponde al id del pais  | si |

## Respuesta (OK)
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 200,
            "description": "OK",
            "timestamp": 1515783873
        },
        "content": {
            "client": {
                "id": 37,
                "name": "Test Client",
                "url": "http://test.url.com",
                "token": "bea47a36-282d-41a9-bc15-759726d3e86f",
                "country": "Venezuela (UTC-04:00)"
            }
        }
    }
}
```
## Posibles errores al no enviar algún elemento en el cuerpo de la petición
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 202,
            "description": "Parámetros erróneos",
            "timestamp": 1515784218
        },
        "content": {
            "name": [
                "El Nombre del cliente es requerido"
            ],
            "url": [
                "La Url es requerida"
            ],
            "country": [
                "El id del pais es requerido"
            ]
        }
    }
}
```

## En el caso de enviar una url no válida
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 202,
            "description": "Parámetros erróneos",
            "timestamp": 1516109809
        },
        "content": {
            "url": [
                "La url suministrada es incorrecta"
            ]
        }
    }
}
```