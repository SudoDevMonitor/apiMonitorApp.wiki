# Servicios de Consulta de los datos

En la siguiente página se muestran los servicios a los cuales se pueden acceder para consultar la información de **Monitor**

## Unidades Trabajadas `GET`
El siguiente servicio se puede consultar la cantidad de Unidades trabajadas de las _Estaciones_

**Path**
`GET /api/dashboard`

**Params**
```js
{
  company: ```idCompany```,
  datetime: 'YYYY-MM-DD HH:mm:ss'
}
```
Es necesario enviar la fecha que se requiere consulta (consulta por del día). Es necesario enviar la *fecha* y *hora* ya que se toma en cuenta la hora para saber con exactitud el *horario* de la consulta. Los casos en los que se presenta esto son en horarios nocturnos en días posteriores. Ejemplo

```js
{
  company: 12,
  datetime: '2023-03-12 08:30:00'
}
```
**Response**
```json
{
    "items": [
        {
            "workstation": "Estacion 5",
            "alias": "Estacion 5",
            "date": "2023-09-12",
            "schedule": "07:00-15:00",
            "parts": [
                {
                    "name": "Parte 1",
                    "code": "13J7P5VU3xCbveXzN5nuq8t8b2BJmn2KDW",
                    "count": 24.0
                }
            ]
        },
        {
            "workstation": "Estacion 6",
            "alias": "Estacion 6",
            "date": "2023-09-12",
            "schedule": "07:00-15:00",
            "parts": [
                {
                    "name": "Parte 1",
                    "code": "13J7P5VU3xCbveXzN5nuq8t8b2BJmn2KDW",
                    "count": 24.0
                }
            ]
        },
        {
            "workstation": "Estacion 7",
            "alias": "Estacion 7",
            "date": "2023-09-12",
            "schedule": "07:00-15:00",
            "parts": [
                {
                    "name": "Parte 1",
                    "code": "13J7P5VU3xCbveXzN5nuq8t8b2BJmn2KDW",
                    "count": 24.0
                }
            ]
        }
    ]
}
```

