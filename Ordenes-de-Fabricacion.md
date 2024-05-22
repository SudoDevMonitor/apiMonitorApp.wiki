# Ordenes de Fabricación

En el siguiente modulo se pueden generar, consultar, eliminar y editar la configuracion de las Ordenes de Fabricacion dentro del sitema.

## Layout

En la siguiente tabla se muestran los valores que se requieren, asi como el timpo de dato para poder crear una OF

| KEY                            | Value                                                                                                                                                                                                                                                 | Type     |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| :---                           | :---                                                                                                                                                                                                                                                  | :---:    |
| `code`                         | codigo de la OF a trabajar, regularmente es unico para cada OF                                                                                                                                                                                        | `string` |
| `end_date`                     | Fecha que indica el fin de la OF, se usa como referencia para que al Operador deje de mostrarle en su listado de OFs despues de 1 semana despues llegada la fecha                                                                                     | `string` |
| `start_date`                   | Fecha de inicio de la OF, con este valor detectara el sistema si es la Fecha y Hora indicada para mostrarlo en el listado de las OFs del Operador                                                                                                     | `string` |
| `workstation_parts_order`      | Grupo de Partes que se trabjaran en la OF, la sumatoria de estas Partes a trabajar daran como resoltado el objetivo a alcanzar en la OF                                                                                                               | `array`  |
| `part_code`                    | Codigo de la parte que se trabajara, este 'valor' debe de coincidir con el ingresado en la plataforma _monitor_                                                                                                                                       | `String` |
| `objetive`                     | Valor numerico que se tomara como **Cumplimieto** para la OF                                                                                                                                                                                          | `float`  |
| `standard_pack`                | Valor que indica al sistema las partes requeridas para realizar un Standard Pack (caja como ejemplo)                                                                                                                                                  | `number` |
| `commnet`                      | Comentarios que se agregan como extra para la OF, regularmente son para indicar cosas extras en la realizacion de la OF o para comentarios que son indicados al Operador                                                                              | `string` |
| `order_worstations_attributes` | Listado de las Estaciones donde se trabajaran las Partes de la OF, la relacion con las Partes y Estaciones ya existe en Monitor, pero se indica especificamente donde se trabajaran las partes                                                        | `array`  |
| `workstation`                  | Nombre **(NO ALIAS)** de las estaciones que se usaran para trabajar la OF                                                                                                                                                                             | `string` |
| `use_parts_nok`                | Opcion de la OF la cual indica si la OF se debe de llegar al **Objetivo** tomando en cuenta tambien las _Partes NO OK/Defectos_ que se esten produciendo                                                                                              | `bool`   |
| `auto`                         | Opcion para la OF la cual indica si la OF se activara de forma automatica al detectar el _inicio de la of_. Se debe de tomar en cuenta que esta opcion deshabilitara la opcion del Operador para Modificar la OF que se esta trabjando en el momento. | `bool`   |

## Consultas `GET`

### Listado de Ordenes de Fabricacion

### Informacion de la Ordenen De Fabricacion `GET`

**Path** `GET /api/show_order`

Para consultar toda la inforacion general de una Orden de Fabricacion en especifico, es necesario conocer el **Codigo** de dicha Orden.

#### Parametros

``` json
{
    "code": "CodigoDeOF"
}
```

#### Ejemplo 

``` json
{
    "code": "OFAPIPan"
}
```

**Respuesta**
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

### Listado de Ordenes de Fabricacion `GET`

Consulta el listado de las Ordenes de Fabricacion **Pendientes** y **En Curso**

**Path** `GET /api/index_orders`

**Respuesta**
``` json
{
    "items": [
        {
            "code": "CodeOrden",
            "start_date": "2024-04-25T13:00:00.000Z",
            "status": "on_process"
        },
        {
            "code": "CoderOrder2",
            "start_date": "2024-04-17T16:29:50.000Z",
            "status": "pending"
        },
}
```

## Creacion y Actualizaciones `POST`

### Crear `POST`

**Path** `POST /api/create_or_update_order`

#### Parametros

``` json
{
    "code": "CodigodeOF",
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
**Parametros Requeridos**

Los requeridos para crear una Orden de Fabricacion, basicamente serian el `Code` y el `start_date`, pero el sistema necesita referenciarlos a las estaciones y Partes que se trabajaran. Por este motivo se agregan al listado `workstation_part_oder` y sus derivados que indican el listado de las **Partes** a trabajar y las **Estaciones** que aplican.



