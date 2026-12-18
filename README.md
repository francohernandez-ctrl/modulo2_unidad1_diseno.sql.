# MiniStore - Análisis de inventario y ventas

## Objetivo

El objetivo de esta práctica es utilizar LEFT JOIN,
RIGHT JOIN y FULL OUTER JOIN para comparar los productos
del catálogo con las ventas registradas.

También buscamos identificar productos sin ventas y
ventas que tienen códigos de productos inexistentes.

## Consulta 1: LEFT JOIN

### ¿Por qué utilicé LEFT JOIN y no INNER JOIN?

Utilicé LEFT JOIN porque necesito mostrar todos los
productos del catálogo, tengan ventas o no.

Si utilizara INNER JOIN, los productos 108 y 109 no
aparecerían porque nunca fueron vendidos.

Con LEFT JOIN puedo identificar esos productos
observando que su venta_id aparece como NULL.

## Consulta 2: RIGHT JOIN

### ¿Por qué utilicé RIGHT JOIN?

Utilicé RIGHT JOIN porque necesito revisar todas
las ventas e identificar aquellas que no tienen
un producto registrado en el catálogo.

En mi consulta, productos es la tabla de la izquierda
y ventas es la tabla de la derecha.

Encontré que la venta 10 tiene el producto_id 999,
que no existe en el catálogo.

Esto podría indicar un error en la carga de datos.

## ¿Qué representan los valores NULL?

Los valores NULL indican que no se encontró una
coincidencia entre las tablas.

Por ejemplo:

- En LEFT JOIN, el producto 108 tiene venta_id NULL
  porque nunca fue vendido.

- En RIGHT JOIN, la venta 10 tiene NULL en el campo
  producto_id de la tabla productos porque el código
  999 no existe en el catálogo.

## Consulta 3: FULL OUTER JOIN

### ¿Cuándo utilizaría FULL OUTER JOIN?

Utilizaría FULL OUTER JOIN cuando necesito revisar
toda la información de dos tablas sin perder registros.

Por ejemplo, en una tienda permitiría detectar:

- Productos que nunca fueron vendidos.
- Ventas con productos inexistentes.
- Productos que tienen ventas correctamente registradas.

Esta información ayuda a controlar el inventario
y detectar posibles errores en los datos.

## Resultados esperados

Consulta 1:
11 filas que representan los 9 productos y sus
ventas asociadas. Los productos 108 y 109 aparecen
sin ventas.

Consulta 2:
1 registro huérfano: venta 10, producto_id 999.

Consulta 3:
12 filas que incluyen todas las coincidencias,
los productos sin ventas y la venta sin producto.

## Conclusión

Esta práctica me permitió comprender que las uniones
externas sirven para encontrar información que no
aparecería utilizando solamente INNER JOIN.

También entendí que los valores NULL pueden ayudar
a detectar datos faltantes y posibles errores.
