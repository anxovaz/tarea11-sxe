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


## Bibliografía y uso de IA

- Gemini - Plan contable

    Prompt: ¿Cómo miro los códigos completos dentro del plan contable?

    Uso: Consulta para el Apartado 5 Paso 5

