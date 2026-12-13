# Guía de uso — Global Electronics

> Proyecto independiente con datos sintéticos (Maven Analytics). No describe a ninguna empresa real.

**Para qué sirve:** responder, con datos de práctica, cómo van las ventas de una tienda de electrónica, qué productos y clientes importan y dónde hay riesgos. Cada página trae su pregunta en el encabezado.

## 1. Moverte por el reporte
- Empieza en la **Portada** (Cover). Cada una de las ocho tarjetas es un botón que lleva a una página; la barra «Key finding» lleva a *Notes and Findings*.
- En cada página, la barra lateral tiene un botón por página. El logo de la esquina superior izquierda regresa a la Portada.
- Lee **Notes and Findings** antes de citar una cifra: trae los hallazgos con sus advertencias.

## 2. Filtros
- Las páginas de análisis tienen selectores arriba a la derecha (país, canal de venta y año). El selector de año se sincroniza entre páginas.
- Los gráficos se filtran entre sí al hacer clic en una barra o en una columna. Vuelve a hacer clic para quitar el filtro.
- En **Product Catalog** hay selectores de categoría y marca en la cabecera; afectan a toda la página.
- Los textos de **Notes and Findings** y la referencia «708 de 2,492 productos» son fijos: no cambian con los filtros.

## 3. Páginas
| Página | Qué ver |
|---|---|
| Overview | Ingresos, utilidad y pedidos del periodo, crecimiento anual, ingresos por categoría y canal |
| Products | Productos, marcas y categorías por utilidad y margen |
| Customers | Clientes por número de pedidos, ingresos por edad y género, lealtad por país y mapa |
| Stores and Online Delivery | Ingreso por metro cuadrado, participación online y días de entrega |
| Inactive Customers | Clientes sin compra en 365 días, ingresos en riesgo y retención anual |
| Product Catalog | Top 10 de productos, productos por categoría, catálogo y productos a revisar |
| Matrix Table | Ingresos y margen por país, categoría, año y canal, con totales |
| Notes and Findings | Cuatro hallazgos con su gráfico de apoyo y sus límites |

## 4. Colores
Cada página tiene su color de identidad (cian, violeta, azul, coral, ámbar, magenta, verde y lima) y se repite en su tarjeta de la Portada y en sus gráficos. Los degradados de color de fondo en tablas y matrices van de poco a mucho valor de la medida.

## 5. Tooltips y formato de las cifras
- Pasa el cursor sobre una barra o una tarjeta para ver el detalle (por ejemplo, la participación del producto en el Top 10).
- Los importes se muestran en millones de USD (USD M) o en miles (mil) según el visual; la unidad va en el título o en la etiqueta.
- El año 2021 es parcial (1 de enero a 20 de febrero): no lo compares con años completos.

## 6. Datos
Para actualizar el modelo desde los CSV de `datos/`, cambia el parámetro `RutaDatos` (ver el README). El proyecto no incluye caché de datos, así que la primera apertura sin actualizar puede mostrar el modelo vacío.
