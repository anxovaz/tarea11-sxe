# Tarea 11

## Alumno

- Anxo Vázquez Lorenzo -  2DAM

## Asignatura

- SXE

## Apartado 4

### Paso 1

Modifico la compañía para que se vea así:

![paso1](./imgs/apartado4p1.png)

### Paso 2

Compruebo la localización fiscal y los impuestos predeterminados.

![paso2](./imgs/apartado4p2.png)

### Paso 3

Escribo el IBAN bancario de la hoja Empresa en el diario `Banco`:

![paso3](./imgs/apartado4p3.png)

### Paso 4

Creo un cliente y un producto para poder hacer una factura, al rellenarla e imprimirla me pide que escoja un diseño, una vez escogido compruebo los datos de la factura.

![paso4](./imgs/apartado4p4.png)

### Paso 5

Activo modo desarrollador añadiendo en la url `?debug=1`, después en los permisos de mi usuario selecciono `Mostrar características de contabilidad completas`:

![paso5](./imgs/apartado4p5.png)

## Apartado 5

### Paso 1

Descargo la plantilla de importación de odoo y completo los datos de la siguiente forma:

![contactos](./imgs/importacion_contactos.png)

Al importarlos (y darle a probar) me dice que no existen las empresas que indique en la hoja de excel, así que le indico a odoo que creé esas empresas:

![contactos-odoo](./imgs/import_contactos_odoo.png)

Al importarlos me los muestra de la siguiennte forma:

![resultado](./imgs/resultado_importacion_contactos.png)

### Paso 2

Usando la función `CONCATENAR` creo la siguiente tabla con todas las etiquetas definidas:

![etiquetas-excel](./imgs/etiquetas-excel.png)

Las importo, le doy a probar (sin problemas) e importo:

![etiquetas-import](./imgs/import-etiquetas.png)

### Paso 3

Utilizo la siguiente hoja de cálculo para importar:

![empresasyautonomos](./imgs/empresasyautonomos.png)

Al importar me sale un error con la provincia de `A Coruña` para solucionarlo entro en modo desarrollador y creo la provincia manualmente, después pruebo a importar.

Resultado:

![empresasyautónomosimport](./imgs/empresasyautonomos-import.png)

### Paso 4

Creo la siguiente oja de excel y la importo:

![excelpersonascontactos](./imgs/excel-personas-contactos.png)

![import-personas-contactos](./imgs/import-personascontactos.png)

Al abrir una empresa me salen sus contactos:

![empresa-contactos](./imgs/empresa-contactos.png)

### Paso 5

Entro en `Facturación->Configuración->Plan Contable` y filtro la búsqueda con los valores `700`, `750` y `600`.

![plan-contable](./imgs/plancontable.png)

Importo el siguiente excel en `Inventario->Categorías(Productos)`

![catproducto](./imgs/excel-inventario-cat-producto.png)

Entro en una de las categorías:

![perifericos](./imgs/perifericos.png)

### Paso 6

Entro en `Facturación->Configuración->Impuestos`, selecciono los IVAs de `21% y 4% de bienes y servicios`. marco la casilla de `Quiero actualizar datos` y le doy a exportar:

![export-impuestos](./imgs/export-impuestos.png)

Veo la columna de `IDs`:

![idsimpuestos](./imgs/idsimpuestos.png)


### Paso 7

Creo el siguiente excel para los productos (sin el `Pack puesto de trabajo` ya que se hará en el `Paso 8`):

![excel-productos](./imgs/excel_productos.png)

Lo importo en `Inventario->Productos` estableciendo `consu` con `Bienes`:

![productos](./imgs/productos.png)

### Paso 8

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

## Apartado 6

Realizo la copia de la base de datos y creo la primera factura con los datos de la hoja `Facturas Emitidas` y la envío.

![factura1](./imgs/factura1.png)





## Errores cometidos

### Apartado 5 - Paso 7

Al importar el excel con productos los productos que no tenían proveedor daban fallo al importarlos porque el campo `seller_ids/price` tenían ceros, para solucionarlo simplemente quité los ceros y deje las celdas vacías.

![error](./imgs/error1.png)

## Bibliografía y uso de IA

- Gemini - Plan contable

    Prompt: ¿Cómo miro los códigos completos dentro del plan contable?

    Uso: Consulta para el Apartado 5 Paso 5

