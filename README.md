-- MiniStore - Soluciones con Outer JOINs
-- Autor: Franco Hernandez
-- Fecha: completar con la fecha de entrega

-- CONSULTA 1: LEFT JOIN
-- ¿Qué productos del catálogo nunca fueron vendidos?
-- Mostramos todos los productos y sus ventas asociadas.

SELECT
    p.producto_id,
    p.nombre,
    p.categoria,
    v.venta_id,
    v.cantidad
FROM productos p
LEFT JOIN ventas v
    ON p.producto_id = v.producto_id
ORDER BY p.producto_id, v.venta_id;


-- CONSULTA 2: RIGHT JOIN
-- ¿Existen ventas con productos que no figuran en el catálogo?
-- Buscamos ventas sin un producto asociado.

SELECT
    v.venta_id,
    v.producto_id,
    v.cliente_id,
    v.cantidad,
    p.nombre
FROM productos p
RIGHT JOIN ventas v
    ON p.producto_id = v.producto_id
WHERE p.producto_id IS NULL;


-- CONSULTA 3: FULL OUTER JOIN
-- Vista completa de auditoría.
-- Mostramos todos los productos y todas las ventas.

SELECT
    p.producto_id AS producto_catalogo,
    p.nombre,
    p.categoria,
    v.venta_id,
    v.producto_id AS producto_venta,
    v.cantidad,
    v.fecha_venta
FROM productos p
FULL OUTER JOIN ventas v
    ON p.producto_id = v.producto_id
ORDER BY
    COALESCE(p.producto_id, v.producto_id),
    v.venta_id;
