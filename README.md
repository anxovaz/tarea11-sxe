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

Al importarlos me los muestra de la siguiennte forma:

![resultado](./imgs/resultado_importacion_contactos.png)

### Paso 2 - Etiquetas de contacto

Usando la función `CONCATENAR` creo la siguiente tabla con todas las etiquetas definidas:

![etiquetas-excel](./imgs/etiquetas-excel.png)

Las importo, le doy a probar (sin problemas) e importo:

![etiquetas-import](./imgs/import-etiquetas.png)

### Paso 3 - Empresas y autónomos

Utilizo la siguiente hoja de cálculo para importar:

![empresasyautonomos](./imgs/empresasyautonomos.png)

Al importar me sale un error con la provincia de `A Coruña` para solucionarlo entro en modo desarrollador y creo la provincia manualmente, después pruebo a importar.

Resultado:

![empresasyautónomosimport](./imgs/empresasyautonomos-import.png)

### Paso 4 - Personas de contacto

Creo la siguiente oja de excel y la importo:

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

Primero activo la opción de `Unidades de mediads y embalajes` en ajustes y después en la ficha de `Hora de soporte técnico` pongo `Por Horas` en `Precuio de Venta`. 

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

Creo las facturas recibidas con la oonformación de la hoja `Facturas recibidas`.

![fact-recibidas](./imgs/fact-recibidas.png)

![fact-marta](./imgs/fact-marta.png)


## Errores cometidos

### Apartado 5 - Paso 7

Al importar el excel con productos los productos que no tenían proveedor daban fallo al importarlos porque el campo `seller_ids/price` tenían ceros, para solucionarlo simplemente quité los ceros y deje las celdas vacías.

![error](./imgs/error1.png)

## Bibliografía y uso de IA

- Gemini - Plan contable

    Prompt: ¿Cómo miro los códigos completos dentro del plan contable?

    Uso: Consulta para el Apartado 5 Paso 5

- Gemini - Descuentos en facturas

    Prompt: ¿Cómo pongo descuentos en una factura de odoo?

    Uso: Consulta para Apartado 7 Paso 1

