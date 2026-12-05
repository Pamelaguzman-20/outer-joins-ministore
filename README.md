1) ¿Por qué usaste LEFT JOIN para la Consulta 1 y no INNER JOIN? ¿Qué se perdería si usaras INNER JOIN?
Utilicé LEFT JOIN porque conserva todos los registros de la tabla izquierda (productos), incluso aquellos que no tienen ventas asociadas. En esos casos, las columnas de la tabla ventas aparecen con valores NULL, que es justamente lo que necesito identificar.
Si utilizara INNER JOIN, solamente aparecerían los productos que tienen ventas asociadas y se perderían los productos 108 (Hub USB-C 7p) y 109 (Parlante Bluetooth), que justamente son los que necesito identificar.

2) ¿Por qué usaste RIGHT JOIN para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?
Utilicé RIGHT JOIN porque necesitaba conservar todos los registros de ventas, incluso aquellos cuyo producto no existe en el catálogo.
En mi consulta, la tabla productos está a la izquierda y la tabla ventas está a la derecha. Por eso, RIGHT JOIN permite conservar todas las ventas y detectar aquellas que no tienen un producto asociado, puntualmente en mi consulta agregue WHERE para identificar directamente las ventas que no tienen un producto asociado.

3) ¿Qué representan los valores NULL en cada resultado? Explicá con un ejemplo concreto de los datos qué significa que venta_id sea NULL en la Consulta 1 y que producto_id de productos sea NULL en la Consulta 2.
Los valores NULL representan la ausencia de coincidencias entre las tablas relacionadas.
Consulta 1: Cuando venta_id aparece como NULL, significa que el producto no tiene ninguna venta asociada. Por ejemplo, el producto 108 (Hub USB-C 7p) nunca fue vendido.
Consulta 2: Cuando productos.producto_id aparece como NULL, significa que existe una venta, pero el producto no está registrado en el catálogo. Por ejemplo, la venta 10 corresponde al producto 999, que no existe en la tabla productos. 

4) ¿Cuándo usarías FULL OUTER JOIN en un caso real de negocio?
Utilizaría FULL OUTER JOIN para tener una vista completa de los productos y las ventas, sin perder ningún registro de ninguna de las dos tablas. En este ejemplo, me permite identificar tanto los productos que nunca fueron vendidos (108 y 109) como las ventas que tienen un producto que no existe en el catálogo (999). De esta manera, puedo detectar faltantes y posibles errores en los datos.
