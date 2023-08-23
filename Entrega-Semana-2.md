Completitud del perfilamiento de datos

Cantidad de registros y cantidad de columnas por tipo de datos
Número de Registros: 204292
Número de Columnas: 9
3 Columnas de tipo Integer
3 Columnas de tipo Double
3 Columnas de tipo String

Significado de una fila 

Una fila nos indica las cantidades movidas de un producto. Se encuentran datos de cantidades movidas por el producto por un cliente en una factura o por un proveedor en una orden de compra.  

Estadisticas descriptivas por columna (numérica, categórica, fechas) 

+-------+---------------------+------------------+-------------------+------------------+-----------------+-----------------+------------------+--------------------+-----------------+
|summary|TransaccionProductoID|        ProductoID|  TipoTransaccionID|         ClienteID|        InvoiceID|      ProveedorID|   OrdenDeCompraID|    FechaTransaccion|         Cantidad|
+-------+---------------------+------------------+-------------------+------------------+-----------------+-----------------+------------------+--------------------+-----------------+
|  count|               204292|            204292|             204292|            204292|           204292|           204292|            204292|              204292|           204292|
|   mean|   212458.04047637695|110.70090850351458| 10.035253460732676| 517.3252941867523|42957.26929590978|4.951898734177215|1345.9973277074544|                null|719.4997650421946|
| stddev|    71352.37579752573| 63.49014746219581|0.18563716955046372|353.50136995999276| 16826.9772221931|1.406311225432683|420.37740964792835|                null| 4729.36659747762|
|    min|                89146|                 1|                 10|               0.0|              0.0|                 |                  |2013-12-31 07:00:...|           -360.0|
|    25%|               150639|                56|                 10|             145.0|          30120.0|              4.0|             986.0|                null|            -60.0|
|    50%|               212323|               110|                 10|             511.0|          43546.0|              4.0|            1347.0|                null|             -9.0|
|    75%|               274216|               166|                 10|             877.0|          56983.0|              7.0|            1710.0|                null|             -5.0|
|    max|               336251|               227|                 12|            1061.0|          70510.0|              7.0|             999.0|         Sep 30,2015|          67368.0|
+-------+---------------------+------------------+-------------------+------------------+-----------------+-----------------+------------------+--------------------+-----------------+


Se puede ver que la información de los IDs no es valida para análisis,  sin embargo en el campo cantidad se puede ver que la mayor cantidad de movientos, más del 75% son salidas de inventario que se producen en cantidades pequeñas, la m, lo que corresponde a ventas minorista=s,  en cambio los valores de las entr
Completitud del análisis de la calidad de datos (40 puntos) 
Completitud

número de vacíos para columna ProveedorID: 197182
número de vacíos para columna OrdenDeCompraID: 197182
número de vacíos para columna ClienteID: 7156
número de vacíos para columna InvoiceID: 7156

Se puede ver que el número de filas vacias de de ProveedorID y OrdenDeCompraID es igual lo mismo que el ClienteID e InvoiceID lo que nos hace deducir que esos campos son dependientes. 

También ser puede ver que existen filas que no tienen ni ProveedorID ni ClienteID



Unicidad
La columna TransaccionProductoID tiene 173659 valores distintos, donde se espera que sea el identificador de la tabla, lo que quiere decir que tiene valores  duplicados que es un comportamiento no esperado. 
Consistencia

Se validaron los ids de los productos se encontró:
-	La información de los ids de los productos es consistente. 

Validez
Se revisaron las reglas de negocio y se encontró:
-	Se encontraron 204292 en lugar de 228265 que son los indicados en la regla de negocios
-	Se encontró que solo 140038 cumplen con el formato de fecha indicado
-	Solo se encontraron transacciones para 4 proveedores y no los 13 informados
-	Existen 664 clientes con movimientos y no 228265 como indica la regla de negocio


Conclusión del entendimiento de datos
Justificación de si es posible resolver los análisis basados en tableros de control propuestos.

Con el tablero propuesto se puede generar el análisis necesario, sin embargo hay que agregar información adicional a la tabla de movimientos para poder extraer información de precios y valores de venta. 

Incluir la síntesis de lo que representa la fila promedio de los datos analizados. 

Una fila representa la entrada o salida de un producto del inventario. Cada movimiento está realicionado a una venta (devolución de venta), compra (devolución de compra) o ajuste a inventario hecho sobre el producto. 


Lista de preguntas o comentarios realizados a la organización

-	Es valido que una fila no tenga ni ProveedorID ni ClienteID?
-	Existen registros con el campo Cantidad en 0,  estos registros se deben tener en cuenta?
-	El valor del campo TransaccionProductoID no es único en la tabla,  qué significado tiene cuando ese valor se encuentra en varias filas?



Cantidad de registros y cantidad de columnas por tipo de datos
Número de Registros: 204292
Número de Columnas: 9
3 Columnas de tipo Integer
3 Columnas de tipo Double
3 Columnas de tipo String

Significado de una fila 

Una fila nos indica las cantidades movidas de un producto. Se encuentran datos de cantidades movidas por el producto por un cliente en una factura o por un proveedor en una orden de compra.  

Estadisticas descriptivas por columna (numérica, categórica, fechas) 

+-------+---------------------+------------------+-------------------+------------------+-----------------+-----------------+------------------+--------------------+-----------------+
|summary|TransaccionProductoID|        ProductoID|  TipoTransaccionID|         ClienteID|        InvoiceID|      ProveedorID|   OrdenDeCompraID|    FechaTransaccion|         Cantidad|
+-------+---------------------+------------------+-------------------+------------------+-----------------+-----------------+------------------+--------------------+-----------------+
|  count|               204292|            204292|             204292|            204292|           204292|           204292|            204292|              204292|           204292|
|   mean|   212458.04047637695|110.70090850351458| 10.035253460732676| 517.3252941867523|42957.26929590978|4.951898734177215|1345.9973277074544|                null|719.4997650421946|
| stddev|    71352.37579752573| 63.49014746219581|0.18563716955046372|353.50136995999276| 16826.9772221931|1.406311225432683|420.37740964792835|                null| 4729.36659747762|
|    min|                89146|                 1|                 10|               0.0|              0.0|                 |                  |2013-12-31 07:00:...|           -360.0|
|    25%|               150639|                56|                 10|             145.0|          30120.0|              4.0|             986.0|                null|            -60.0|
|    50%|               212323|               110|                 10|             511.0|          43546.0|              4.0|            1347.0|                null|             -9.0|
|    75%|               274216|               166|                 10|             877.0|          56983.0|              7.0|            1710.0|                null|             -5.0|
|    max|               336251|               227|                 12|            1061.0|          70510.0|              7.0|             999.0|         Sep 30,2015|          67368.0|
+-------+---------------------+------------------+-------------------+------------------+-----------------+-----------------+------------------+--------------------+-----------------+


Se puede ver que la información de los IDs no es valida para análisis,  sin embargo en el campo cantidad se puede ver que la mayor cantidad de movientos, más del 75% son salidas de inventario que se producen en cantidades pequeñas, la m, lo que corresponde a ventas minorista=s,  en cambio los valores de las entr
Completitud del análisis de la calidad de datos (40 puntos) 
Completitud

número de vacíos para columna ProveedorID: 197182
número de vacíos para columna OrdenDeCompraID: 197182
número de vacíos para columna ClienteID: 7156
número de vacíos para columna InvoiceID: 7156

Se puede ver que el número de filas vacias de de ProveedorID y OrdenDeCompraID es igual lo mismo que el ClienteID e InvoiceID lo que nos hace deducir que esos campos son dependientes. 

También ser puede ver que existen filas que no tienen ni ProveedorID ni ClienteID



Unicidad
La columna TransaccionProductoID tiene 173659 valores distintos, donde se espera que sea el identificador de la tabla, lo que quiere decir que tiene valores  duplicados que es un comportamiento no esperado. 
Consistencia

Se validaron los ids de los productos se encontró:
-	La información de los ids de los productos es consistente. 

Validez
Se revisaron las reglas de negocio y se encontró:
-	Se encontraron 204292 en lugar de 228265 que son los indicados en la regla de negocios
-	Se encontró que solo 140038 cumplen con el formato de fecha indicado
-	Solo se encontraron transacciones para 4 proveedores y no los 13 informados
-	Existen 664 clientes con movimientos y no 228265 como indica la regla de negocio


Conclusión del entendimiento de datos
Justificación de si es posible resolver los análisis basados en tableros de control propuestos.

Con el tablero propuesto se puede generar el análisis necesario, sin embargo hay que agregar información adicional a la tabla de movimientos para poder extraer información de precios y valores de venta. 

Incluir la síntesis de lo que representa la fila promedio de los datos analizados. 

Una fila representa la entrada o salida de un producto del inventario. Cada movimiento está realicionado a una venta (devolución de venta), compra (devolución de compra) o ajuste a inventario hecho sobre el producto. 


Lista de preguntas o comentarios realizados a la organización

-	Es valido que una fila no tenga ni ProveedorID ni ClienteID?
-	Existen registros con el campo Cantidad en 0,  estos registros se deben tener en cuenta?
-	El valor del campo TransaccionProductoID no es único en la tabla,  qué significado tiene cuando ese valor se encuentra en varias filas?



