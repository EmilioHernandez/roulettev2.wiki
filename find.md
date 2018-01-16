# Consultar Configuración [Ir a Configuracion del cliente](./config-services)

## Url de la petición
http://v2.api.roulette.dotworkers.com/api/config/:clientId

## Parámetro por url 
*clientId (Corresponde al id del cliente)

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
            "timestamp": 1516126385
        },
        "content": {
            "config": {
                "client": "SellaTuParley",
                "amount_maxim_sales": "100000000",
                "cant_to_pay": 32,
                "max_amount": "1000000",
                "min_amount": "100"
            }
        }
    }
}
```
