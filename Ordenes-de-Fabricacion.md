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
```

## Creacion y Actualizaciones `POST`

