From this service you can generate uptime for a workstation
* Path: /api/save_uptime
* Parameters:
`{"workstation_id": 1,`
 `"event_time": "2024-10-04 17:25:07",`
 `"status": 0`
`}`
  > Where:

  > **workstation_id** is the id of a workstation, which will be provided by Monitor.

  > **event_time** is the time in utc when the event is happening, it should not be less than any saved event for this workstation.

  > And **status** is the status of the workstation, 0 indicates that the workstation is in downtime (no activity) and 1 or greater than 0 indicates that it is working.

* Response:
`{ "code": 1, "messages": [] }`
  > Where:

  > **code** with the value 1 indicates that the process finished successfully and with the value 0 indicates that the process did not occur.

  > And **messages** tells us why the process did not occur.