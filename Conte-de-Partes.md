Mediante este servicio podrás generar conteo de partes para una estación
* Path: /api/save_parts_count
* Parámetros:
`{"workstation_id": 1,`
 `"event_time": "2024-10-04 17:25:07",`
 `"count": 13`
`}`
  > En donde:

  > **workstation_id** es el id de una estación, la cual será proporcionada por Monitor.

  > **event_time** es el tiempo en utc en el que esta pasando el evento no debe de ser menor a algún evento guardado posteriormente para esta 
    estación.

  > Y **count** es el dato que nos indica cuantas partes se producen, este valor es acumulativo

* Respuesta: 
`{ "code": 1, "messages": [] }`
  > En donde:

  > **code** con valor 1 nos indica que el proceso finalizó con éxito y con valor en 0 nos indica que el proceso no se realizó.

  > Y **messages** nos dice porque no se realizó el proceso.