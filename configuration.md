# Crear Configuración [Ir a Configuracion del cliente](./config-services)

## Url de la petición
http://v2.api.roulette.dotworkers.com/api/config/:idCliente/create

## Parámetro por url 
*idClient (Corresponde al id del cliente que se le va a crear la configuración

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
	"numberAnimals": 1,
	"maxAmountSales": 100,
	"multipleToPay": 50,
	"queryUrl": "http://v2.api.roulettev2.dotworkers.co/api/config/36/create",
	"currencyId": 1,
	"maxAmount": 20,
	"minAmount": 10
}
```
## Especificación
|Atributo     | Tipo de dato   | Descripción                | Requerido   |
|:------------|:---------------|:---------------------------|:-----------:|
|numberAnimals| int| Corresponde al número de animales permitidos (1-38)  | si |
|maxAmountSales| float| Corresponde al Monto Máximo en Ventas (diario)  | si |
|multipleToPay| int| Corresponde al número de veces a pagar por apuesta  | si |
|queryUrl| string | Corresponde a la url donde se enviaran las peticiones para la consulta de balance, transacciones de Débito y C´redito de los usuarios  | si |
|currencyId| int| Corresponde al id de la moneda| si |
|maxAmount| float| Monto Maximo por Apuesta| si |
|minAmount| float| Corresponde al Monto Mínimo por Apuesta| si |

## Respuesta (OK)
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 200,
            "description": "OK",
            "timestamp": 1516108846
        },
        "content": {
            "config": {
                "id": 16,
                "cant_animal": 1,
                "amount_maxim_sales": 100,
                "cant_to_pay": 50,
                "client_id": 36,
                "url_consult": "http://v2.api.roulettev2.dotworkers.co/api/config/36/create",
                "currency_id": 1,
                "max_amount": 20,
                "min_amount": 10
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
            "timestamp": 1516108964
        },
        "content": {
            "numberAnimals": [
                "La Cantidad de Animales es requerida"
            ],
            "maxAmountSales": [
                "El Monto Máximo en Ventas es requerido"
            ],
            "multipleToPay": [
                "La Cantidad de veces a pagar por apuesta es requerida"
            ],
            "queryUrl": [
                "El enpoint de consulta es requerido"
            ],
            "currencyId": [
                "El id de la Moneda es requerida"
            ],
            "maxAmount": [
                "El Monto Máximo por apuesta es requerido"
            ],
            "minAmount": [
                "El Monto Mínimo por apuesta es requerido"
            ]
        }
    }
}
```
