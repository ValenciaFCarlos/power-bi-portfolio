# Desempeño de la Cadena de Suministro y Riesgo Operativo

🇲🇽 Español · 🇬🇧 [Read in English](README.md)

**Análisis de punta a punta en Power BI de ventas, inventario, proveedores, almacenes y riesgo logístico**

> Proyecto de portafolio construido sobre un dataset público sintético. Basado en el tablero original de Y0USSEF-HAZEM, ampliado por Valencia F. Carlos.

## Resumen del proyecto
El reporte sigue la cadena de suministro desde el pedido pagado hasta el evento de riesgo. Responde cuatro preguntas: de dónde vienen los ingresos y el margen, qué posiciones de inventario requieren atención, qué tan confiables son en realidad las entregas, y qué proveedores y almacenes concentran las pérdidas. Los datos cubren pedidos de julio de 2024 a julio de 2026 y eventos de riesgo registrados durante 2025.

Los archivos de origen traen campos que se contradicen: totales de línea que no cuadran, una marca de retraso que deja fuera la mayoría de los envíos tardíos y un estatus de inventario que subestima el sobreinventario. En lugar de confiar en esos campos, el modelo reconstruye cada cifra a partir de sus componentes. Cada regla está documentada en la página Notes & Findings del reporte.

Esta versión amplía el tablero original de cuatro páginas con tres páginas nuevas: Supplier Profitability, Warehouse Performance y Notes & Findings.

## De un vistazo
- **Concentración del riesgo:** los eventos de severidad Critical y High son el **25 %** de los 5,000 eventos de riesgo, pero el **82 %** de la pérdida estimada de $1.9M.
- **Descuentos que aprietan el margen:** los niveles de descuento High y Top aportan el **45 %** de las ventas netas, pero solo el **26 %** de la utilidad bruta.
- **Retrasos ocultos:** con una regla estricta de "cualquier día tarde", el **37 %** de los envíos elegibles llega tarde; la marca "Delayed" de origen solo muestra el **7 %**.
- **Sobreinventario:** el **52.1 %** de las 25,000 posiciones de inventario tiene más del 150 % de su necesidad de reorden; el estatus de origen solo marca el 16.8 %.

| Alcance del proyecto | Detalle |
|---|---|
| Páginas del reporte | 7 (Home, Revenue & Customer Behavior, Inventory & Suppliers, Logistics & Risk, Supplier Profitability, Warehouse Performance, Notes & Findings) |
| Fuente de datos | End-to-End Supply Chain dataset de shivangirathore28 (Kaggle, Apache 2.0) |
| Modelo de datos | 5 tablas de hechos y 11 dimensiones, 20 relaciones en una sola dirección |
| Escala | 15,000 pedidos, 44,965 líneas de pedido, 25,000 posiciones de inventario, 15,000 envíos, 5,000 eventos de riesgo, 5,000 productos, 50 proveedores, 25 ciudades con almacén |
| Medidas | 48 medidas DAX en carpetas por página |
| Moneda | USD, convertidos de INR a un tipo fijo de 88.2 |

## Vista previa del tablero
El reporte está en inglés; los nombres de página se dejan como aparecen en él.

### 1. Home
Página de inicio. Cada tarjeta abre una página de análisis y la franja inferior abre Notes & Findings.

![Home](screenshots/01_home.png)

### 2. Revenue & Customer Behavior
Ventas netas ($18.8M), utilidad bruta ($2.4M), tasa de recompra y valor por pedido, con la tendencia mensual, la mezcla por segmento de cliente y el margen en cada nivel de descuento.

![Revenue & Customer Behavior](screenshots/02_revenue_customer.png)

### 3. Inventory & Suppliers
Posiciones de inventario por estatus, los 1,557 SKU con riesgo de reabasto, la pérdida por desabasto y la calificación de proveedores contra su tiempo de entrega.

![Inventory & Suppliers](screenshots/03_inventory_suppliers.png)

### 4. Logistics & Risk
Eventos de riesgo y pérdida estimada por severidad, categoría y paquetería, y la tasa estricta de entregas a tiempo (63 %) junto a la tasa con un día de tolerancia (93 %).

![Logistics & Risk](screenshots/04_logistics_risk.png)

### 5. Supplier Profitability *(nueva)*
Qué proveedores convienen una vez que se cuentan las pérdidas por riesgo: margen neto contra pérdida por riesgo como porcentaje de las ventas, una tabla de evaluación y los proveedores y tipos de riesgo detrás de las pérdidas.

![Supplier Profitability](screenshots/05_supplier_profitability.png)

### 6. Warehouse Performance *(nueva)*
Riesgo de reabasto contra riesgo de sobreinventario por almacén, un mapa de calor por almacén y categoría, y el Top 10 de almacenes por riesgo de reabasto y por pérdida por desabasto.

![Warehouse Performance](screenshots/06_warehouse_performance.png)

### 7. Notes & Findings *(nueva)*
Cinco hallazgos clave calculados en vivo desde el modelo, las revisiones de calidad de datos con su estatus, el diagrama del modelo, las limitaciones y los créditos.

![Notes & Findings](screenshots/07_notes_findings.png)

## Retos de datos y decisiones analíticas
El autor original identificó primero estos problemas. Aquí se volvieron a verificar contra los archivos CSV y el modelo antes de reutilizarlos.

### 1. Los totales de línea de origen no coinciden con sus propios componentes
**Problema:** las 44,965 líneas de pedido (100 %) difieren de cantidad × precio − descuento + impuesto por más de ±0.01 INR, la precisión del dato. El `line_total` de origen suma $8.82M, mientras que la cifra reconstruida es de $24.61M. (Con una tolerancia más amplia de ±1 INR, siguen difiriendo 44,959 líneas.)

**Decisión:** recalcular cada línea en Power Query y usar el valor neto de la línea (sin impuesto) como venta.

**Impacto:** las ventas netas pagadas son de $18.8M y la utilidad bruta de $2.4M (margen de 13.0 %). Con el campo de origen, los ingresos quedarían subestimados en cerca de dos tercios.

### 2. El estatus "Delayed" deja fuera la mayoría de los envíos tardíos
**Problema:** solo 600 envíos están marcados como "Delayed", aunque muchos más llegan después de su fecha esperada.

**Decisión:** un envío cuenta como a tiempo solo si llega en la fecha esperada o antes. Se excluyen los envíos devueltos. Como referencia, se muestra al lado la tasa con un día de tolerancia.

**Impacto:** el 37 % de los envíos elegibles llega tarde (tasa estricta a tiempo de 62.7 %), contra 7 % con la marca de origen.

### 3. El estatus de sobreinventario de origen lo subestima
**Problema:** el estatus de origen marca como "Overstock" el 16.8 % de las posiciones, sin una regla declarada.

**Decisión:** una posición tiene sobreinventario cuando su existencia disponible supera el 150 % de su nivel de reorden más su cantidad de reorden.

**Impacto:** el 52.1 % de las posiciones tiene sobreinventario. El umbral de 150 % es una decisión de modelado, así que el reporte lo marca como "Review" para confirmarlo con el negocio.

### 4. Las columnas de dinero vienen en rupias indias
**Problema:** precios, costos, impuestos y pérdidas vienen en INR.

**Decisión:** convertir cada columna de dinero a USD en Power Query a un tipo fijo de 88.2 INR por USD.

**Impacto:** todas las cifras del reporte están en USD y son comparables.

### 5. El valor del inventario no es comparable con las ventas
**Problema:** el inventario valuado a costo ($2.19B) es desproporcionado frente al costo de ventas anual, así que la rotación de inventario sale cerca de 0.0075 veces.

**Decisión:** la rotación y los días de cobertura quedan fuera del reporte. El valor del inventario solo se usa para ordenar categorías.

**Impacto:** el reporte no muestra métricas que parecen precisas pero no significan nada.

## Hallazgos y acciones recomendadas
Los hallazgos describen lo que muestran los datos. Como el dataset es sintético, las acciones son ejemplos de cómo actuaría un equipo ante cifras parecidas.

### 1. Las pérdidas por proveedor se concentran en pocos nombres *(nuevo)*
- Las pérdidas por riesgo de proveedores suman **$1.9M**, el **10.2 %** de las ventas netas; el margen neto de los 50 proveedores es de **13.0 %**.
- Algunos proveedores pierden por eventos de riesgo casi tanto como venden:

| Proveedor | Ventas netas | Pérdida por riesgo | Pérdida / ventas |
|---|---:|---:|---:|
| Toshiba | $7.5K | $5.9K | **78.6 %** |
| Sharp | $41.2K | $28.3K | **68.7 %** |
| Reliance Retail | $325.8K | $140.9K | **43.3 %** |
| Godrej & Boyce | $2.42M | $201.7K | 8.3 % |

**Acción:** revisar contratos y condiciones de calidad de los proveedores cuya pérdida por riesgo supera el 40 % de sus ventas. Godrej & Boyce tiene la mayor pérdida absoluta, pero es pequeña frente a lo que vende.

### 2. Las pérdidas por desabasto se reparten entre muchos almacenes *(nuevo)*
- Los eventos de desabasto cuestan **$117.9K**. Las 5 primeras de 25 ciudades con almacén concentran el **38 %** de ese monto; encabezan Chandigarh ($10.4K), Indore ($10.3K) y Coimbatore ($9.0K).
- Coimbatore aparece en las dos listas: es tercera en pérdida por desabasto y tercera en riesgo de reabasto (8.4 %). Patna (9.5 %) y Bhopal (9.0 %) tienen el mayor riesgo de reabasto.
- En total, 1,797 posiciones están en Low o Out of Stock, un riesgo de reabasto de 7.2 %, mientras que el 52 % de las posiciones tiene sobreinventario.

**Acción:** empezar por Coimbatore, donde el inventario bajo ya se convierte en pérdidas, y reasignar el excedente de las posiciones con sobreinventario antes de colocar pedidos nuevos.

### 3. Una cuarta parte de los eventos de riesgo explica la mayor parte de la pérdida
- Los eventos de severidad Critical y High (25 % de los casos) concentran el 82 % de la pérdida estimada.

**Acción:** asignar la capacidad de respuesta por severidad, no por número de casos.

### 4. Los descuentos profundos venden volumen, pero no utilidad
- Los niveles de descuento High y Top aportan el 45 % de las ventas netas y solo el 26 % de la utilidad bruta.

**Acción:** probar descuentos menores en esos niveles y medir el efecto en el volumen antes de cambiar la política.

### Preguntas para profundizar
- ¿Las pérdidas por riesgo de proveedores se repiten cada mes, o las explican unos pocos eventos grandes?
- ¿Mover sobreinventario entre almacenes reduce las pérdidas por desabasto?

## Modelo de datos y aspectos técnicos

### Modelo de datos
Un esquema de galaxia: cinco tablas de hechos comparten las dimensiones de producto, almacén y fecha. Los atributos de pedido y de envío con pocos valores se agrupan en dimensiones basura (junk).

| Tabla de hechos | Grano |
|---|---|
| `fact_orders` | Una fila por pedido de cliente |
| `fact_order_items` | Una fila por línea de pedido |
| `fact_inventory` | Una fila por posición de inventario (producto y almacén) |
| `fact_shipment` | Una fila por envío |
| `fact_risk_events` | Una fila por evento de riesgo |

**Dimensiones (11):** `dim_customers`, `dim_products`, `dim_suppliers`, `dim_warehouses`, `dim_date`, `dim_orders_junk`, `dim_ship_junk`, `dim_shipment_tracking`, `dim_risk_classify`, `dim_risk_detail`, `dim_risk_resolution`.

```mermaid
erDiagram
    dim_date ||--o{ fact_orders : order_date
    dim_date ||--o{ fact_shipment : shipped_date
    dim_date ||--o{ fact_risk_events : event_date
    dim_customers ||--o{ fact_orders : customer_id
    dim_orders_junk ||--o{ fact_orders : orders_junk_id
    fact_orders ||--o{ fact_order_items : order_id
    dim_products ||--o{ fact_order_items : product_id
    dim_products ||--o{ fact_inventory : product_id
    dim_products ||--o{ fact_risk_events : product_id
    dim_suppliers ||--o{ dim_products : supplier_id
    dim_warehouses ||--o{ fact_inventory : warehouse_id
    dim_warehouses ||--o{ fact_shipment : warehouse_id
    dim_warehouses ||--o{ fact_risk_events : warehouse_id
    dim_shipment_tracking ||--o{ fact_shipment : ship_track_id
    dim_ship_junk ||--o{ fact_shipment : ship_junk_id
    dim_risk_classify ||--o{ fact_risk_events : risk_classify_id
    dim_risk_detail ||--o{ fact_risk_events : risk_detail_id
    dim_risk_resolution ||--o{ fact_risk_events : risk_resulotion_id
    dim_shipment_tracking ||--o{ fact_risk_events : ship_track_id
    dim_ship_junk ||--o{ fact_risk_events : ship_junk_id
```

### Aspectos técnicos clave
- **Power Query:** un solo parámetro, `RutaDatos`, dirige todas las consultas a la carpeta del dataset, así que el modelo se actualiza en otro equipo cambiando un único valor. Los totales de línea se reconstruyen y las monedas se convierten antes de cargar.
- **Medidas:** 48 medidas DAX agrupadas por página. Las cifras de Notes & Findings también son medidas, así que se actualizan con los datos en lugar de estar escritas a mano en el reporte.
- **Páginas de proveedores y almacenes:** las pérdidas por riesgo llegan a los proveedores a través del producto, y la pérdida por desabasto se calcula por almacén a partir de los eventos de riesgo de tipo "Stockout".
- **Navegación:** una barra lateral en cada página de análisis con un ícono por página y un indicador de página activa en el color de acento de esa página. Todos los íconos y el fondo de Home son propios.
- **Validación:** las cifras clave ($18.8M de ventas, 1,557 SKU con riesgo de reabasto, $1.9M de pérdida estimada, 62.7 % a tiempo estricto) se comprobaron con DAX después de cada actualización. Las cifras de calidad de datos se recalcularon desde los archivos CSV.

<details>
<summary>Alcance y notas de interpretación</summary>

- El dataset es sintético: las cifras ilustran el método, no una empresa real.
- Julio de 2024 y julio de 2026 son meses incompletos.
- Los envíos no están relacionados con los pedidos en el modelo, así que no se filtran entre sí.
- El umbral de sobreinventario de 150 % es una regla de modelado pendiente de confirmar con el negocio.
</details>

## Cómo abrir el reporte
1. Clona el repositorio y abre `pbip/Supply_Chain_Performance_and_Operational_Risk_Analysis.pbip` en Power BI Desktop.
2. El parámetro `RutaDatos` apunta a `C:\power-bi-portfolio\02_supply_chain_operational_risk\datos\`. Si clonaste el repositorio en otra carpeta, ve a **Transformar datos → Editar parámetros** y escribe en `RutaDatos` la ruta completa de la carpeta `datos\` de este proyecto, terminada en `\`.
3. Selecciona **Actualizar**. Las cifras clave deben ser $18.8M de ventas netas, 1,557 SKU con riesgo de reabasto, $1.9M de pérdida estimada y 62.7 % a tiempo estricto.

En el release `supply-chain-v1.0` hay un `.pbix` listo para abrir.

## Documentación y fuente de datos
- **Dataset:** [End-to-End Supply Chain dataset](https://www.kaggle.com/datasets/shivangirathore28/end-to-end-supply-chain-dataset) de shivangirathore28 en Kaggle, publicado con licencia Apache 2.0.
- **Tablero original:** basado en el tablero original de Y0USSEF-HAZEM, ampliado por Valencia F. Carlos. Las tres páginas nuevas, el análisis de proveedores y almacenes, y la nueva verificación de las decisiones de datos son parte de esta ampliación.
- **Reporte:** proyecto de Power BI (PBIP) en [`pbip/`](pbip/); la página Notes & Findings documenta cada regla de datos.
- **Medidas:** todas las medidas DAX con su formato en [`docs/measures.md`](docs/measures.md).
- **Datos:** los 11 archivos CSV de origen con su licencia en [`datos/`](datos/).

## Sobre el autor
**Carlos Valencia** · Valencia F. Carlos DevOps BI

- LinkedIn: [valencia-f-carlos](https://www.linkedin.com/in/valencia-f-carlos-77a1b213b/)
- GitHub: [ValenciaFCarlos](https://github.com/ValenciaFCarlos)
