# Oauth2 access (Solicitud del token) [Ir a Home](./home)

Genera el token de acceso del usuario por 4 horas, dicho token-suministrado es el que se colocara en los encabezados de la solicitud para los servicios de tipo privado al lado de la palabra Bearer, en caso de no pasarle a dichos servicios privados el token, o que el token sea invalido o que el token haya expirado la aplicación retornara 

```json
{
    "message": "Unauthenticated."
}
```

## Url de petición
http://v2.api.roulette.dotworkers.com/oauth2-access

## Encabezados (Headers)
|key     | value   | 
|:------------|:---------------|
|Content-Type| application/json| 


## Tipo de petición
POST

## Cuerpo de datos de petición (JSON)
```json
{
  "username": "test_user",
  "password": "test_password"
}
```
## Respuesta (OK) 
```json
{
    "Dotworkers": {
        "header": {
            "author": ".dev SPACE",
            "status": 200,
            "description": "OK",
            "timestamp": 1515779132
        },
        "content": {
            "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImJkNmYzNTM3NzY2NzMwNDZjYjA1ZjA5N2E2NDNmZmUzOTJiMDVlNTBhODZmMmM4YjAxNDZkNDAxZjMwYmUwYjQ4OTNiZjY4OTUxMGQ0MGExIn0.eyJhdWQiOiIyIiwianRpIjoiYmQ2ZjM1Mzc3NjY3MzA0NmNiMDVmMDk3YTY0M2ZmZTM5MmIwNWU1MGE4NmYyYzhiMDE0NmQ0MDFmMzBiZTBiNDg5M2JmNjg5NTEwZDQwYTEiLCJpYXQiOjE1MTU3NzkxMzIsIm5iZiI6MTUxNTc3OTEzMiwiZXhwIjoxNTE1NzkzNTMyLCJzdWIiOiI2Iiwic2NvcGVzIjpbXX0.MBAIhSarjLY32s0kXzU3IfdfxD2RbfvxE5l2iP-CTFkqgm24gRgGU-97xcA2adGuVePnTxCm4wlggFpHaNbElR_gWDM44m4brGpqAk365sMJGSmE2_Hz4RXLglvidvQjf4qvtTV5z202Qk67LlWOALYUVWY6NvmsKp1AlwpbYSM23VbxyenU-5Lb0XueHvCsNaw-N9urytIitjZFlVqeU33vgzilVGsrALMhGbROUvDDiyHcEhJbyuO2XkOKGUn1YDtwz2TvRoglfWv423oJXoKMnq8MbdUktFH7X04lG5giuFGpWF-hyYtVrmRn_U-giossGlGWlJb8LnsRM0S0awuiwuWLN6HWAQ09dLHvHaFQOyABZtvOFM4t_9XE1WYpWaQqYEQjf7u1QxIdl0iDS01tv9X8z96pIUEkAehMPMmHA71GlJFJfSSR33S78s0UarwNrWM6njQOV4yNd-W7E3BXivr6XSuQ2rTEDwUezIcNMhG0MR2AqxqHe4qilW8qXPg0gvRT27ou5BL3obsi7PtegQQ5PePSvNUcuTYr6GxkpE3Hm9OSsO2hEI1EYzFUWL74xXkBjlouvjkTQuw6JX4-HA51CP40bSP6ICBtXUdxRyse2iARuxZgQNxOxwxZdpWyvBKwpX2iyiUgqABSI1ZwvIYiJwGeslfXEA4WtUg"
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
            "timestamp": 1516109429
        },
        "content": {
            "username": [
                "El Usuario es requerido"
            ],
            "password": [
                "La contraseña es requerida"
            ]
        }
    }
}
```
