# Query services for data

In the following page you can see the services that can be accessed to query the information of **Monitor**

## Units Worked `GET`
With the following service it can be queried the amount of units worked by the _Workstations_

**Path**
`GET /api/dashboard`

**Params**
```js
{
  datetime: 'YYYY-MM-DD HH:mm:ss'
}
```
It is necessary to send the date that is required to query (query by day). It is also necessary to send the *date* and *time* because it takes into account the *time* of the query.
The cases in which this is presented are in night times on subsequent days.

Example

```js
{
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

