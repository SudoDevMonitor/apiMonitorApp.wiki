From this service you can generate activity time for a workstation
* Path: /api/save_data_channels
* Parameters:
`{"workstation_id": 1,
 "event_time": "2024-10-04 17:20:07",
 "data": {"channel_1": {"type": "capstan_speed", "value": 10.6},
          "channel_2": {"type": "extruder_speed", "value": 3.6},
          "channel_3": {"type": "linea_speed", "value": 5.6}}
}`
  > Where:

  > **workstation_id** is the workstation id, which will be provided by Monitor.

  > **event_time** is the time in utc when the event is happening, it should not be less than any saved event for this workstation.

  > And **data** is the information for each of the channels from **channel_1..channel_10** and their values would be an object with the keys **type** that tells us what that channel references (customizable) and the **value**.

* Response: 
`{ "code": 1, "messages": [] }`
  > Where:

  > **code** with the value 1 indicates that the process finished successfully and with the value 0 indicates that the process did not occur.

  > And **messages** tells us why the process did not occur.
