# Global Electronics · Sales Performance

Español · [Read in English](README.en.md)

**Desempeño de ventas de una tienda de electrónica 2016-2021: remix de un proyecto de Power BI con 9 páginas, portada de navegación y datos sintéticos**

![Portada del reporte](screenshots/00_cover.png)

> Proyecto independiente con datos sintéticos (Maven Analytics). No describe a ninguna empresa real.

## Visión general

**¿Cómo va el negocio, qué lo impulsa y dónde hay riesgo?**

El reporte revisa cuánto vende una tienda ficticia de electrónica, cuánto gana, qué productos, clientes, tiendas y canales sostienen los ingresos, qué clientes dejaron de comprar y cuánto tarda la entrega de los pedidos online. Termina con cuatro hallazgos verificados y sus límites. Es análisis descriptivo sobre datos de práctica; no es una recomendación ni una proyección.

## Alcance

Este análisis cubre las ventas de enero de 2016 al 20 de febrero de 2021 (2021 es parcial). Responde preguntas de ventas, utilidad, productos, clientes, tiendas y entrega. No evalúa costos operativos, inventario ni rentabilidad por tienda más allá del ingreso por metro cuadrado, porque el dataset no los trae. Los importes usan precios de lista y costos unitarios del catálogo, sin descuentos ni conversión de moneda.

## De un vistazo

- Reporte de Power BI con una portada de navegación, siete páginas de análisis y una página de notas y hallazgos (9 páginas).
- Datos sintéticos: dataset de práctica de Maven Analytics (dominio público).
- Importes en millones de USD (USD M), con la unidad en el título o la etiqueta de cada visual.
- Textos del reporte en inglés; documentación en español e inglés.

| Concepto | Detalle |
|---|---|
| Páginas del reporte | 9 (Cover, Overview, Products, Customers, Stores and Online Delivery, Inactive Customers, Product Catalog, Matrix Table, Notes and Findings) |
| Fuente | Maven Analytics, Global Electronics Retailer (dominio público) |
| Tabla de hechos | 1 (`Sales`, 62,884 líneas de pedido) |
| Medidas DAX | 44 |
| Periodo | Enero de 2016 a 20 de febrero de 2021 (2021 parcial) |

### Cifras clave

| Cifra | Valor |
|---|---|
| Ingresos totales | USD 55.76 M |
| Margen de utilidad | 58.58 % |
| Pedidos | 26,326 |
| Ingresos 2020 frente a 2019 | −49.1 % (USD 18.26 M a USD 9.29 M) |
| Productos clase A (hasta 80 % del ingreso acumulado) | 708 de 2,492 |
| Ingresos en tienda / online | USD 44.35 M / USD 11.40 M |

## Descarga

- **PBIP** (proyecto con el modelo en TMDL y el reporte en PBIR): carpeta [`pbip/`](pbip/). Ábrelo con [`pbip/Global_Electronics.pbip`](pbip/Global_Electronics.pbip) en Power BI Desktop (con la vista previa de proyectos PBIP activada).
- No se incluye un archivo `.pbix`: el único `.pbix` que existe es el del proyecto original y no se redistribuye aquí.

### Cómo apuntar el PBIP a tus datos

Las consultas de Power Query leen los CSV de [`datos/`](datos/) mediante el parámetro **`RutaDatos`**. Su valor por defecto es un marcador (`C:\REPLACE_WITH_YOUR_PATH\datos\`); hay que cambiarlo:

1. Abre `pbip/Global_Electronics.pbip` en Power BI Desktop.
2. **Inicio → Transformar datos → Administrar parámetros**.
3. En `RutaDatos` escribe la ruta completa de la carpeta `datos` de tu copia, **con barra final** (por ejemplo `D:\proyectos\global-electronics\datos\`).
4. Pulsa **Aceptar** y luego **Actualizar**.

El PBIP no incluye `cache.abf`, así que la primera vez el modelo se abre vacío hasta que se actualiza. No se guarda ninguna credencial.

## Vista previa

Haz clic en una imagen para verla completa. Algunas capturas muestran un punto como separador de miles (por ejemplo 26.326 = 26,326): ver *Supuestos y limitaciones*.

| | | |
|---|---|---|
| [![Cover](screenshots/00_cover.png)](screenshots/00_cover.png) | [![Overview](screenshots/01_overview.png)](screenshots/01_overview.png) | [![Products](screenshots/02_products.png)](screenshots/02_products.png) |
| Cover | Overview | Products |
| [![Customers](screenshots/03_customers.png)](screenshots/03_customers.png) | [![Stores and Online Delivery](screenshots/04_stores_online_delivery.png)](screenshots/04_stores_online_delivery.png) | [![Inactive Customers](screenshots/05_inactive_customers.png)](screenshots/05_inactive_customers.png) |
| Customers | Stores and Online Delivery | Inactive Customers |
| [![Product Catalog](screenshots/06_product_catalog.png)](screenshots/06_product_catalog.png) | [![Matrix Table](screenshots/07_matrix_table.png)](screenshots/07_matrix_table.png) | [![Notes and Findings](screenshots/08_notes_and_findings.png)](screenshots/08_notes_and_findings.png) |
| Product Catalog | Matrix Table | Notes and Findings |

| Página | Pregunta que responde |
|---|---|
| Cover | ¿Por dónde empiezo? Ocho tarjetas (una por página) y el hallazgo clave |
| Overview | ¿Cómo vamos? Ingresos, utilidad y pedidos, crecimiento anual, ingresos por categoría y canal |
| Products | ¿Qué impulsa la utilidad? Productos, marcas y categorías por utilidad y margen |
| Customers | ¿Quién vuelve? Clientes por número de pedidos, ingresos por edad y género, lealtad por país, mapa |
| Stores and Online Delivery | ¿Dónde y qué tan rápido? Ingreso por metro cuadrado, participación online, días de entrega |
| Inactive Customers | ¿A quién estamos perdiendo? Clientes sin compra en 365 días, ingresos en riesgo, retención anual |
| Product Catalog | ¿Qué hay que revisar? Top 10 por ingresos, productos por categoría, catálogo y productos de alto volumen y margen bajo |
| Matrix Table | Ingresos y margen por país, categoría, año y canal, con totales |
| Notes and Findings | ¿Qué dicen los datos? Cuatro hallazgos con su gráfico de apoyo y sus límites |

## Retos de los datos y decisiones analíticas

- **Ingreso a precio de lista.** `Total Revenue` es cantidad × precio unitario de lista de cada línea de pedido; el costo usa el costo unitario. No hay descuentos ni conversión de moneda, así que el margen es un margen de catálogo.
- **2021 es parcial.** Solo cubre del 1 de enero al 20 de febrero. Las medidas de crecimiento anual usan el último año completo cuando no hay un año seleccionado, y los textos de las notas lo advierten.
- **La entrega solo existe para pedidos online.** 13,165 líneas online traen fecha de entrega; las 49,719 de tienda no. Los días de entrega describen solo el canal online.
- **Clase ABC.** A: hasta 80 % del ingreso acumulado; B: hasta 95 %; C: el resto. Con ese corte (acumulado ≤ 80 %) la clase A tiene 708 productos; si se incluyera el producto que cruza el 80 %, serían 709.
- **Clientes inactivos.** Un cliente está inactivo si su última compra es anterior a 365 días antes del 20 de febrero de 2021 (fecha de referencia fija del modelo).
- **País.** En las páginas de clientes y de matriz es el país del cliente; en la página de tiendas, el de la tienda.
- **Escalas y unidades.** Los importes se muestran en USD M (o en miles) con la unidad en el título o la etiqueta; las tarjetas y las tablas siguen la misma convención.
- **Combinación de fuentes (`fastCombine`).** El modelo la tiene activada, como el proyecto base, para que la carga de Power Query siga funcionando; es seguro aquí porque todas las fuentes son CSV locales de la misma carpeta.
- **Sin caché.** Si al actualizar los conteos de filas no cambian, cierra Desktop, borra `cache.abf` (carpeta `.pbi` del modelo) y vuelve a abrir y actualizar. Este repositorio no incluye ese archivo.

## Hallazgos

**¿Qué dicen los datos?** Con datos sintéticos de práctica, estos son los hallazgos de la página *Notes and Findings* (calculados sobre todo el dataset, de 2016 a febrero de 2021; los filtros no los cambian):

1. **Los ingresos casi se redujeron a la mitad en 2020.** Cayeron de USD 18.26 M en 2019 a USD 9.29 M en 2020 (−49.1 %), después de crecer 42.8 % en 2019 sobre 2018. *Cautela:* 2021 suma USD 1.04 M pero solo cubre del 1 de enero al 20 de febrero, así que no es comparable con años completos.
2. **El margen se mantuvo estable mientras los ingresos se movían.** El margen global es de 58.58 % y el margen anual se quedó entre 58.4 % y 59.1 % en todos los años de 2016 a febrero de 2021. *Cautela:* margen = utilidad ÷ ingresos con precios de lista y costos unitarios; son datos sintéticos.
3. **Una minoría de productos sostiene los ingresos.** 708 de 2,492 productos (clase A) reúnen USD 44.59 M de los USD 55.76 M totales, cerca de 80 %. *Cautela:* las clases se calculan sobre el catálogo completo; aparte, 988 productos combinan un volumen superior a la mediana con un margen inferior al margen general (ver *Product Catalog*).
4. **Los datos de entrega cubren solo los pedidos online.** 13,165 líneas online tienen fecha de entrega y las 49,719 de tienda no. *Cautela:* no se puede medir el tiempo de entrega en tienda con estos datos.

Contexto del canal: las ventas en tienda suman USD 44.35 M y las online USD 11.40 M (cifras redondeadas; juntas dan USD 55.76 M).

**Conclusión:** en este dataset sintético el negocio es muy rentable en margen (cerca de 58 %), pero muy sensible al volumen: el ingreso de 2020 fue la mitad del de 2019 sin que el margen se moviera, y pocos productos concentran la mayor parte del ingreso. Son lecturas descriptivas de datos de práctica, no conclusiones sobre ninguna empresa.

## Supuestos y limitaciones

- Los datos son sintéticos; ninguna cifra describe a una empresa real.
- Ingresos y costos usan precios de lista y costos unitarios; no hay descuentos, impuestos ni conversión de moneda.
- 2021 es parcial (hasta el 20 de febrero de 2021).
- Los tiempos de entrega existen solo para pedidos online.
- Los separadores de miles siguen la configuración regional de quien ve el reporte; algunas capturas muestran un punto como separador de miles (por ejemplo, 26.326 = 26,326).
- La fecha de referencia y el umbral de inactividad (365 días) son fijos en el modelo.
- El modelo, la carga de Power Query y las medidas base provienen del proyecto original (ver *Créditos y transparencia*).

## Modelo de datos

La captura muestra el modelo en Power BI Desktop: una tabla de hechos (`Sales`), cuatro dimensiones y una tabla de tipos de cambio. `Sales` se relaciona con el calendario por la fecha del pedido (relación activa) y por la fecha de entrega (relación inactiva, usada por la medida `Orders Delivered`). `Exchange_Rates` no tiene relaciones.

![Modelo de datos](screenshots/modelo_datos.png)

| Tabla | Tipo | Contenido | Fuente (archivo en `datos\`) |
|---|---|---|---|
| `Sales` | Hecho | Líneas de pedido con fechas de pedido y entrega, cliente, tienda, producto, cantidad y moneda | `Sales.csv` |
| `Customers` | Dimensión | Clientes sintéticos: género, ubicación y fecha de nacimiento | `Customers.csv` |
| `Products` | Dimensión | Productos: marca, categoría, costo y precio unitario en USD | `Products.csv` |
| `Stores` | Dimensión | Tiendas: país, estado, metros cuadrados y fecha de apertura | `Stores.csv` |
| `Date` | Dimensión | Calendario calculado | Calculada |
| `Exchange_Rates` | Apoyo | Tipos de cambio diarios (no se relaciona con `Sales`) | `Exchange_Rates.csv` |
| `_Measures_` | Medidas | 44 medidas DAX (base y carpeta `Remix`) | — |

## Documentación y fuentes

- [`docs/diccionario_kpis.md`](docs/diccionario_kpis.md): definición y fórmula de cada medida.
- [`docs/guia_usuario.md`](docs/guia_usuario.md): cómo moverse por el reporte y usar los filtros.
- [`datos/PROCEDENCIA.md`](datos/PROCEDENCIA.md): fuente, licencia y conteo de filas de los CSV.

| Fuente | Qué aporta | Licencia / uso |
|---|---|---|
| Maven Analytics, Maven Data Playground, «Global Electronics Retailer» (https://mavenanalytics.io/data-playground) | Todos los CSV de `datos/` | Dominio público (Public Domain); datos sintéticos |
| Proyecto base: [Zhakingg/global-electronics-powerbi](https://github.com/Zhakingg/global-electronics-powerbi) | Modelo de datos, pasos de Power Query y medidas base del remix | Sin licencia declarada (ver riesgo residual) |

## Créditos y transparencia

- **Datos.** Maven Analytics, dataset de práctica «Global Electronics Retailer» (dominio público). Son datos sintéticos.
- **Base del remix.** Este reporte parte del proyecto [Zhakingg/global-electronics-powerbi](https://github.com/Zhakingg/global-electronics-powerbi). El modelo de datos (tablas, relaciones, columnas calculadas), los pasos de Power Query que cargan y limpian los CSV y las medidas base los creó ese autor.
- **Riesgo residual declarado.** El repositorio base no tiene licencia. Este remix conserva su modelo, su código de Power Query y sus medidas base; si el autor original solicita que se retire, se retirará. De ese proyecto no se incluyen aquí sus capturas, su perfil de Excel, su PDF, sus fondos y tema de diseño, su `.pbix` ni su historial. Son trabajo nuevo: las páginas del reporte, la portada, la navegación, el tema, el formato condicional, las notas y las medidas de la carpeta `Remix`.
- **Imágenes generadas con IA.** El fondo de la portada y los logos se generaron con herramientas de IA (OpenAI y Gemini). Son decorativos y no contienen datos; el texto del reporte es texto nativo de Power BI.
- **Herramientas.** Power BI Desktop (formatos PBIP, TMDL y PBIR), Power Query y DAX; asistentes de IA como apoyo en el diseño, la documentación y la revisión.

## Sobre el autor

**Valencia F. Carlos** · BI DevOps

- GitHub: https://github.com/ValenciaFCarlos
- LinkedIn: https://www.linkedin.com/in/valencia-f-carlos-77a1b213b/

*Proyecto independiente con datos sintéticos. No describe a ninguna empresa real.*
