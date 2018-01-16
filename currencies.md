# Monedas [Ir a home](./home)

## Url de la petición
http://v2.api.roulette.dotworkers.com/api/currency/all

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
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 200,
            "description": "OK",
            "timestamp": 1515786497
        },
        "content": {
            "currencies": [
                {
                    "id": 1,
                    "name": "Venezuelan Bolívar Fuerte"
                },
                {
                    "id": 2,
                    "name": "United States Dollar"
                },
                {
                    "id": 3,
                    "name": "Pesos Colombianos"
                },
                {
                    "id": 4,
                    "name": "Guaranies"
                },
                {
                    "id": 5,
                    "name": "Soles"
                }
            ]
        }
    }
}
```
