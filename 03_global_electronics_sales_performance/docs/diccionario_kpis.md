# Diccionario de KPIs — Global Electronics

Definiciones de las medidas del modelo (`pbip/Global_Electronics.SemanticModel/definition/tables/_Measures_.tmdl`), 44 en total. Los nombres de las medidas y de los visuales están en inglés.

- **USD M** = millones de dólares. Las tarjetas y gráficas muestran los importes en millones con la unidad en el título o la etiqueta.
- **Total Revenue** no es una suma de una columna de ventas: se calcula como cantidad × precio unitario de lista (`Products[Unit Price USD]`) de cada línea de pedido. Igual para el costo con `Unit Cost USD`. No incluye descuentos ni conversión de moneda.
- Las medidas de la carpeta de visualización **Remix** son las creadas para este remix (inactividad, retención, clasificación ABC y tarjetas de crecimiento anual). Las demás son las medidas base del proyecto original.

## Medidas base

| Medida | Qué mide | Fórmula en palabras | Formato |
|---|---|---|---|
| `Total Revenue` | Ingresos | Suma de cantidad × precio unitario de lista | USD |
| `Total Cost` | Costo | Suma de cantidad × costo unitario | USD |
| `Total Profit` | Utilidad | Total Revenue − Total Cost | USD |
| `Profit Margin %` | Margen de utilidad | Total Profit ÷ Total Revenue | % (1 decimal) |
| `Total Orders` | Pedidos | Número de pedidos distintos | Entero |
| `Total Quantity` | Unidades | Suma de la cantidad vendida | Entero |
| `Avg Order Value` | Valor medio por pedido | Total Revenue ÷ Total Orders | USD |
| `Total Customers` | Clientes con compra | Clientes distintos en ventas | Entero |
| `Revenue per Customer` | Ingreso por cliente | Total Revenue ÷ Total Customers | USD |
| `Revenue PY` | Ingresos del año anterior | Total Revenue en el mismo periodo del año anterior | USD |
| `Revenue YoY % (Select a Year)` | Crecimiento anual | (Total Revenue − Revenue PY) ÷ Revenue PY; solo con un año seleccionado | % |
| `Revenue YTD` | Ingresos acumulados del año | Total Revenue acumulado desde enero | USD |
| `Profit PY` | Utilidad del año anterior | Total Profit en el mismo periodo del año anterior | USD |
| `Online Revenue` | Ingresos online | Total Revenue de las ventas con canal Online | USD |
| `In-Store Revenue` | Ingresos en tienda | Total Revenue de las ventas con canal In-Store | USD |
| `Online Revenue %` | Participación online | Online Revenue ÷ Total Revenue | % |
| `Avg Delivery Days` | Días promedio de entrega | Promedio de (fecha de entrega − fecha de pedido); solo pedidos online | Días |
| `Orders Delivered` | Pedidos entregados | Pedidos contados por fecha de entrega (relación inactiva con el calendario) | Entero |
| `Products Sold` | Productos vendidos | Productos distintos con ventas | Entero |
| `Profit per Unit` | Utilidad por unidad | Total Profit ÷ Total Quantity | USD |
| `Repeat Customer %` | Clientes recurrentes | Clientes con más de un pedido ÷ Total Customers | % (2 decimales) |
| `Avg Customer Age` | Edad media | Edad promedio de los clientes con pedidos | Años |
| `Orders per Customer` | Pedidos por cliente | Total Orders ÷ Total Customers | Decimal |
| `Total Stores` | Tiendas | Tiendas distintas con ventas (excluye el canal online) | Entero |
| `Revenue per m2` | Ingreso por metro cuadrado | Ingresos de tienda ÷ metros cuadrados de las tiendas | USD |
| `YoY Color` | Color de apoyo | Verde si el crecimiento anual es ≥ 0 y rojo si es negativo | Texto |

## Medidas Remix

| Medida | Qué mide | Fórmula en palabras |
|---|---|---|
| `Reference Date` | Fecha de corte del análisis de inactividad | Fija: 20 de febrero de 2021 (última venta del dataset) |
| `Inactivity Threshold (days)` | Umbral de inactividad | Fijo: 365 días |
| `Last Purchase per Customer` | Última compra | Fecha de pedido máxima del cliente, sin filtro de fechas |
| `Customers with Purchase (base)` | Base de clientes | Clientes con al menos una compra |
| `Inactive Customers` | Clientes inactivos | Clientes cuya última compra es anterior a Reference Date − Inactivity Threshold |
| `% Inactive Customers` | Porcentaje de inactivos | Inactive Customers ÷ Customers with Purchase (base) |
| `Revenue at Risk` | Ingresos en riesgo | Ingresos históricos de los clientes inactivos |
| `YoY Retention Rate` | Retención anual | Clientes del año anterior que vuelven a comprar ÷ clientes del año anterior |
| `Product Revenue Share %` | Participación del producto | Total Revenue del producto ÷ Total Revenue de los productos seleccionados |
| `Product Revenue Rank` | Ranking del producto | Posición por ingresos entre los productos seleccionados |
| `Cumulative Revenue Share (Pareto)` | Participación acumulada | Ingresos acumulados del producto y los que lo superan ÷ ingresos totales |
| `ABC Class` | Clase ABC | A: hasta 80 % de los ingresos acumulados; B: hasta 95 %; C: el resto |
| `High Volume Low Margin` | Producto a revisar | 1 si vende más unidades que la mediana y su margen es menor que el margen general; 0 si no |
| `Last Full Year` | Último año completo | El año de la última venta si termina el 31 de diciembre; si no, el año anterior |
| `Revenue YoY % (Card)` | Crecimiento para tarjeta | Crecimiento anual del año elegido o, sin selección, del último año completo |
| `Revenue YoY Label` | Etiqueta de periodo | Texto «año vs año anterior», con «(to date)» si el año es parcial |
| `YoY Color (Card)` | Color de tarjeta | Verde si ≥ 0, rojo si < 0, gris si no hay dato |
| `Revenue YoY Display` | Texto de crecimiento | Crecimiento con signo (+0.0 %) o «n/a» |

## Convenciones

- El año 2021 es **parcial**: cubre del 1 de enero al 20 de febrero. Compararlo con años completos no es válido; las medidas de crecimiento anual usan el último año completo cuando no hay selección.
- Los países de las páginas de clientes y de matriz son el país del cliente; el país de la página de tiendas es el de la tienda.
- La clase ABC se calcula sobre todo el catálogo de productos seleccionados por los filtros; la referencia fija «708 de 2,492 productos» corresponde al catálogo completo sin filtros.
