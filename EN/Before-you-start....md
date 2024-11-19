# Hostname
This hostname is used for the API query

`https://master.monitorapp.io/`
# Take into account...

To perform `GET` or `POST` it is necessary to send in the **headers** the **key** `Authorization` with the **value** `Token TokenGivenByMonitor`

```JSON
{
  "Authorization": "Token TokenGivenByMonitor",
  "Content-Type": "application/json"
}
```

## Where can I find the Token?
The token is unique per service provided by Monitor, and must be unique per entity or company

## More Information
In case of requiring it we can share the following information tags:

- **workstation**: Workstation or machine to monitor
- **date**: Date that the information was generated
- **part serial**: Sku or identification number of the part
- **part count**: Number of pieces produced
- **OEE**: KPI of business to integrate
- **Rendimiento**: Percentage of compliance of speed
- **Calidad**: Percentage of quality
- **Disponiblidad**: Percentage that the machine is ready to produce
- **Downtime %**: Percentage of downtime
- **Work Order**: Manufacturing order that is being worked
- **Bad parts**: Amount of bad parts
- **Defects**: Type of defect and amount
- **Downtime seconds**: Time lost in seconds per day
- **Cicle time**: Average time in the last hour
- **Parts per hour**: Works done in the last hour
- **Start Time**: Start time of the last shift
- **Finish Time**: Finish time of the last shift
- **Downtime Causes**: Causes of downtime, in format cause - time in seconds of the last shift
- **MTTR**: Mean time to repair of the last shift
- **MTBF**: Mean time between failures of the last shift