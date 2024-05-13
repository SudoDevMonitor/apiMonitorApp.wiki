# Ordenes de Fabricación

En el siguiente modulo se pueden generar, consultar, eliminar y editar la configuracion de las Ordenes de Fabricacion dentro del sitema.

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
        ...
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

``` json
{
    "code": "CodigodeOF",
    "start_date": "2024-05-07 17:00",
    "workstation_parts_order": [
        {
            "part_code": "partCode",
            "standard_pack": "10",
            "order_workstations_attributes": [
                {
                    "workstation": "WorkstationName"
                }
            ]
        }
    ],
}

```


