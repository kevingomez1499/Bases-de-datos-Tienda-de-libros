# 📚 Tienda de Libros — Examen de Bases de Datos

> Diseño de una base de datos para una tienda de libros que gestiona **inventario, ventas y clientes**, partiendo de una tabla única y normalizándola hasta la **Tercera Forma Normal (3FN)**.

---

## 📋 Resumen

| | |
|---|---|
| **Punto de partida** | 1 tabla con 14 columnas que mezcla libros, autores, clientes, ventas y pagos |
| **Resultado** | 9 tablas en 3FN, sin datos repetidos |
| **Normalización** | 1FN → 2FN → 3FN, hecha paso a paso en Excel (4 hojas) |
| **Diagramas** | Conceptual E-R y UML E-R, hechos en [diagrams.net](https://app.diagrams.net/) |
| **Documentación** | Resumen en este README y versión completa en [`Documentacion/Documento_Detallado.md`](Documentacion/Documento_Detallado.md) |

**Entidades del modelo final:** AUTOR · EDITORIAL · CATEGORIA · CLIENTE · METODO_PAGO · LIBRO · LIBRO_AUTOR · VENTA · DETALLE_VENTA

---

## 📑 Tabla de contenido

1. [Estructura del repositorio](#-estructura-del-repositorio)
2. [Normalización](#-normalización)
3. [Modelo final](#-modelo-final)
4. [Diagramas](#-diagramas)
5. [Justificaciones](#-justificaciones)
6. [Supuestos](#-supuestos)
7. [Cómo usar los archivos](#-cómo-usar-los-archivos)

---

## 📁 Estructura del repositorio

```text
Tienda_Libros_Examen/
├── README.md                              ← este resumen
├── Excel/
│   └── Tienda_Libros_Normalizacion.xlsx   ← normalización paso a paso
├── Diagramas/
│   ├── 01_Diagrama_Conceptual_ER.drawio   (+ .png)
│   └── 02_Diagrama_UML_ER.drawio          (+ .png)
└── Documentacion/
    └── Documento_Detallado.md             ← todo explicado en detalle
```

| Entregable del examen | Archivo |
|---|---|
| Parte 1 — Normalización hasta 3FN | `Excel/Tienda_Libros_Normalizacion.xlsx` |
| Parte 2 — Diagrama conceptual E-R | `Diagramas/01_Diagrama_Conceptual_ER` |
| Parte 3 — Diagrama UML E-R | `Diagramas/02_Diagrama_UML_ER` |
| Justificación de decisiones | Sección [Justificaciones](#-justificaciones) |

---

## 🔄 Normalización

El Excel tiene una hoja por paso:

| Hoja | Paso | Qué contiene |
|---|---|---|
| `1_Original` | Tabla inicial | La tabla del examen; en rojo, los datos repetidos |
| `2_1FN` | Primera Forma Normal | Se agrega `id_venta`; clave = `(id_venta, ISBN)` |
| `3_2FN` | Segunda Forma Normal | `LIBRO_2FN`, `VENTA_2FN` y `DETALLE_VENTA_2FN` |
| `4_3FN` | Tercera Forma Normal | Las 9 tablas finales con sus datos |

### Qué se hizo en cada paso

| Paso | Problema encontrado | Solución |
|---|---|---|
| **1FN** | La tabla no tenía clave primaria | Se agrega `id_venta`; clave compuesta `(id_venta, ISBN)` |
| **2FN** | Datos del libro dependían solo de `ISBN`; datos del cliente y del pago dependían solo de `id_venta` | Se separa en `LIBRO`, `VENTA` y `DETALLE_VENTA` |
| **3FN** | Cliente, método de pago, editorial, categoría y autor eran textos repetidos | Se crean `CLIENTE`, `METODO_PAGO`, `EDITORIAL`, `CATEGORIA`, `AUTOR` y la tabla puente `LIBRO_AUTOR` |

---

## 🧩 Modelo final

| Tabla | Clave primaria (PK) | Claves foráneas (FK) | Contenido |
|---|---|---|---|
| AUTOR | `id_autor` | – | Autores |
| EDITORIAL | `id_editorial` | – | Editoriales |
| CATEGORIA | `id_categoria` | – | Categorías de libros |
| CLIENTE | `id_cliente` | – | Compradores |
| METODO_PAGO | `id_metodo` | – | Formas de pago |
| LIBRO | `isbn` | `id_editorial`, `id_categoria` | Inventario |
| LIBRO_AUTOR | `isbn` + `id_autor` | `isbn`, `id_autor` | Une libros y autores (N:M) |
| VENTA | `id_venta` | `id_cliente`, `id_metodo` | Encabezado de la venta |
| DETALLE_VENTA | `id_detalle` | `id_venta`, `isbn` | Libros de cada venta |

### Cardinalidades

| Relación | Cardinalidad | Se implementa con |
|---|---|---|
| EDITORIAL – LIBRO | 1 : N | `LIBRO.id_editorial` |
| CATEGORIA – LIBRO | 1 : N | `LIBRO.id_categoria` |
| AUTOR – LIBRO | N : M | tabla `LIBRO_AUTOR` |
| CLIENTE – VENTA | 1 : N | `VENTA.id_cliente` |
| METODO_PAGO – VENTA | 1 : N | `VENTA.id_metodo` |
| VENTA – DETALLE_VENTA | 1 : N (mínimo 1) | `DETALLE_VENTA.id_venta` |
| LIBRO – DETALLE_VENTA | 1 : N | `DETALLE_VENTA.isbn` |

### Restricciones

`isbn` único · `correo` único · `precio` ≥ 0 · `stock` ≥ 0 · `cantidad` > 0 · toda venta tiene al menos un detalle.

---

## 🖼️ Diagramas

### Diagrama conceptual E-R
Entidades (rectángulos), atributos (óvalos; subrayado = PK, punteado = calculado) y relaciones (rombos) con sus cardinalidades.

![Diagrama conceptual E-R](Diagramas/01_Diagrama_Conceptual_ER.png)

### Diagrama UML E-R
Tablas finales con sus campos, claves (🔑 PK, rombo rojo FK) y notación de pata de gallo.

![Diagrama UML E-R](Diagramas/02_Diagrama_UML_ER.png)

---

## ✍️ Justificaciones

| Decisión | Por qué |
|---|---|
| Crear `id_venta` | El examen no trae número de venta; sin una clave no se identifica cada transacción. |
| Separar `VENTA` y `DETALLE_VENTA` | Una venta puede incluir varios libros: el encabezado va en `VENTA` y cada libro en `DETALLE_VENTA`. |
| Tabla puente `LIBRO_AUTOR` | Un libro puede tener varios autores y un autor varios libros; así no hay que rediseñar después. |
| `EDITORIAL`, `CATEGORIA`, `METODO_PAGO` como tablas | Evitan repetir textos y errores de escritura. |
| Claves numéricas `id_...`; `isbn` en `LIBRO` | Son simples y estables; el ISBN ya es único por naturaleza. |
| `precio_unitario` en `DETALLE_VENTA` | Guarda el precio cobrado aunque el precio del libro cambie después. |
| `monto_total` y `subtotal` calculados | Son datos derivados; con fórmula siempre coinciden con los detalles. |
| Fecha como texto `AAAA-MM-DD` en el Excel | Excel no maneja fechas anteriores a 1900 y una es de 1813. En el UML es `DATE`. |

---

## 📝 Supuestos

- No hay número de venta en el examen: se crea `id_venta` (una venta por fila original).
- No hay cantidad en el examen: se asume **1 libro por venta**, así el monto coincide con el precio.

---

## ▶️ Cómo usar los archivos

| Archivo | Cómo abrirlo |
|---|---|
| Excel | Abrir en Excel, o en Google Sheets: **Drive → Nuevo → Subir archivo →** abrir con Hojas de cálculo de Google |
| Diagramas `.drawio` | https://app.diagrams.net/ → **Archivo → Abrir desde → Dispositivo** |
| Diagramas `.png` | Se ven directamente en GitHub |
| Documento detallado | Se lee directamente en GitHub |
