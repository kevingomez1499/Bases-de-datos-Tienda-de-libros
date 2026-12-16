## ✍️ Justificaciones

|Decisión|Por qué|
|-|-|
|Crear `id\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_venta`|El examen no trae número de venta; sin una clave no se identifica cada transacción.|
|Separar `VENTA` y `DETALLE\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_VENTA`|Una venta puede incluir varios libros: el encabezado va en `VENTA` y cada libro en `DETALLE\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_VENTA`.|
|Tabla puente `LIBRO\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_AUTOR`|Un libro puede tener varios autores y un autor varios libros; así no hay que rediseñar después.|
|`EDITORIAL`, `CATEGORIA`, `METODO\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_PAGO` como tablas|Evitan repetir textos y errores de escritura.|
|Claves numéricas `id\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_...`; `isbn` en `LIBRO`|Son simples y estables; el ISBN ya es único por naturaleza.|
|`precio\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_unitario` en `DETALLE\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_VENTA`|Guarda el precio cobrado aunque el precio del libro cambie después.|
|`monto\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_total` y `subtotal` calculados|Son datos derivados; con fórmula siempre coinciden con los detalles.|
|Fecha como texto `AAAA-MM-DD` en el Excel|Excel no maneja fechas anteriores a 1900 y una es de 1813. En el UML es `DATE`.|

\---



