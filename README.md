# 📚 Tienda de Libros — Examen de Bases de Datos

> Diseño de una base de datos para una tienda de libros que gestiona \\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*inventario, ventas y clientes\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*, partiendo de una tabla única y normalizándola hasta la \\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*Tercera Forma Normal (3FN)\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*.

\---

## 📋 Resumen

|||
|-|-|
|**Punto de partida**|1 tabla con 14 columnas que mezcla libros, autores, clientes, ventas y pagos|
|**Resultado**|9 tablas en 3FN, sin datos repetidos|
|**Normalización**|1FN → 2FN → 3FN, hecha paso a paso en Excel (4 hojas)|
|**Diagramas**|Conceptual E-R y UML E-R, hechos en [diagrams.net](https://app.diagrams.net/)|
|**Documentación**|Resumen en este README y versión completa en [`Documentacion/Documento\\\\\\\\\\\\\\\_Detallado.md`](Documentacion/Documento_Detallado.md)|

**Entidades del modelo final:** AUTOR · EDITORIAL · CATEGORIA · CLIENTE · METODO\_PAGO · LIBRO · LIBRO\_AUTOR · VENTA · DETALLE\_VENTA

\---

## 📑 Tabla de contenido

1. [Estructura del repositorio](#-estructura-del-repositorio)
2. [Normalización](#-normalización)
3. [Modelo final](#-modelo-final)
4. [Diagramas](#-diagramas)
5. [Justificaciones](#-justificaciones)
6. [Supuestos](#-supuestos)
7. [Cómo usar los archivos](#-cómo-usar-los-archivos)

\---

## 📁 Estructura del repositorio

```text
Tienda\\\\\\\\\\\\\\\_Libros\\\\\\\\\\\\\\\_Examen/
├── README.md                              ← este resumen
├── Excel/
│   └── Tienda\\\\\\\\\\\\\\\_Libros\\\\\\\\\\\\\\\_Normalizacion.xlsx   ← normalización paso a paso
├── Diagramas/
│   ├── 01\\\\\\\\\\\\\\\_Diagrama\\\\\\\\\\\\\\\_Conceptual\\\\\\\\\\\\\\\_ER.drawio   (+ .png)
│   └── 02\\\\\\\\\\\\\\\_Diagrama\\\\\\\\\\\\\\\_UML\\\\\\\\\\\\\\\_ER.drawio          (+ .png)
└── Documentacion/
    └── Documento\\\\\\\\\\\\\\\_Detallado.md             ← todo explicado en detalle
```

|Entregable del examen|Archivo|
|-|-|
|Parte 1 — Normalización hasta 3FN|`Excel/Tienda\\\\\\\\\\\\\\\_Libros\\\\\\\\\\\\\\\_Normalizacion.xlsx`|
|Parte 2 — Diagrama conceptual E-R|`Diagramas/01\\\\\\\\\\\\\\\_Diagrama\\\\\\\\\\\\\\\_Conceptual\\\\\\\\\\\\\\\_ER`|
|Parte 3 — Diagrama UML E-R|`Diagramas/02\\\\\\\\\\\\\\\_Diagrama\\\\\\\\\\\\\\\_UML\\\\\\\\\\\\\\\_ER`|
|Justificación de decisiones|Sección [Justificaciones](#-justificaciones)|

\---

## 🔄 Normalización

El Excel tiene una hoja por paso:

|Hoja|Paso|Qué contiene|
|-|-|-|
|`1\\\\\\\\\\\\\\\_Original`|Tabla inicial|La tabla del examen; en rojo, los datos repetidos|
|`2\\\\\\\\\\\\\\\_1FN`|Primera Forma Normal|Se agrega `id\\\\\\\\\\\\\\\_venta`; clave = `(id\\\\\\\\\\\\\\\_venta, ISBN)`|
|`3\\\\\\\\\\\\\\\_2FN`|Segunda Forma Normal|`LIBRO\\\\\\\\\\\\\\\_2FN`, `VENTA\\\\\\\\\\\\\\\_2FN` y `DETALLE\\\\\\\\\\\\\\\_VENTA\\\\\\\\\\\\\\\_2FN`|
|`4\\\\\\\\\\\\\\\_3FN`|Tercera Forma Normal|Las 9 tablas finales con sus datos|

### Qué se hizo en cada paso

|Paso|Problema encontrado|Solución|
|-|-|-|
|**1FN**|La tabla no tenía clave primaria|Se agrega `id\\\\\\\\\\\\\\\_venta`; clave compuesta `(id\\\\\\\\\\\\\\\_venta, ISBN)`|
|**2FN**|Datos del libro dependían solo de `ISBN`; datos del cliente y del pago dependían solo de `id\\\\\\\\\\\\\\\_venta`|Se separa en `LIBRO`, `VENTA` y `DETALLE\\\\\\\\\\\\\\\_VENTA`|
|**3FN**|Cliente, método de pago, editorial, categoría y autor eran textos repetidos|Se crean `CLIENTE`, `METODO\\\\\\\\\\\\\\\_PAGO`, `EDITORIAL`, `CATEGORIA`, `AUTOR` y la tabla puente `LIBRO\\\\\\\\\\\\\\\_AUTOR`|

\---

## 🧩 Modelo final

|Tabla|Clave primaria (PK)|Claves foráneas (FK)|Contenido|
|-|-|-|-|
|AUTOR|`id\\\\\\\\\\\\\\\_autor`|–|Autores|
|EDITORIAL|`id\\\\\\\\\\\\\\\_editorial`|–|Editoriales|
|CATEGORIA|`id\\\\\\\\\\\\\\\_categoria`|–|Categorías de libros|
|CLIENTE|`id\\\\\\\\\\\\\\\_cliente`|–|Compradores|
|METODO\_PAGO|`id\\\\\\\\\\\\\\\_metodo`|–|Formas de pago|
|LIBRO|`isbn`|`id\\\\\\\\\\\\\\\_editorial`, `id\\\\\\\\\\\\\\\_categoria`|Inventario|
|LIBRO\_AUTOR|`isbn` + `id\\\\\\\\\\\\\\\_autor`|`isbn`, `id\\\\\\\\\\\\\\\_autor`|Une libros y autores (N:M)|
|VENTA|`id\\\\\\\\\\\\\\\_venta`|`id\\\\\\\\\\\\\\\_cliente`, `id\\\\\\\\\\\\\\\_metodo`|Encabezado de la venta|
|DETALLE\_VENTA|`id\\\\\\\\\\\\\\\_detalle`|`id\\\\\\\\\\\\\\\_venta`, `isbn`|Libros de cada venta|

### Cardinalidades

|Relación|Cardinalidad|Se implementa con|
|-|-|-|
|EDITORIAL – LIBRO|1 : N|`LIBRO.id\\\\\\\\\\\\\\\_editorial`|
|CATEGORIA – LIBRO|1 : N|`LIBRO.id\\\\\\\\\\\\\\\_categoria`|
|AUTOR – LIBRO|N : M|tabla `LIBRO\\\\\\\\\\\\\\\_AUTOR`|
|CLIENTE – VENTA|1 : N|`VENTA.id\\\\\\\\\\\\\\\_cliente`|
|METODO\_PAGO – VENTA|1 : N|`VENTA.id\\\\\\\\\\\\\\\_metodo`|
|VENTA – DETALLE\_VENTA|1 : N (mínimo 1)|`DETALLE\\\\\\\\\\\\\\\_VENTA.id\\\\\\\\\\\\\\\_venta`|
|LIBRO – DETALLE\_VENTA|1 : N|`DETALLE\\\\\\\\\\\\\\\_VENTA.isbn`|

### Restricciones

`isbn` único · `correo` único · `precio` ≥ 0 · `stock` ≥ 0 · `cantidad` > 0 · toda venta tiene al menos un detalle.

\---

## 🖼️ Diagramas

### Diagrama conceptual E-R

Entidades (rectángulos), atributos (óvalos; subrayado = PK, punteado = calculado) y relaciones (rombos) con sus cardinalidades.

!\[Diagrama conceptual E-R](Diagramas/01\_Diagrama\_Conceptual\_ER.png)

### Diagrama UML E-R

Tablas finales con sus campos, claves (🔑 PK, rombo rojo FK) y notación de pata de gallo.

!\[Diagrama UML E-R](Diagramas/02\_Diagrama\_UML\_ER.png)

\---

## ✍️ Justificaciones

|Decisión|Por qué|
|-|-|
|Crear `id\\\\\\\\\\\\\\\_venta`|El examen no trae número de venta; sin una clave no se identifica cada transacción.|
|Separar `VENTA` y `DETALLE\\\\\\\\\\\\\\\_VENTA`|Una venta puede incluir varios libros: el encabezado va en `VENTA` y cada libro en `DETALLE\\\\\\\\\\\\\\\_VENTA`.|
|Tabla puente `LIBRO\\\\\\\\\\\\\\\_AUTOR`|Un libro puede tener varios autores y un autor varios libros; así no hay que rediseñar después.|
|`EDITORIAL`, `CATEGORIA`, `METODO\\\\\\\\\\\\\\\_PAGO` como tablas|Evitan repetir textos y errores de escritura.|
|Claves numéricas `id\\\\\\\\\\\\\\\_...`; `isbn` en `LIBRO`|Son simples y estables; el ISBN ya es único por naturaleza.|
|`precio\\\\\\\\\\\\\\\_unitario` en `DETALLE\\\\\\\\\\\\\\\_VENTA`|Guarda el precio cobrado aunque el precio del libro cambie después.|
|`monto\\\\\\\\\\\\\\\_total` y `subtotal` calculados|Son datos derivados; con fórmula siempre coinciden con los detalles.|
|Fecha como texto `AAAA-MM-DD` en el Excel|Excel no maneja fechas anteriores a 1900 y una es de 1813. En el UML es `DATE`.|

\---

## 📝 Supuestos

* No hay número de venta en el examen: se crea `id\\\\\\\\\\\\\\\_venta` (una venta por fila original).
* No hay cantidad en el examen: se asume **1 libro por venta**, así el monto coincide con el precio.

\---

## ▶️ Cómo usar los archivos

|Archivo|Cómo abrirlo|
|-|-|
|Excel|Abrir en Excel, o en Google Sheets: **Drive → Nuevo → Subir archivo →** abrir con Hojas de cálculo de Google|
|Diagramas `.drawio`|https://app.diagrams.net/ → **Archivo → Abrir desde → Dispositivo**|
|Diagramas `.png`|Se ven directamente en GitHub|
|Documento detallado|Se lee directamente en GitHub|



