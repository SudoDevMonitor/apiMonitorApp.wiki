Mediante este servicio podrás generar tiempo de actividad para una estación
* Path: /api/save_data_channels
* Parámetros:
`{"workstation_id": 1,`
 `"event_time": "2024-10-04 17:25:07",`
 `"status": 0`
`}`
  > En donde:

  > **workstation_id** es el id de una estación, la cual será proporcionada por Monitor.

  > **event_time** es el tiempo en utc en el que esta pasando el evento no debe de ser menor a algún evento guardado posteriormente para esta 
    estación.

  > Y **status** nos indica en que estado se encuentra la estación, 0 indica que la estación esta en downtime(sin actividad) y 1 o mayor a 0 
    indica que esta trabajando.

* Respuesta: 
`{ "code": 1, "messages": [] }`
  > En donde:

  > **code** con valor 1 nos indica que el proceso finalizó con éxito y con valor en 0 nos indica que el proceso no se realizó.

  > Y **messages** nos dice por que no se realizó el proceso.
