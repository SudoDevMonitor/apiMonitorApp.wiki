Mediante este servicio podrás generar tiempo de actividad para una estación
* Path: /api/save_data_channels
* Parámetros:
`{"workstation_id": 1,
 "event_time": "2024-10-04 17:20:07",
 "data": {"channel_1": {"type": "capstan_speed", "value": 10.6},
          "channel_2": {"type": "extruder_speed", "value": 3.6},
          "channel_3": {"type": "linea_speed", "value": 5.6}}
}`
  > En donde:

  > **workstation_id** es el id de una estación, la cual será proporcionada por Monitor.

  > **event_time** es el tiempo en utc en el que esta pasando el evento no debe de ser menor a algún evento guardado posteriormente para esta 
    estación.

  > Y **data** es la información para cada uno de lis canales desde **channel_1..channel_10** y sus valores seria un objeto con las keys 
    **type** que nos dice a que hace referencia ese canal (personalizable) y el **value**.

* Respuesta: 
`{ "code": 1, "messages": [] }`
  > En donde:

  > **code** con valor 1 nos indica que el proceso finalizó con éxito y con valor en 0 nos indica que el proceso no se realizó.

  > Y **messages** nos dice porque no se realizó el proceso.
