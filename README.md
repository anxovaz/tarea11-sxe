# Tarea 11

## Alumno

- Anxo Vázquez Lorenzo -  2DAM

## Asignatura

- SXE

## Ejercicio 1 - Dependencias

Instalo únicamente el módulo de facturación y veo los módulos que quedan instalados.

![fact](./imgs/inst-fact.png)

## Ejercicio 2 - Configuración

### Paso 1 - Datos de la empresa

Modifico la compañía para que se vea así:

![paso1](./imgs/apartado4p1.png)

### Paso 2 - Ajustes de facturación

Compruebo la localización fiscal y los impuestos predeterminados.

![paso2](./imgs/apartado4p2.png)

### Paso 3 - Cuenta bancaria

Escribo el IBAN bancario de la hoja Empresa en el diario `Banco`:

![paso3](./imgs/apartado4p3.png)

### Paso 4 - Diseño de las facturas

Creo un cliente y un producto para poder hacer una factura, al rellenarla e imprimirla me pide que escoja un diseño, una vez escogido compruebo los datos de la factura.

![paso4](./imgs/apartado4p4.png)

### Paso 5 - Mostrar las funciones contables

Activo modo desarrollador añadiendo en la url `?debug=1`, después en los permisos de mi usuario selecciono `Mostrar características de contabilidad completas`:

![paso5](./imgs/apartado4p5.png)

## Ejercicio 3 - Importación

### Paso 1 - Cómo funciona el importador

Descargo la plantilla de importación de odoo y completo los datos de la siguiente forma:

![contactos](./imgs/importacion_contactos.png)

Al importarlos (y darle a probar) me dice que no existen las empresas que indique en la hoja de excel, así que le indico a odoo que creé esas empresas:

![contactos-odoo](./imgs/import_contactos_odoo.png)

Al importarlos me los muestra de la siguiente forma:

![resultado](./imgs/resultado_importacion_contactos.png)

### Paso 2 - Etiquetas de contacto

Usando la función `CONCATENAR` creo la siguiente tabla con todas las etiquetas definidas:

![etiquetas-excel](./imgs/etiquetas-excel.png)

Subo el excel, le doy a probar (sin problemas) e importo:

![etiquetas-import](./imgs/import-etiquetas.png)

### Paso 3 - Empresas y autónomos

Utilizo la siguiente hoja de cálculo para importar:

![empresasyautonomos](./imgs/empresasyautonomos.png)

Al importar me sale un error con la provincia de `A Coruña` para solucionarlo entro en modo desarrollador y creo la provincia manualmente, después pruebo a importar.

Resultado:

![empresasyautónomosimport](./imgs/empresasyautonomos-import.png)

### Paso 4 - Personas de contacto

Creo la siguiente hoja de excel y la importo:

![excelpersonascontactos](./imgs/excel-personas-contactos.png)

![import-personas-contactos](./imgs/import-personascontactos.png)

Al abrir una empresa me salen sus contactos:

![empresa-contactos](./imgs/empresa-contactos.png)

### Paso 5 - Categorías de producto y cuentas contables

Entro en `Facturación->Configuración->Plan Contable` y filtro la búsqueda con los valores `700`, `750` y `600`.

![plan-contable](./imgs/plancontable.png)

Importo el siguiente excel en `Inventario->Categorías(Productos)`

![catproducto](./imgs/excel-inventario-cat-producto.png)

Entro en una de las categorías:

![perifericos](./imgs/perifericos.png)

### Paso 6 - Los ID de los impuestos

Entro en `Facturación->Configuración->Impuestos`, selecciono los IVAs de `21% y 4% de bienes y servicios`. marco la casilla de `Quiero actualizar datos` y le doy a exportar:

![export-impuestos](./imgs/export-impuestos.png)

Veo la columna de `IDs`:

![idsimpuestos](./imgs/idsimpuestos.png)


### Paso 7 - Productos

Creo el siguiente excel para los productos (sin el `Pack puesto de trabajo` ya que se hará en el `Paso 8`):

![excel-productos](./imgs/excel_productos.png)

Lo importo en `Inventario->Productos` estableciendo `consu` con `Bienes`:

![productos](./imgs/productos.png)

### Paso 8 - Ajustes a mano

#### `SV-001`

Primero activo la opción de `Unidades de medidas y embalajes` en ajustes y después en la ficha de `Hora de soporte técnico` pongo `Por Horas` en `Precio de Venta`. 

![sv001](./imgs/sv001.png)

### `KIT-001` 

Creo el kit con tipo de Producto `Combinación` y opciones de combinaciones que salen en la hoja `Composición de packs`

![pack](./imgs/packPuestoTrabajo.png)

### Posiciones Fiscales

Entro en la ficha de `Ferretería O Castro` y en la sección de `Ventas y Compras/Posición Fiscal` pongo `Recargo de Equivalencia`.

![posición-fiscal](./imgs/posfical.png)

Para `Tecnologías do Minho` hago lo mismo pero estableciendo `Régimen Intracomunitario`.

![régimen-intracomunitario](./imgs/regintracom.png)

## Ejercicio 4 - Numeración

Realizo la copia de la base de datos y creo la primera factura con los datos de la hoja `Facturas Emitidas` y la envío.

![factura1](./imgs/factura1.png)


## Ejercicio 5 - Facturas

### Paso 1 - Facturas emitidas

Creo las facturas con los datos de la hoja `Facturas Emitidas`.

![facturas-creadas](./imgs/facturas-creadas.png)

![pdf](./imgs/facturapdf.png)

![0103](./imgs/factura0103.png)

![fact-intracom](./imgs/fact-intracom.png)

>PD: tuve que convertir a borrador la primera factura (`F2026-0101`) para añadirle los productos que me había olvidado, después de añadirlos la confirmé de nuevo

### Paso 2 - Facturas recibidas

Creo las facturas recibidas con la información de la hoja `Facturas recibidas`.

![fact-recibidas](./imgs/fact-recibidas.png)

![fact-marta](./imgs/fact-marta.png)

## Ejercicio 6 - Exportación y verificación

>Todas las hojas de excel de exportación se encuentran en `datos/exportacion` con el nombre `ej6-TIPO.xlsx`

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :--- | :--- | :--- |
| Clientes | Nombre, NIF,Dirección, C.P., Población,Provincia, País,Teléfono, Correo,Web,Tipo, Observaciones | Avatar 128, Nombre completo, correo electrónico, teléfono, Actividades, País y Estadísticas | Muchos de los campos de la hoja de parguelaplus ya hacen referencia a los de la pestaña Contactos |
| Proveedores | Código, Razón social / Nombre, NIF, Dirección, C.P.	Población, Provincia, País, Teléfono, Correo, Web, Tipo, Observaciones | Avatar 128, Nombre completo, Correo electrónico, Teléfono, Actividades, País, Estadísticas | Pasa lo mismo que con los clientes |
| Personas de contacto | Código, Nombre y apellidos, Empresa (código), Empresa, Puesto, Teléfono, Correo | Avatar 128, Nombre completo, Correo electrónico, Teléfono, Actividades, País, Estadísticas | Los datos son casi los mismos a exceptuar los de País y web que los recoge por referencia a las empresas para las que trabajan |
| Productos | Referencia, Descripción, Tipo, ¿Control de stock?, Familia, PVP (sin IVA), Coste, IVA, Código de barras, Unidad, Se compra, Se vende, Proveedor habitual | Moneda, Estado de la actividad, Categoría de producto, Favorito, Nombre, Referencia interna, N.° de variantes de producto, Precio de venta, Cantidad real, Unidad, Imagen 128, Última actualización el, Mostrar botón de estado de cantidad real | Cambian campos como Tipo o Favorito |
| Facturas emitidas | Nº factura, Fecha, Cliente, NIF, Referencia, Concepto, Cantidad, Precio unitario, Dto. %, IVA, Base línea, Estado | Número, Nombre de la empresa a mostrar en la factura, Fecha de factura, Fecha de vencimiento, Importe base con signo en la moneda, Total con signo en moneda, Estado en pago | No se muestran los productos o servicios vendidos |
| Facturas recibidas | Nº factura proveedor, Fecha, Proveedor, NIF, Referencia, Concepto, Cantidad, Precio unitario, IVA, Retención, Base línea, Estado |Número, Nombre de la empresa a mostrar en la factura, Fecha de factura, Fecha de vencimiento, Referencia, Importe base con signo en la moneda, Total con signo en moneda, Estado en pago | No cambian prácticamente nada a excepción de los números de las facturas (los que asigna odoo, no los de referencia) y los productos o servicios comprados |

Para exportar datos a una gestoría eliminaría campos sensibles como teléfonos o correos, por ejemplo (proveedores):

![proveedores-ej](./imgs/ejemplo%20proveedores.png)

## Ejercicio 7 - Módulo Adicional

Escogí la aplicación de `Empleados` ya que creo que sería buena idea tener un registro de los empleados de la compañía.

Para instalarla me voy a la sección de `Aplicaciones` y me fijo que pongo `Activar` (gratuito) y la activo.

Una vez instalada al entrar me pone que el único empleado es el Administrador, así que decido crear uno nuevo.

![video](./imgs/gif-ejercicio7.gif)

## Ejercicio 8 - Copia Final

Entro en `http://localhost:8069/web/database/manager` y le doy a `Backup` en la base de datos `real`.

### Claves

Master Password: 123456

DB name: odoo

### `HASH sha256`

2b20e93b98e8f29f53f60b002b4dc8d541e2a53cb5576f2eebc331b26961ac72 123456_odoo_2026-11-30_19-37-53.zip


## Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 26/11 | Los productos no tenían proveedor | En el campo `seller_ids/price` puse todo ceros | La solución fue eliminar los ceros y dejarlos en blanco |
| 26/11 | Varios errores de importación | Los errores se producían al equivocarme entre mayúsculas/minúsculas o al poner espacios al principio en las importaciones | Ver el error que mostraba odoo al darle a `Probar` y prestar atención a esos detalles |
| 30/11 | Factura incompleta | En su momento al crear la primera factura (ejercicio 5) se me olvidó agregarle el resto de productos (sólo agregué el primero) | Convertirla a Borrador, corregirla y confirmarla nuevamente |


## Bibliografía y uso de IA

- OdooDocs - Aplicación Empleados

    web: https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees.html

- Gemini - Plan contable

    Prompt: ¿Cómo miro los códigos completos dentro del plan contable?

    Uso: Consulta para el Apartado 5 Paso 5

- Gemini - Descuentos en facturas

    Prompt: ¿Cómo pongo descuentos en una factura de odoo?

    Uso: Consulta para Apartado 7 Paso 1

- Gemini - Tabla Ejercicio 6

    Prompt: Convierte esta tabla a markdown (adjuntada captura de tabla Apartado 8)

    Uso: Convertir la tabla a markdown

