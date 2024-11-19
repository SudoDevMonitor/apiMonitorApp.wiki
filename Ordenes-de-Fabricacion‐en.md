# Fabrication Orders

In the following module you can generate, query, delete and edit the configuration of Fabrication Orders within the system.

## Layout

In the following table are shown the values required, as well as the data time to be able to create an OF

| KEY                            | Value                                                                                                                                                                                                                                                 | Type     |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `code`                         | code of the OF to work, regularly it is unique for each OF                                                                                                                                                                                        | `string` |
| `end_date`                     | date that indicates the end of the OF, used as a reference so that the Operator does not display it in its list of OFs after 1 week from the date                                                                                      | `string` |
| `start_date`                   | Start date of the OF, with this value the system will detect if it is the Date and Time indicated to display it in the list of the OFs of the Operator                                                                                                     | `string` |
| `workstation_parts_order`      | Part Group that will be worked on the OF, the sum of these Parts to work will give a result of the objective to achieve in the OF                                                                                                               | `array`  |
| `part_code`                    | Code of the part that will be worked, this 'value' must match the entered in the platform _monitor_                                                                                                                                       | `String` |
| `objetive`                     | Numeric value that will be taken as **Completion** for the OF                                                                                                                                                                                          | `float`  |
| `standard_pack`                | Value that indicates at the system the parts required to perform a Standard Pack (box for example)                                                                                                                                                  | `number` |
| `comment`                      | Comments that are added as extra for the OF, regularly they are for indicating extra things in the realization of the OF or for comments that are indicated to the Operator                                                                              | `string` |
| `order_worstations_attributes` | List of the Workstations where the Parts of the OF will be worked, the relationship with the Parts and Workstations already exists in Monitor, but it is specifically stated where the parts will be worked on   | `array`  |
| `workstation`                  | Name **(NOT ALIAS)** of the workstations that will be used to work the OF                                                                                                                                                                             | `string` |
| `use_parts_nok`                | Option of the OF that indicates if the OF will be reached at the **Objective** taking into account also the _Parts NO OK/Defects_ that are being produced                                                                                              | `bool`   |
| `auto`                         | Option for the OF that indicates if the OF will be activated automatically at the detection of the **start of the of**. It should be taken into account that this option will disable the option of the Operator to modify the OF that is being worked at the moment.

## `Get` Queries

### List of Fabrication Orders

### Information of the Fabrication Order `GET`

**Path** `GET /api/show_order`

To query the general information of a Fabrication Order in particular, it is necessary to know the **Code** of it.

#### Parameters

``` json
{
    "code": "OFCode"
}
```

#### Example

``` json
{
    "code": "OFAPIPan"
}
```

**Response**
``` json
{
    "items": {
        "code": "APIOF",
        "client": "",
        "start_date": "2024-05-13T17:00:00.000Z",
        "end_date": null,
        "use_parts_nok": false,
        "end_time_deducted": null,
        "auto": false,
        "parts": [
            {
                "objective": 550,
                "standard_pack": 15,
                "comment": "Creada desde API",
                "status": "pending",
                "activation_time": null,
                "completion_time": null,
                "workstations": [
                    {
                        "name": "GIIE24"
                    }
                ],
                "part_code": "pp11p12345"
            }
        ]
    }
}
```

### List of Fabrication Orders `GET`

Queries the list of Fabrication Orders **Pending** and **Ongoing**

**Path** `GET /api/index_orders`

**Response**
``` json
{
    "items": [
        {
            "code": "CodeOrder",
            "start_date": "2024-04-25T13:00:00.000Z",
            "status": "on_process"
        },
        {
            "code": "CodeOrder2",
            "start_date": "2024-04-17T16:29:50.000Z",
            "status": "pending"
        },
}
```

## Creation and Updates `POST`

### Create `POST`

**Path** `POST /api/create_or_update_order`

#### Parameters

``` json
{
    "code": "OFCode",
    "client": "",
    "end_date": "2024-08-07 00:00",
    "start_date": "2024-05-07 17:00",
    "workstation_parts_order": [
        {
            "part_code": "pan001",
            "objective": "400",
            "standard_pack": "10",
            "comment": "Creada desde API",
            "order_workstations_attributes": [
                {
                    "workstation": "Panaderia"
                }
            ]
        }
    ],
    "use_parts_nok": false,
    "auto": false
}
```
**Required Parameters**

The required to create a Fabrication Order, basically would be the `Code` and the `start_date`, but the system needs to reference them to the workstations and Parts that are being worked. For this reason, it is added to the list `workstation_part_oder` and its derivatives that indicate the list of the **Parts** to work and the **Workstations** that apply.



