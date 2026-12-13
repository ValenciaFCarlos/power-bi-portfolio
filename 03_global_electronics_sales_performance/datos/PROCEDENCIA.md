# Procedencia de los datos

Los seis archivos CSV de esta carpeta son el dataset de práctica **Global Electronics Retailer** de **Maven Analytics** (Maven Data Playground).

| Dato | Detalle |
|---|---|
| Fuente | Maven Analytics, Maven Data Playground: https://mavenanalytics.io/data-playground |
| Dataset | Global Electronics Retailer |
| Licencia | Dominio público (Public Domain), según la ficha del dataset |
| Naturaleza | **Datos sintéticos.** Describen una tienda ficticia; no corresponden a ninguna empresa, persona ni operación reales |
| Modificaciones | Ninguna: los archivos se incluyen tal como se publicaron |

| Archivo | Filas de datos (sin encabezado) | Contenido |
|---|---|---|
| `Sales.csv` | 62,884 | Líneas de pedido: número de pedido, fechas de pedido y entrega, cliente, tienda, producto, cantidad y moneda |
| `Customers.csv` | 15,266 | Clientes sintéticos: género, nombre, ciudad, estado, país, continente y fecha de nacimiento (los nombres son inventados) |
| `Products.csv` | 2,517 | Productos: marca, color, subcategoría, categoría, costo y precio unitario en USD |
| `Stores.csv` | 67 | Tiendas: país, estado, metros cuadrados y fecha de apertura |
| `Exchange_Rates.csv` | 11,215 | Tipos de cambio diarios por moneda |
| `Data_Dictionary.csv` | 37 | Diccionario de campos del dataset original |

El modelo lee estos archivos con el parámetro `RutaDatos` (ver el README del repositorio).
