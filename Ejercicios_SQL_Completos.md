# Ejercicios de Consultas SQL - Guía Completa

> **Fuente:** [josejuansanchez.org](https://josejuansanchez.org/bd/ejercicios-consultas-sql/index.html)
> Todos los ejercicios resueltos y explicados para aprender SQL desde cero.

---

# Tabla de Contenidos

- [1. Tienda de Informática](#1-tienda-de-informática)
- [2. Gestión de Empleados](#2-gestión-de-empleados)
- [3. Gestión de Ventas](#3-gestión-de-ventas)

---

# 1. Tienda de Informática

## 1.1 Modelo Entidad/Relación

```
┌──────────────────┐          ┌──────────────────────┐
│    fabricante     │          │      producto         │
├──────────────────┤          ├──────────────────────┤
│ * id       (PK)  │──1───N──│ * id           (PK)  │
│   nombre         │          │   nombre              │
└──────────────────┘          │   precio              │
                              │   id_fabricante (FK)  │
                              └──────────────────────┘
```

> Un **fabricante** puede tener muchos **productos**, pero cada **producto** pertenece a un solo **fabricante**.

---

## 1.2 Esquema de la Base de Datos

```sql
DROP DATABASE IF EXISTS tienda;
CREATE DATABASE tienda CHARACTER SET utf8mb4;
USE tienda;

CREATE TABLE fabricante (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL
);

CREATE TABLE producto (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  precio DOUBLE NOT NULL,
  id_fabricante INT UNSIGNED NOT NULL,
  FOREIGN KEY (id_fabricante) REFERENCES fabricante(id)
);
```

### Datos de la tabla `fabricante`

| id | nombre          |
|----|-----------------|
| 1  | Asus            |
| 2  | Lenovo          |
| 3  | Hewlett-Packard  |
| 4  | Samsung         |
| 5  | Seagate         |
| 6  | Crucial         |
| 7  | Gigabyte        |
| 8  | Huawei          |
| 9  | Xiaomi          |

### Datos de la tabla `producto`

| id | nombre                        | precio | id_fabricante | Fabricante      |
|----|-------------------------------|--------|---------------|-----------------|
| 1  | Disco duro SATA3 1TB          | 86.99  | 5             | Seagate         |
| 2  | Memoria RAM DDR4 8GB          | 120    | 6             | Crucial         |
| 3  | Disco SSD 1 TB                | 150.99 | 4             | Samsung         |
| 4  | GeForce GTX 1050Ti            | 185    | 7             | Gigabyte        |
| 5  | GeForce GTX 1080 Xtreme       | 755    | 6             | Crucial         |
| 6  | Monitor 24 LED Full HD        | 202    | 1             | Asus            |
| 7  | Monitor 27 LED Full HD        | 245.99 | 1             | Asus            |
| 8  | Portátil Yoga 520             | 559    | 2             | Lenovo          |
| 9  | Portátil Ideapd 320           | 444    | 2             | Lenovo          |
| 10 | Impresora HP Deskjet 3720     | 59.99  | 3             | Hewlett-Packard |
| 11 | Impresora HP Laserjet Pro M26nw| 180   | 3             | Hewlett-Packard |

---

## 1.3 Consultas sobre una tabla

### Ejercicio 1
**Lista el nombre de todos los productos que hay en la tabla `producto`.**

```sql
SELECT nombre
FROM producto;
```

### Ejercicio 2
**Lista los nombres y los precios de todos los productos de la tabla `producto`.**

```sql
SELECT nombre, precio
FROM producto;
```

### Ejercicio 3
**Lista todas las columnas de la tabla `producto`.**

```sql
SELECT *
FROM producto;
```

### Ejercicio 4
**Lista el nombre de los productos, el precio en euros y el precio en dólares estadounidenses (USD).**

```sql
SELECT nombre, precio, precio * 1.08 AS precio_usd
FROM producto;
```

### Ejercicio 5
**Lista el nombre de los productos, el precio en euros y el precio en dólares estadounidenses (USD). Utiliza los siguientes alias para las columnas: `nombre de producto`, `euros`, `dólares`.**

```sql
SELECT nombre AS 'nombre de producto',
       precio AS euros,
       precio * 1.08 AS dólares
FROM producto;
```

### Ejercicio 6
**Lista los nombres y los precios de todos los productos de la tabla `producto`, convirtiendo los nombres a mayúscula.**

```sql
SELECT UPPER(nombre), precio
FROM producto;
```

### Ejercicio 7
**Lista los nombres y los precios de todos los productos de la tabla `producto`, convirtiendo los nombres a minúscula.**

```sql
SELECT LOWER(nombre), precio
FROM producto;
```

### Ejercicio 8
**Lista el nombre de todos los fabricantes en una columna, y en otra columna obtenga en mayúsculas los dos primeros caracteres del nombre del fabricante.**

```sql
SELECT nombre, UPPER(LEFT(nombre, 2)) AS iniciales
FROM fabricante;
```

### Ejercicio 9
**Lista los nombres y los precios de todos los productos de la tabla `producto`, redondeando el valor del precio.**

```sql
SELECT nombre, ROUND(precio) AS precio_redondeado
FROM producto;
```

### Ejercicio 10
**Lista los nombres y los precios de todos los productos de la tabla `producto`, truncando el valor del precio para mostrarlo sin ninguna cifra decimal.**

```sql
SELECT nombre, TRUNCATE(precio, 0) AS precio_truncado
FROM producto;
```

### Ejercicio 11
**Lista el identificador de los fabricantes que tienen productos en la tabla `producto`.**

```sql
SELECT id_fabricante
FROM producto;
```

### Ejercicio 12
**Lista el identificador de los fabricantes que tienen productos en la tabla `producto`, eliminando los identificadores que aparecen repetidos.**

```sql
SELECT DISTINCT id_fabricante
FROM producto;
```

### Ejercicio 13
**Lista los nombres de los fabricantes ordenados de forma ascendente.**

```sql
SELECT nombre
FROM fabricante
ORDER BY nombre ASC;
```

### Ejercicio 14
**Lista los nombres de los fabricantes ordenados de forma descendente.**

```sql
SELECT nombre
FROM fabricante
ORDER BY nombre DESC;
```

### Ejercicio 15
**Lista los nombres de los productos ordenados en primer lugar por el nombre de forma ascendente y en segundo lugar por el precio de forma descendente.**

```sql
SELECT nombre, precio
FROM producto
ORDER BY nombre ASC, precio DESC;
```

### Ejercicio 16
**Devuelve una lista con las 5 primeras filas de la tabla `fabricante`.**

```sql
SELECT *
FROM fabricante
LIMIT 5;
```

### Ejercicio 17
**Devuelve una lista con 2 filas a partir de la cuarta fila de la tabla `fabricante`. La cuarta fila también se debe incluir en la respuesta.**

```sql
SELECT *
FROM fabricante
LIMIT 2 OFFSET 3;
```

### Ejercicio 18
**Lista el nombre y el precio del producto más barato. (Utilice solamente las cláusulas `ORDER BY` y `LIMIT`.)**

```sql
SELECT nombre, precio
FROM producto
ORDER BY precio ASC
LIMIT 1;
```

### Ejercicio 19
**Lista el nombre y el precio del producto más caro. (Utilice solamente las cláusulas `ORDER BY` y `LIMIT`.)**

```sql
SELECT nombre, precio
FROM producto
ORDER BY precio DESC
LIMIT 1;
```

### Ejercicio 20
**Lista el nombre de todos los productos del fabricante cuyo identificador de fabricante es igual a 2.**

```sql
SELECT nombre
FROM producto
WHERE id_fabricante = 2;
```

### Ejercicio 21
**Lista el nombre de los productos que tienen un precio menor o igual a 120 €.**

```sql
SELECT nombre
FROM producto
WHERE precio <= 120;
```

### Ejercicio 22
**Lista el nombre de los productos que tienen un precio mayor o igual a 400 €.**

```sql
SELECT nombre
FROM producto
WHERE precio >= 400;
```

### Ejercicio 23
**Lista el nombre de los productos que NO tienen un precio mayor o igual a 400 €.**

```sql
SELECT nombre
FROM producto
WHERE NOT precio >= 400;
```

### Ejercicio 24
**Lista todos los productos que tengan un precio entre 80 € y 300 €. Sin utilizar el operador `BETWEEN`.**

```sql
SELECT *
FROM producto
WHERE precio >= 80 AND precio <= 300;
```

### Ejercicio 25
**Lista todos los productos que tengan un precio entre 60 € y 200 €. Utilizando el operador `BETWEEN`.**

```sql
SELECT *
FROM producto
WHERE precio BETWEEN 60 AND 200;
```

### Ejercicio 26
**Lista todos los productos que tengan un precio mayor que 200 € y que el identificador de fabricante sea igual a 6.**

```sql
SELECT *
FROM producto
WHERE precio > 200 AND id_fabricante = 6;
```

### Ejercicio 27
**Lista todos los productos donde el identificador de fabricante sea 1, 3 o 5. Sin utilizar el operador `IN`.**

```sql
SELECT *
FROM producto
WHERE id_fabricante = 1 OR id_fabricante = 3 OR id_fabricante = 5;
```

### Ejercicio 28
**Lista todos los productos donde el identificador de fabricante sea 1, 3 o 5. Utilizando el operador `IN`.**

```sql
SELECT *
FROM producto
WHERE id_fabricante IN (1, 3, 5);
```

### Ejercicio 29
**Lista el nombre y el precio de los productos en céntimos (Habrá que multiplicar por 100 el valor del precio). Cree un alias para la columna que contiene el precio que se llame `céntimos`.**

```sql
SELECT nombre, precio * 100 AS céntimos
FROM producto;
```

### Ejercicio 30
**Lista los nombres de los fabricantes cuyo nombre empiece por la letra `S`.**

```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE 'S%';
```

### Ejercicio 31
**Lista los nombres de los fabricantes cuyo nombre termine por la vocal `e`.**

```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE '%e';
```

### Ejercicio 32
**Lista los nombres de los fabricantes cuyo nombre contenga el carácter `w`.**

```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE '%w%';
```

### Ejercicio 33
**Lista los nombres de los fabricantes cuyo nombre sea de 4 caracteres.**

```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE '____';
```

### Ejercicio 34
**Devuelve una lista con el nombre de todos los productos que contienen la cadena `Portátil` en el nombre.**

```sql
SELECT nombre
FROM producto
WHERE nombre LIKE '%Portátil%';
```

### Ejercicio 35
**Devuelve una lista con el nombre de todos los productos que contienen la cadena `Monitor` en el nombre y tienen un precio inferior a 215 €.**

```sql
SELECT nombre
FROM producto
WHERE nombre LIKE '%Monitor%' AND precio < 215;
```

### Ejercicio 36
**Lista el nombre y el precio de todos los productos que tengan un precio mayor o igual a 180 €. Ordene el resultado en primer lugar por el precio (en orden descendente) y en segundo lugar por el nombre (en orden ascendente).**

```sql
SELECT nombre, precio
FROM producto
WHERE precio >= 180
ORDER BY precio DESC, nombre ASC;
```

---

## 1.4 Consultas multitabla (Composición interna - INNER JOIN)

### Ejercicio 1
**Devuelve una lista con el nombre del producto, precio y nombre de fabricante de todos los productos de la base de datos.**

```sql
SELECT p.nombre, p.precio, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id;
```

### Ejercicio 2
**Devuelve una lista con el nombre del producto, precio y nombre de fabricante de todos los productos de la base de datos. Ordene el resultado por el nombre del fabricante, por orden alfabético.**

```sql
SELECT p.nombre, p.precio, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
ORDER BY f.nombre ASC;
```

### Ejercicio 3
**Devuelve una lista con el identificador del producto, nombre del producto, identificador del fabricante y nombre del fabricante, de todos los productos de la base de datos.**

```sql
SELECT p.id, p.nombre, f.id AS id_fabricante, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id;
```

### Ejercicio 4
**Devuelve el nombre del producto, su precio y el nombre de su fabricante, del producto más barato.**

```sql
SELECT p.nombre, p.precio, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
ORDER BY p.precio ASC
LIMIT 1;
```

### Ejercicio 5
**Devuelve el nombre del producto, su precio y el nombre de su fabricante, del producto más caro.**

```sql
SELECT p.nombre, p.precio, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
ORDER BY p.precio DESC
LIMIT 1;
```

### Ejercicio 6
**Devuelve una lista de todos los productos del fabricante `Lenovo`.**

```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Lenovo';
```

### Ejercicio 7
**Devuelve una lista de todos los productos del fabricante `Crucial` que tengan un precio mayor que 200 €.**

```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Crucial' AND p.precio > 200;
```

### Ejercicio 8
**Devuelve un listado con todos los productos de los fabricantes `Asus`, `Hewlett-Packard` y `Seagate`. Sin utilizar el operador `IN`.**

```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus' OR f.nombre = 'Hewlett-Packard' OR f.nombre = 'Seagate';
```

### Ejercicio 9
**Devuelve un listado con todos los productos de los fabricantes `Asus`, `Hewlett-Packard` y `Seagate`. Utilizando el operador `IN`.**

```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre IN ('Asus', 'Hewlett-Packard', 'Seagate');
```

### Ejercicio 10
**Devuelve un listado con el nombre y el precio de todos los productos de los fabricantes cuyo nombre termine por la vocal `e`.**

```sql
SELECT p.nombre, p.precio
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre LIKE '%e';
```

### Ejercicio 11
**Devuelve un listado con el nombre y el precio de todos los productos cuyo nombre de fabricante contenga el carácter `w` en su nombre.**

```sql
SELECT p.nombre, p.precio
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre LIKE '%w%';
```

### Ejercicio 12
**Devuelve un listado con el nombre de producto, precio y nombre de fabricante, de todos los productos que tengan un precio mayor o igual a 180 €. Ordene el resultado en primer lugar por el precio (en orden descendente) y en segundo lugar por el nombre (en orden ascendente).**

```sql
SELECT p.nombre, p.precio, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio >= 180
ORDER BY p.precio DESC, p.nombre ASC;
```

### Ejercicio 13
**Devuelve un listado con el identificador y el nombre de fabricante, solamente de aquellos fabricantes que tienen productos asociados en la base de datos.**

```sql
SELECT DISTINCT f.id, f.nombre
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante;
```

---

## 1.5 Consultas multitabla (Composición externa - OUTER JOIN)

### Ejercicio 1
**Devuelve un listado de todos los fabricantes que existen en la base de datos, junto con los productos que tiene cada uno de ellos. El listado deberá mostrar también aquellos fabricantes que no tienen productos asociados.**

```sql
SELECT f.*, p.*
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante;
```

### Ejercicio 2
**Devuelve un listado donde sólo aparezcan aquellos fabricantes que no tienen ningún producto asociado.**

```sql
SELECT f.*
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante
WHERE p.id IS NULL;
```

### Ejercicio 3
**¿Pueden existir productos que no estén relacionados con un fabricante? Justifique su respuesta.**

> **Respuesta:** No, no pueden existir productos sin fabricante porque la columna `id_fabricante` en la tabla `producto` está definida como `NOT NULL` y además tiene una restricción de clave foránea (`FOREIGN KEY`) que referencia a la tabla `fabricante`. Esto impide insertar un producto sin un fabricante válido.

---

## 1.6 Consultas resumen (Funciones de agregación)

### Ejercicio 1
**Calcula el número total de productos que hay en la tabla `producto`.**

```sql
SELECT COUNT(*) AS total_productos
FROM producto;
```

### Ejercicio 2
**Calcula el número total de fabricantes que hay en la tabla `fabricante`.**

```sql
SELECT COUNT(*) AS total_fabricantes
FROM fabricante;
```

### Ejercicio 3
**Calcula el número de valores distintos de identificador de fabricante aparecen en la tabla `producto`.**

```sql
SELECT COUNT(DISTINCT id_fabricante) AS fabricantes_con_productos
FROM producto;
```

### Ejercicio 4
**Calcula la media del precio de todos los productos.**

```sql
SELECT AVG(precio) AS precio_medio
FROM producto;
```

### Ejercicio 5
**Calcula el precio más barato de todos los productos.**

```sql
SELECT MIN(precio) AS precio_minimo
FROM producto;
```

### Ejercicio 6
**Calcula el precio más caro de todos los productos.**

```sql
SELECT MAX(precio) AS precio_maximo
FROM producto;
```

### Ejercicio 7
**Lista el nombre y el precio del producto más barato.**

```sql
SELECT nombre, precio
FROM producto
WHERE precio = (SELECT MIN(precio) FROM producto);
```

### Ejercicio 8
**Lista el nombre y el precio del producto más caro.**

```sql
SELECT nombre, precio
FROM producto
WHERE precio = (SELECT MAX(precio) FROM producto);
```

### Ejercicio 9
**Calcula la suma de los precios de todos los productos.**

```sql
SELECT SUM(precio) AS suma_precios
FROM producto;
```

### Ejercicio 10
**Calcula el número de productos que tiene el fabricante `Asus`.**

```sql
SELECT COUNT(*) AS total_productos
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

### Ejercicio 11
**Calcula la media del precio de todos los productos del fabricante `Asus`.**

```sql
SELECT AVG(p.precio) AS precio_medio
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

### Ejercicio 12
**Calcula el precio más barato de todos los productos del fabricante `Asus`.**

```sql
SELECT MIN(p.precio) AS precio_minimo
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

### Ejercicio 13
**Calcula el precio más caro de todos los productos del fabricante `Asus`.**

```sql
SELECT MAX(p.precio) AS precio_maximo
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

### Ejercicio 14
**Calcula la suma de todos los productos del fabricante `Asus`.**

```sql
SELECT SUM(p.precio) AS suma_precios
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

### Ejercicio 15
**Muestra el precio máximo, precio mínimo, precio medio y el número total de productos que tiene el fabricante `Crucial`.**

```sql
SELECT MAX(p.precio) AS precio_maximo,
       MIN(p.precio) AS precio_minimo,
       AVG(p.precio) AS precio_medio,
       COUNT(*)      AS total_productos
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Crucial';
```

### Ejercicio 16
**Muestra el número total de productos que tiene cada uno de los fabricantes. El listado también debe incluir los fabricantes que no tienen ningún producto. El listado deberá mostrar el nombre del fabricante y el número de productos que tiene.**

```sql
SELECT f.nombre, COUNT(p.id) AS total_productos
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre;
```

### Ejercicio 17
**Muestra el precio máximo, precio mínimo y precio medio de los productos de cada uno de los fabricantes.**

```sql
SELECT f.nombre,
       MAX(p.precio) AS precio_maximo,
       MIN(p.precio) AS precio_minimo,
       AVG(p.precio) AS precio_medio
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre;
```

### Ejercicio 18
**Muestra el precio máximo, precio mínimo, precio medio y el número total de productos de los fabricantes que tienen un precio medio superior a 200 €. No es necesario mostrar el nombre del fabricante, con el identificador del fabricante es suficiente.**

```sql
SELECT p.id_fabricante,
       MAX(p.precio) AS precio_maximo,
       MIN(p.precio) AS precio_minimo,
       AVG(p.precio) AS precio_medio,
       COUNT(*)      AS total_productos
FROM producto p
GROUP BY p.id_fabricante
HAVING AVG(p.precio) > 200;
```

### Ejercicio 19
**Muestra el nombre de cada fabricante, junto con el precio máximo, precio mínimo, precio medio y el número total de productos de los fabricantes que tienen un precio medio superior a 200 €.**

```sql
SELECT f.nombre,
       MAX(p.precio) AS precio_maximo,
       MIN(p.precio) AS precio_minimo,
       AVG(p.precio) AS precio_medio,
       COUNT(*)      AS total_productos
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre
HAVING AVG(p.precio) > 200;
```

### Ejercicio 20
**Calcula el número de productos que tienen un precio mayor o igual a 180 €.**

```sql
SELECT COUNT(*) AS total
FROM producto
WHERE precio >= 180;
```

### Ejercicio 21
**Calcula el número de productos que tiene cada fabricante con un precio mayor o igual a 180 €.**

```sql
SELECT f.nombre, COUNT(p.id) AS total_productos
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
WHERE p.precio >= 180
GROUP BY f.id, f.nombre;
```

### Ejercicio 22
**Lista el precio medio de los productos de cada fabricante, mostrando solamente el identificador del fabricante.**

```sql
SELECT id_fabricante, AVG(precio) AS precio_medio
FROM producto
GROUP BY id_fabricante;
```

### Ejercicio 23
**Lista el precio medio de los productos de cada fabricante, mostrando solamente el nombre del fabricante.**

```sql
SELECT f.nombre, AVG(p.precio) AS precio_medio
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre;
```

### Ejercicio 24
**Lista los nombres de los fabricantes cuyos productos tienen un precio medio mayor o igual a 150 €.**

```sql
SELECT f.nombre
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre
HAVING AVG(p.precio) >= 150;
```

### Ejercicio 25
**Devuelve un listado con los nombres de los fabricantes que tienen 2 o más productos.**

```sql
SELECT f.nombre
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre
HAVING COUNT(p.id) >= 2;
```

### Ejercicio 26
**Devuelve un listado con los nombres de los fabricantes y el número de productos que tiene cada uno con un precio superior o igual a 220 €. No es necesario mostrar el nombre de los fabricantes que no tienen productos que cumplan la condición.**

```sql
SELECT f.nombre, COUNT(p.id) AS total_productos
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
WHERE p.precio >= 220
GROUP BY f.id, f.nombre;
```

### Ejercicio 27
**Devuelve un listado con los nombres de los fabricantes y el número de productos que tiene cada uno con un precio superior o igual a 220 €. El listado debe mostrar el nombre de todos los fabricantes, es decir, si hay algún fabricante que no tiene productos con un precio superior o igual a 220 € deberá aparecer en el listado con un valor igual a 0 en el recuento de productos.**

```sql
SELECT f.nombre,
       COUNT(CASE WHEN p.precio >= 220 THEN 1 END) AS total_productos
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre;
```

### Ejercicio 28
**Devuelve un listado con los nombres de los fabricantes donde la suma del precio de todos sus productos es superior a 1000 €.**

```sql
SELECT f.nombre
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre
HAVING SUM(p.precio) > 1000;
```

### Ejercicio 29
**Devuelve un listado con el nombre del producto más caro que tiene cada fabricante. El resultado debe tener tres columnas: nombre del producto, precio y nombre del fabricante.**

```sql
SELECT p.nombre, p.precio, f.nombre AS nombre_fabricante
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio = (
    SELECT MAX(p2.precio)
    FROM producto p2
    WHERE p2.id_fabricante = f.id
);
```

---

## 1.7 Subconsultas

### 1.7.1 Con operadores básicos de comparación

#### Ejercicio 1
**Devuelve todos los productos del fabricante `Lenovo`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT *
FROM producto
WHERE id_fabricante = (
    SELECT id FROM fabricante WHERE nombre = 'Lenovo'
);
```

#### Ejercicio 2
**Devuelve todos los datos de los productos que tienen el mismo precio que el producto más caro del fabricante `Lenovo`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT *
FROM producto
WHERE precio = (
    SELECT MAX(precio)
    FROM producto
    WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

#### Ejercicio 3
**Lista el nombre del producto más caro del fabricante `Lenovo`.**

```sql
SELECT nombre
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
ORDER BY precio DESC
LIMIT 1;
```

#### Ejercicio 4
**Lista el nombre del producto más barato del fabricante `Hewlett-Packard`.**

```sql
SELECT nombre
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Hewlett-Packard')
ORDER BY precio ASC
LIMIT 1;
```

#### Ejercicio 5
**Devuelve todos los productos de la base de datos que tienen un precio mayor o igual al producto más caro del fabricante `Lenovo`.**

```sql
SELECT *
FROM producto
WHERE precio >= (
    SELECT MAX(precio)
    FROM producto
    WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

#### Ejercicio 6
**Lista todos los productos del fabricante `Asus` que tienen un precio superior al precio medio de todos sus productos.**

```sql
SELECT *
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Asus')
  AND precio > (
    SELECT AVG(precio)
    FROM producto
    WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Asus')
);
```

### 1.7.2 Subconsultas con ALL y ANY

#### Ejercicio 7
**Devuelve el producto más caro que existe en la tabla `producto` sin hacer uso de `MAX`, `ORDER BY` ni `LIMIT`.**

```sql
SELECT *
FROM producto
WHERE precio >= ALL (SELECT precio FROM producto);
```

#### Ejercicio 8
**Devuelve el producto más barato que existe en la tabla `producto` sin hacer uso de `MIN`, `ORDER BY` ni `LIMIT`.**

```sql
SELECT *
FROM producto
WHERE precio <= ALL (SELECT precio FROM producto);
```

#### Ejercicio 9
**Devuelve los nombres de los fabricantes que tienen productos asociados. (Utilizando `ALL` o `ANY`).**

```sql
SELECT nombre
FROM fabricante
WHERE id = ANY (SELECT id_fabricante FROM producto);
```

#### Ejercicio 10
**Devuelve los nombres de los fabricantes que no tienen productos asociados. (Utilizando `ALL` o `ANY`).**

```sql
SELECT nombre
FROM fabricante
WHERE id <> ALL (SELECT id_fabricante FROM producto);
```

### 1.7.3 Subconsultas con IN y NOT IN

#### Ejercicio 11
**Devuelve los nombres de los fabricantes que tienen productos asociados. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT nombre
FROM fabricante
WHERE id IN (SELECT id_fabricante FROM producto);
```

#### Ejercicio 12
**Devuelve los nombres de los fabricantes que no tienen productos asociados. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT nombre
FROM fabricante
WHERE id NOT IN (SELECT id_fabricante FROM producto);
```

### 1.7.4 Subconsultas con EXISTS y NOT EXISTS

#### Ejercicio 13
**Devuelve los nombres de los fabricantes que tienen productos asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT f.nombre
FROM fabricante f
WHERE EXISTS (
    SELECT 1 FROM producto p WHERE p.id_fabricante = f.id
);
```

#### Ejercicio 14
**Devuelve los nombres de los fabricantes que no tienen productos asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT f.nombre
FROM fabricante f
WHERE NOT EXISTS (
    SELECT 1 FROM producto p WHERE p.id_fabricante = f.id
);
```

### 1.7.5 Subconsultas correlacionadas

#### Ejercicio 15
**Lista el nombre de cada fabricante con el nombre y el precio de su producto más caro.**

```sql
SELECT f.nombre AS fabricante, p.nombre AS producto, p.precio
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio = (
    SELECT MAX(p2.precio)
    FROM producto p2
    WHERE p2.id_fabricante = f.id
);
```

#### Ejercicio 16
**Devuelve un listado de todos los productos que tienen un precio mayor o igual a la media de todos los productos de su mismo fabricante.**

```sql
SELECT p.*
FROM producto p
WHERE p.precio >= (
    SELECT AVG(p2.precio)
    FROM producto p2
    WHERE p2.id_fabricante = p.id_fabricante
);
```

#### Ejercicio 17
**Lista el nombre del producto más caro del fabricante `Lenovo`.**

```sql
SELECT p.nombre
FROM producto p
WHERE p.id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
  AND p.precio >= ALL (
    SELECT p2.precio
    FROM producto p2
    WHERE p2.id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

---
---

# 2. Gestión de Empleados

## 2.1 Modelo Entidad/Relación

```
┌─────────────────────────┐          ┌──────────────────────────┐
│     departamento        │          │       empleado           │
├─────────────────────────┤          ├──────────────────────────┤
│ * id          (PK)      │──1───N──│ * id              (PK)   │
│   nombre                │          │   nif             (UQ)   │
│   presupuesto           │          │   nombre                 │
│   gastos                │          │   apellido1              │
└─────────────────────────┘          │   apellido2              │
                                     │   id_departamento  (FK)  │
                                     └──────────────────────────┘
```

> Un **departamento** puede tener muchos **empleados**. Un **empleado** puede no tener departamento asignado (`NULL`).

---

## 2.2 Esquema de la Base de Datos

```sql
DROP DATABASE IF EXISTS empleados;
CREATE DATABASE empleados CHARACTER SET utf8mb4;
USE empleados;

CREATE TABLE departamento (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  presupuesto DOUBLE UNSIGNED NOT NULL,
  gastos DOUBLE UNSIGNED NOT NULL
);

CREATE TABLE empleado (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nif VARCHAR(9) NOT NULL UNIQUE,
  nombre VARCHAR(100) NOT NULL,
  apellido1 VARCHAR(100) NOT NULL,
  apellido2 VARCHAR(100),
  id_departamento INT UNSIGNED,
  FOREIGN KEY (id_departamento) REFERENCES departamento(id)
);
```

### Datos de la tabla `departamento`

| id | nombre           | presupuesto | gastos  |
|----|------------------|-------------|---------|
| 1  | Desarrollo       | 120000      | 6000    |
| 2  | Sistemas         | 150000      | 21000   |
| 3  | Recursos Humanos | 280000      | 25000   |
| 4  | Contabilidad     | 110000      | 3000    |
| 5  | I+D              | 375000      | 380000  |
| 6  | Proyectos        | 0           | 0       |
| 7  | Publicidad       | 0           | 1000    |

### Datos de la tabla `empleado`

| id | nif        | nombre       | apellido1 | apellido2 | id_departamento |
|----|------------|--------------|-----------|-----------|-----------------|
| 1  | 32481596F  | Aarón        | Rivero    | Gómez     | 1               |
| 2  | Y5575632D  | Adela        | Salas     | Díaz      | 2               |
| 3  | R6970642B  | Adolfo       | Rubio     | Flores    | 3               |
| 4  | 77705545E  | Adrián       | Suárez    | NULL      | 4               |
| 5  | 17087203C  | Marcos       | Loyola    | Méndez    | 5               |
| 6  | 38382980M  | María        | Santana   | Moreno    | 1               |
| 7  | 80576669X  | Pilar        | Ruiz      | NULL      | 2               |
| 8  | 71651431Z  | Pepe         | Ruiz      | Santana   | 3               |
| 9  | 56399183D  | Juan         | Gómez     | López     | 2               |
| 10 | 46384486H  | Diego        | Flores    | Salas     | 5               |
| 11 | 67389283A  | Marta        | Herrera   | Gil       | 1               |
| 12 | 41234836R  | Irene        | Salas     | Flores    | NULL            |
| 13 | 82635162B  | Juan Antonio | Sáez      | Guerrero  | NULL            |

---

## 2.3 Consultas sobre una tabla

### Ejercicio 1
**Lista el primer apellido de todos los empleados.**

```sql
SELECT apellido1
FROM empleado;
```

### Ejercicio 2
**Lista el primer apellido de los empleados eliminando los apellidos que estén repetidos.**

```sql
SELECT DISTINCT apellido1
FROM empleado;
```

### Ejercicio 3
**Lista todas las columnas de la tabla `empleado`.**

```sql
SELECT *
FROM empleado;
```

### Ejercicio 4
**Lista el nombre y los apellidos de todos los empleados.**

```sql
SELECT nombre, apellido1, apellido2
FROM empleado;
```

### Ejercicio 5
**Lista el identificador de los departamentos de los empleados que aparecen en la tabla `empleado`.**

```sql
SELECT id_departamento
FROM empleado;
```

### Ejercicio 6
**Lista el identificador de los departamentos de los empleados que aparecen en la tabla `empleado`, eliminando los identificadores que aparecen repetidos.**

```sql
SELECT DISTINCT id_departamento
FROM empleado;
```

### Ejercicio 7
**Lista el nombre y apellidos de los empleados en una única columna.**

```sql
SELECT CONCAT(nombre, ' ', apellido1, ' ', IFNULL(apellido2, '')) AS nombre_completo
FROM empleado;
```

### Ejercicio 8
**Lista el nombre y apellidos de los empleados en una única columna, convirtiendo todos los caracteres en mayúscula.**

```sql
SELECT UPPER(CONCAT(nombre, ' ', apellido1, ' ', IFNULL(apellido2, ''))) AS nombre_completo
FROM empleado;
```

### Ejercicio 9
**Lista el nombre y apellidos de los empleados en una única columna, convirtiendo todos los caracteres en minúscula.**

```sql
SELECT LOWER(CONCAT(nombre, ' ', apellido1, ' ', IFNULL(apellido2, ''))) AS nombre_completo
FROM empleado;
```

### Ejercicio 10
**Lista el identificador de los empleados junto al nif, pero el nif deberá aparecer en dos columnas, una mostrará únicamente los dígitos del nif y la otra la letra.**

```sql
SELECT id,
       LEFT(nif, LENGTH(nif) - 1)  AS digitos_nif,
       RIGHT(nif, 1)               AS letra_nif
FROM empleado;
```

### Ejercicio 11
**Lista el nombre de cada departamento y el valor del presupuesto actual del que dispone. Para calcular este dato tendrá que restar al valor del presupuesto inicial (columna presupuesto) los gastos que se han generado (columna gastos). Tenga en cuenta que en algunos casos pueden existir valores negativos. Utilice un alias apropiado para la nueva columna columna que está calculando.**

```sql
SELECT nombre, (presupuesto - gastos) AS presupuesto_actual
FROM departamento;
```

### Ejercicio 12
**Lista el nombre de los departamentos y el valor del presupuesto actual ordenado de forma ascendente.**

```sql
SELECT nombre, (presupuesto - gastos) AS presupuesto_actual
FROM departamento
ORDER BY presupuesto_actual ASC;
```

### Ejercicio 13
**Lista el nombre de todos los departamentos ordenados de forma ascendente.**

```sql
SELECT nombre
FROM departamento
ORDER BY nombre ASC;
```

### Ejercicio 14
**Lista el nombre de todos los departamentos ordenados de forma descendente.**

```sql
SELECT nombre
FROM departamento
ORDER BY nombre DESC;
```

### Ejercicio 15
**Lista los apellidos y el nombre de todos los empleados, ordenados de forma alfabética teniendo en cuenta en primer lugar sus apellidos y luego su nombre.**

```sql
SELECT apellido1, apellido2, nombre
FROM empleado
ORDER BY apellido1 ASC, apellido2 ASC, nombre ASC;
```

### Ejercicio 16
**Devuelve una lista con el nombre y el presupuesto, de los 3 departamentos que tienen mayor presupuesto.**

```sql
SELECT nombre, presupuesto
FROM departamento
ORDER BY presupuesto DESC
LIMIT 3;
```

### Ejercicio 17
**Devuelve una lista con el nombre y el presupuesto, de los 3 departamentos que tienen menor presupuesto.**

```sql
SELECT nombre, presupuesto
FROM departamento
ORDER BY presupuesto ASC
LIMIT 3;
```

### Ejercicio 18
**Devuelve una lista con el nombre y los gastos, de los 2 departamentos que tienen mayor gasto.**

```sql
SELECT nombre, gastos
FROM departamento
ORDER BY gastos DESC
LIMIT 2;
```

### Ejercicio 19
**Devuelve una lista con el nombre y los gastos, de los 2 departamentos que tienen menor gasto.**

```sql
SELECT nombre, gastos
FROM departamento
ORDER BY gastos ASC
LIMIT 2;
```

### Ejercicio 20
**Devuelve una lista con 5 filas a partir de la tercera fila de la tabla `empleado`. La tercera fila se debe incluir en la respuesta. La respuesta debe incluir todas las columnas de la tabla `empleado`.**

```sql
SELECT *
FROM empleado
LIMIT 5 OFFSET 2;
```

### Ejercicio 21
**Devuelve una lista con el nombre de los departamentos y el presupuesto, de aquellos que tienen un presupuesto mayor o igual a 150000 euros.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto >= 150000;
```

### Ejercicio 22
**Devuelve una lista con el nombre de los departamentos y el presupuesto, de aquellos que tienen un presupuesto menor de 5000 euros.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto < 5000;
```

### Ejercicio 23
**Devuelve una lista con el nombre de los departamentos y el presupuesto, de aquellos que tienen un presupuesto entre 100000 y 200000 euros. Sin utilizar el operador `BETWEEN`.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto >= 100000 AND presupuesto <= 200000;
```

### Ejercicio 24
**Devuelve una lista con el nombre de los departamentos que NO tienen un presupuesto entre 100000 y 200000 euros. Sin utilizar el operador `BETWEEN`.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE NOT (presupuesto >= 100000 AND presupuesto <= 200000);
```

### Ejercicio 25
**Devuelve una lista con el nombre de los departamentos que tienen un presupuesto entre 100000 y 200000 euros. Utilizando el operador `BETWEEN`.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto BETWEEN 100000 AND 200000;
```

### Ejercicio 26
**Devuelve una lista con el nombre de los departamentos que NO tienen un presupuesto entre 100000 y 200000 euros. Utilizando el operador `BETWEEN`.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto NOT BETWEEN 100000 AND 200000;
```

### Ejercicio 27
**Devuelve una lista con el nombre de los departamentos, gastos y presupuesto, de aquellos departamentos donde los gastos sean mayores que el presupuesto del que disponen.**

```sql
SELECT nombre, gastos, presupuesto
FROM departamento
WHERE gastos > presupuesto;
```

### Ejercicio 28
**Devuelve una lista con el nombre de los departamentos, gastos y presupuesto, de aquellos departamentos donde los gastos sean menores que el presupuesto del que disponen.**

```sql
SELECT nombre, gastos, presupuesto
FROM departamento
WHERE gastos < presupuesto;
```

### Ejercicio 29
**Devuelve una lista con el nombre de los departamentos, gastos y presupuesto, de aquellos departamentos donde los gastos sean iguales al presupuesto del que disponen.**

```sql
SELECT nombre, gastos, presupuesto
FROM departamento
WHERE gastos = presupuesto;
```

### Ejercicio 30
**Lista todos los empleados que no tienen segundo apellido (es `NULL`).**

```sql
SELECT *
FROM empleado
WHERE apellido2 IS NULL;
```

### Ejercicio 31
**Lista todos los empleados que tienen segundo apellido (no es `NULL`).**

```sql
SELECT *
FROM empleado
WHERE apellido2 IS NOT NULL;
```

### Ejercicio 32
**Lista todos los empleados que tienen como segundo apellido `López`.**

```sql
SELECT *
FROM empleado
WHERE apellido2 = 'López';
```

### Ejercicio 33
**Lista todos los empleados cuyo segundo apellido sea `Díaz` o `Moreno`. Sin utilizar el operador `IN`.**

```sql
SELECT *
FROM empleado
WHERE apellido2 = 'Díaz' OR apellido2 = 'Moreno';
```

### Ejercicio 34
**Lista todos los empleados cuyo segundo apellido sea `Díaz` o `Moreno`. Utilizando el operador `IN`.**

```sql
SELECT *
FROM empleado
WHERE apellido2 IN ('Díaz', 'Moreno');
```

### Ejercicio 35
**Lista los nombres, apellidos y nif de los empleados que trabajan en el departamento 3.**

```sql
SELECT nombre, apellido1, apellido2, nif
FROM empleado
WHERE id_departamento = 3;
```

### Ejercicio 36
**Lista los nombres, apellidos y nif de los empleados que trabajan en los departamentos 2, 4 o 5.**

```sql
SELECT nombre, apellido1, apellido2, nif
FROM empleado
WHERE id_departamento IN (2, 4, 5);
```

---

## 2.4 Consultas multitabla (Composición interna - INNER JOIN)

### Ejercicio 1
**Devuelve un listado con los empleados y los datos de los departamentos donde trabaja cada uno.**

```sql
SELECT e.*, d.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id;
```

### Ejercicio 2
**Devuelve un listado con los empleados y los datos de los departamentos donde trabaja cada uno. Ordena el resultado, en primer lugar por el nombre del departamento (en orden alfabético) y en segundo lugar por los apellidos y el nombre de los empleados.**

```sql
SELECT e.*, d.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
ORDER BY d.nombre ASC, e.apellido1 ASC, e.apellido2 ASC, e.nombre ASC;
```

### Ejercicio 3
**Devuelve un listado con el identificador y el nombre del departamento, solamente de aquellos departamentos que tienen empleados.**

```sql
SELECT DISTINCT d.id, d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento;
```

### Ejercicio 4
**Devuelve un listado con el identificador, el nombre del departamento y el valor del presupuesto actual del que dispone, solamente de aquellos departamentos que tienen empleados. El valor del presupuesto actual lo puede calcular restando al valor del presupuesto inicial (columna presupuesto) los gastos que ha generado (columna gastos).**

```sql
SELECT DISTINCT d.id, d.nombre, (d.presupuesto - d.gastos) AS presupuesto_actual
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento;
```

### Ejercicio 5
**Devuelve el nombre del departamento donde trabaja el empleado que tiene el nif `38382980M`.**

```sql
SELECT d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE e.nif = '38382980M';
```

### Ejercicio 6
**Devuelve el nombre del departamento donde trabaja el empleado `Pepe Ruiz Santana`.**

```sql
SELECT d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE e.nombre = 'Pepe' AND e.apellido1 = 'Ruiz' AND e.apellido2 = 'Santana';
```

### Ejercicio 7
**Devuelve un listado con los datos de los empleados que trabajan en el departamento de `I+D`. Ordena el resultado alfabéticamente.**

```sql
SELECT e.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
WHERE d.nombre = 'I+D'
ORDER BY e.apellido1 ASC, e.apellido2 ASC, e.nombre ASC;
```

### Ejercicio 8
**Devuelve un listado con los datos de los empleados que trabajan en el departamento de `Sistemas`, `Contabilidad` o `I+D`. Ordena el resultado alfabéticamente.**

```sql
SELECT e.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
WHERE d.nombre IN ('Sistemas', 'Contabilidad', 'I+D')
ORDER BY e.apellido1 ASC, e.apellido2 ASC, e.nombre ASC;
```

### Ejercicio 9
**Devuelve una lista con el nombre de los empleados que tienen los departamentos que NO tienen un presupuesto entre 100000 y 200000 euros.**

```sql
SELECT e.nombre, e.apellido1, e.apellido2
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
WHERE d.presupuesto NOT BETWEEN 100000 AND 200000;
```

### Ejercicio 10
**Devuelve un listado con el nombre de los departamentos donde existe algún empleado cuyo segundo apellido sea `NULL`. Tenga en cuenta que no debe mostrar nombres de departamentos que estén repetidos.**

```sql
SELECT DISTINCT d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE e.apellido2 IS NULL;
```

---

## 2.5 Consultas multitabla (Composición externa - OUTER JOIN)

### Ejercicio 1
**Devuelve un listado con todos los empleados junto con los datos de los departamentos donde trabajan. Este listado también debe incluir los empleados que no tienen ningún departamento asociado.**

```sql
SELECT e.*, d.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id;
```

### Ejercicio 2
**Devuelve un listado donde sólo aparezcan aquellos empleados que no tienen ningún departamento asociado.**

```sql
SELECT e.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id
WHERE d.id IS NULL;
```

### Ejercicio 3
**Devuelve un listado donde sólo aparezcan aquellos departamentos que no tienen ningún empleado asociado.**

```sql
SELECT d.*
FROM departamento d
LEFT JOIN empleado e ON d.id = e.id_departamento
WHERE e.id IS NULL;
```

### Ejercicio 4
**Devuelve un listado con todos los empleados junto con los datos de los departamentos donde trabajan. El listado debe incluir los empleados que no tienen ningún departamento asociado y los departamentos que no tienen ningún empleado asociado. Ordene el listado alfabéticamente por el nombre del departamento.**

```sql
SELECT e.*, d.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id
UNION
SELECT e.*, d.*
FROM empleado e
RIGHT JOIN departamento d ON e.id_departamento = d.id
ORDER BY 8 ASC;
```

### Ejercicio 5
**Devuelve un listado con los empleados que no tienen ningún departamento asociado y los departamentos que no tienen ningún empleado asociado. Ordene el listado alfabéticamente por el nombre del departamento.**

```sql
SELECT e.*, d.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id
WHERE d.id IS NULL
UNION
SELECT e.*, d.*
FROM empleado e
RIGHT JOIN departamento d ON e.id_departamento = d.id
WHERE e.id IS NULL
ORDER BY 8 ASC;
```

---

## 2.6 Consultas resumen (Funciones de agregación)

### Ejercicio 1
**Calcula la suma del presupuesto de todos los departamentos.**

```sql
SELECT SUM(presupuesto) AS suma_presupuestos
FROM departamento;
```

### Ejercicio 2
**Calcula la media del presupuesto de todos los departamentos.**

```sql
SELECT AVG(presupuesto) AS media_presupuestos
FROM departamento;
```

### Ejercicio 3
**Calcula el valor mínimo del presupuesto de todos los departamentos.**

```sql
SELECT MIN(presupuesto) AS presupuesto_minimo
FROM departamento;
```

### Ejercicio 4
**Calcula el nombre del departamento y el presupuesto que tiene asignado, del departamento con menor presupuesto.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto = (SELECT MIN(presupuesto) FROM departamento);
```

### Ejercicio 5
**Calcula el valor máximo del presupuesto de todos los departamentos.**

```sql
SELECT MAX(presupuesto) AS presupuesto_maximo
FROM departamento;
```

### Ejercicio 6
**Calcula el nombre del departamento y el presupuesto que tiene asignado, del departamento con mayor presupuesto.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto = (SELECT MAX(presupuesto) FROM departamento);
```

### Ejercicio 7
**Calcula el número total de empleados que hay en la tabla `empleado`.**

```sql
SELECT COUNT(*) AS total_empleados
FROM empleado;
```

### Ejercicio 8
**Calcula el número de empleados que no tienen `NULL` en su segundo apellido.**

```sql
SELECT COUNT(apellido2) AS empleados_con_apellido2
FROM empleado;
```

### Ejercicio 9
**Calcula el número de empleados que hay en cada departamento. Tienes que devolver dos columnas, una con el nombre del departamento y otra con el número de empleados que tiene asignados.**

```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
GROUP BY d.id, d.nombre;
```

### Ejercicio 10
**Calcula el nombre de los departamentos que tienen más de 2 empleados. El resultado debe tener dos columnas, una con el nombre del departamento y otra con el número de empleados que tiene asignados.**

```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
GROUP BY d.id, d.nombre
HAVING COUNT(e.id) > 2;
```

### Ejercicio 11
**Calcula el número de empleados que trabajan en cada uno de los departamentos. El resultado de esta consulta también tiene que incluir aquellos departamentos que no tienen ningún empleado asociado.**

```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
LEFT JOIN empleado e ON d.id = e.id_departamento
GROUP BY d.id, d.nombre;
```

### Ejercicio 12
**Calcula el número de empleados que trabajan en cada uno de los departamentos que tienen un presupuesto mayor a 200000 euros.**

```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE d.presupuesto > 200000
GROUP BY d.id, d.nombre;
```

---

## 2.7 Subconsultas

### 2.7.1 Con operadores básicos de comparación

#### Ejercicio 1
**Devuelve un listado con todos los empleados que tiene el departamento de `Sistemas`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT *
FROM empleado
WHERE id_departamento = (
    SELECT id FROM departamento WHERE nombre = 'Sistemas'
);
```

#### Ejercicio 2
**Devuelve el nombre del departamento con mayor presupuesto y la cantidad que tiene asignada.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto = (SELECT MAX(presupuesto) FROM departamento);
```

#### Ejercicio 3
**Devuelve el nombre del departamento con menor presupuesto y la cantidad que tiene asignada.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto = (SELECT MIN(presupuesto) FROM departamento);
```

### 2.7.2 Subconsultas con ALL y ANY

#### Ejercicio 4
**Devuelve el nombre del departamento con mayor presupuesto y la cantidad que tiene asignada, sin hacer uso de `MAX`, `ORDER BY` ni `LIMIT`.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto >= ALL (SELECT presupuesto FROM departamento);
```

#### Ejercicio 5
**Devuelve el nombre del departamento con menor presupuesto y la cantidad que tiene asignada, sin hacer uso de `MIN`, `ORDER BY` ni `LIMIT`.**

```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto <= ALL (SELECT presupuesto FROM departamento);
```

#### Ejercicio 6
**Devuelve los nombres de los departamentos que tienen empleados asociados. (Utilizando `ALL` o `ANY`).**

```sql
SELECT nombre
FROM departamento
WHERE id = ANY (SELECT id_departamento FROM empleado WHERE id_departamento IS NOT NULL);
```

#### Ejercicio 7
**Devuelve los nombres de los departamentos que no tienen empleados asociados. (Utilizando `ALL` o `ANY`).**

```sql
SELECT nombre
FROM departamento
WHERE id <> ALL (SELECT id_departamento FROM empleado WHERE id_departamento IS NOT NULL);
```

### 2.7.3 Subconsultas con IN y NOT IN

#### Ejercicio 8
**Devuelve los nombres de los departamentos que tienen empleados asociados. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT nombre
FROM departamento
WHERE id IN (SELECT id_departamento FROM empleado WHERE id_departamento IS NOT NULL);
```

#### Ejercicio 9
**Devuelve los nombres de los departamentos que no tienen empleados asociados. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT nombre
FROM departamento
WHERE id NOT IN (SELECT id_departamento FROM empleado WHERE id_departamento IS NOT NULL);
```

### 2.7.4 Subconsultas con EXISTS y NOT EXISTS

#### Ejercicio 10
**Devuelve los nombres de los departamentos que tienen empleados asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT d.nombre
FROM departamento d
WHERE EXISTS (
    SELECT 1 FROM empleado e WHERE e.id_departamento = d.id
);
```

#### Ejercicio 11
**Devuelve los nombres de los departamentos que no tienen empleados asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT d.nombre
FROM departamento d
WHERE NOT EXISTS (
    SELECT 1 FROM empleado e WHERE e.id_departamento = d.id
);
```

---
---

# 3. Gestión de Ventas

## 3.1 Modelo Entidad/Relación

```
┌──────────────────────┐                          ┌──────────────────────┐
│      cliente         │                          │     comercial        │
├──────────────────────┤                          ├──────────────────────┤
│ * id        (PK)     │──1────N──┐  ┌──N────1──│ * id        (PK)     │
│   nombre             │          │  │          │   nombre             │
│   apellido1          │          │  │          │   apellido1          │
│   apellido2          │       ┌──┴──┴──┐       │   apellido2          │
│   ciudad             │       │ pedido  │       │   comision           │
│   categoria          │       ├─────────┤       └──────────────────────┘
└──────────────────────┘       │ * id (PK)│
                               │   total  │
                               │   fecha  │
                               │   id_cliente (FK)   │
                               │   id_comercial (FK) │
                               └─────────────────────┘
```

> Un **cliente** puede tener muchos **pedidos**. Un **comercial** puede participar en muchos **pedidos**. Cada **pedido** pertenece a un cliente y a un comercial.

---

## 3.2 Esquema de la Base de Datos

```sql
DROP DATABASE IF EXISTS ventas;
CREATE DATABASE ventas CHARACTER SET utf8mb4;
USE ventas;

CREATE TABLE cliente (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  apellido1 VARCHAR(100) NOT NULL,
  apellido2 VARCHAR(100),
  ciudad VARCHAR(100),
  categoria INT UNSIGNED
);

CREATE TABLE comercial (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  apellido1 VARCHAR(100) NOT NULL,
  apellido2 VARCHAR(100),
  comision FLOAT
);

CREATE TABLE pedido (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  total DOUBLE NOT NULL,
  fecha DATE,
  id_cliente INT UNSIGNED NOT NULL,
  id_comercial INT UNSIGNED NOT NULL,
  FOREIGN KEY (id_cliente) REFERENCES cliente(id),
  FOREIGN KEY (id_comercial) REFERENCES comercial(id)
);
```

### Datos de la tabla `cliente`

| id | nombre    | apellido1 | apellido2 | ciudad   | categoria |
|----|-----------|-----------|-----------|----------|-----------|
| 1  | Aarón     | Rivero    | Gómez     | Almería  | 100       |
| 2  | Adela     | Salas     | Díaz      | Granada  | 200       |
| 3  | Adolfo    | Rubio     | Flores    | Sevilla  | NULL      |
| 4  | Adrián    | Suárez    | NULL      | Jaén     | 300       |
| 5  | Marcos    | Loyola    | Méndez    | Almería  | 200       |
| 6  | María     | Santana   | Moreno    | Cádiz    | 100       |
| 7  | Pilar     | Ruiz      | NULL      | Sevilla  | 300       |
| 8  | Pepe      | Ruiz      | Santana   | Huelva   | 200       |
| 9  | Guillermo | López     | Gómez     | Granada  | 225       |
| 10 | Daniel    | Santana   | Loyola    | Sevilla  | 125       |

### Datos de la tabla `comercial`

| id | nombre  | apellido1  | apellido2  | comision |
|----|---------|------------|------------|----------|
| 1  | Daniel  | Sáez       | Vega       | 0.15     |
| 2  | Juan    | Gómez      | López      | 0.13     |
| 3  | Diego   | Flores     | Salas      | 0.11     |
| 4  | Marta   | Herrera    | Gil        | 0.14     |
| 5  | Antonio | Carretero  | Ortega     | 0.12     |
| 6  | Manuel  | Domínguez  | Hernández  | 0.13     |
| 7  | Antonio | Vega       | Hernández  | 0.11     |
| 8  | Alfredo | Ruiz       | Flores     | 0.05     |

### Datos de la tabla `pedido`

| id | total   | fecha      | id_cliente | id_comercial |
|----|---------|------------|------------|--------------|
| 1  | 150.5   | 2017-10-05 | 5          | 2            |
| 2  | 270.65  | 2016-09-10 | 1          | 5            |
| 3  | 65.26   | 2017-10-05 | 2          | 1            |
| 4  | 110.5   | 2016-08-17 | 8          | 3            |
| 5  | 948.5   | 2017-09-10 | 5          | 2            |
| 6  | 2400.6  | 2016-07-27 | 7          | 1            |
| 7  | 5760    | 2015-09-10 | 2          | 1            |
| 8  | 1983.43 | 2017-10-10 | 4          | 6            |
| 9  | 2480.4  | 2016-10-10 | 8          | 3            |
| 10 | 250.45  | 2015-06-27 | 8          | 2            |
| 11 | 75.29   | 2016-08-17 | 3          | 7            |
| 12 | 3045.6  | 2017-04-25 | 2          | 1            |
| 13 | 545.75  | 2019-01-25 | 6          | 1            |
| 14 | 145.82  | 2017-02-02 | 6          | 1            |
| 15 | 370.85  | 2019-03-11 | 1          | 5            |
| 16 | 2389.23 | 2019-03-11 | 1          | 5            |

---

## 3.3 Consultas sobre una tabla

### Ejercicio 1
**Devuelve un listado con todos los pedidos que se han realizado. Los pedidos deben estar ordenados por la fecha de realización, mostrando en primer lugar los pedidos más recientes.**

```sql
SELECT *
FROM pedido
ORDER BY fecha DESC;
```

### Ejercicio 2
**Devuelve todos los datos de los dos pedidos de mayor valor.**

```sql
SELECT *
FROM pedido
ORDER BY total DESC
LIMIT 2;
```

### Ejercicio 3
**Devuelve un listado con los identificadores de los clientes que han realizado algún pedido. Tenga en cuenta que no debe mostrar identificadores que estén repetidos.**

```sql
SELECT DISTINCT id_cliente
FROM pedido;
```

### Ejercicio 4
**Devuelve un listado de todos los pedidos que se realizaron durante el año 2017, cuya cantidad total sea superior a 500 €.**

```sql
SELECT *
FROM pedido
WHERE YEAR(fecha) = 2017 AND total > 500;
```

### Ejercicio 5
**Devuelve un listado con el nombre y los apellidos de los comerciales que tienen una comisión entre 0.05 y 0.11.**

```sql
SELECT nombre, apellido1, apellido2
FROM comercial
WHERE comision BETWEEN 0.05 AND 0.11;
```

### Ejercicio 6
**Devuelve el valor de la comisión de mayor valor que existe en la tabla `comercial`.**

```sql
SELECT MAX(comision) AS comision_maxima
FROM comercial;
```

### Ejercicio 7
**Devuelve el identificador, nombre y primer apellido de aquellos clientes cuyo segundo apellido no es `NULL`. El listado deberá estar ordenado alfabéticamente por apellidos y nombre.**

```sql
SELECT id, nombre, apellido1
FROM cliente
WHERE apellido2 IS NOT NULL
ORDER BY apellido1 ASC, apellido2 ASC, nombre ASC;
```

### Ejercicio 8
**Devuelve un listado de los nombres de los clientes que empiezan por `A` y terminan por `n` y también los nombres que empiezan por `P`. El listado deberá estar ordenado alfabéticamente.**

```sql
SELECT nombre
FROM cliente
WHERE (nombre LIKE 'A%n') OR (nombre LIKE 'P%')
ORDER BY nombre ASC;
```

### Ejercicio 9
**Devuelve un listado de los nombres de los clientes que NO empiezan por `A`. El listado deberá estar ordenado alfabéticamente.**

```sql
SELECT nombre
FROM cliente
WHERE nombre NOT LIKE 'A%'
ORDER BY nombre ASC;
```

### Ejercicio 10
**Devuelve un listado con los nombres de los comerciales que terminan por `el` o `o`. Tenga en cuenta que se deberán eliminar los nombres repetidos.**

```sql
SELECT DISTINCT nombre
FROM comercial
WHERE nombre LIKE '%el' OR nombre LIKE '%o';
```

---

## 3.4 Consultas multitabla (Composición interna - INNER JOIN)

### Ejercicio 1
**Devuelve un listado con el identificador, nombre y los apellidos de todos los clientes que han realizado algún pedido. El listado debe estar ordenado alfabéticamente y se deben eliminar los elementos repetidos.**

```sql
SELECT DISTINCT c.id, c.nombre, c.apellido1, c.apellido2
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
ORDER BY c.nombre ASC, c.apellido1 ASC, c.apellido2 ASC;
```

### Ejercicio 2
**Devuelve un listado que muestre todos los pedidos que ha realizado cada cliente. El resultado debe mostrar todos los datos de los pedidos y del cliente. El listado debe mostrar los datos de los clientes ordenados alfabéticamente.**

```sql
SELECT c.*, p.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
ORDER BY c.nombre ASC, c.apellido1 ASC, c.apellido2 ASC;
```

### Ejercicio 3
**Devuelve un listado que muestre todos los pedidos en los que ha participado un comercial. El resultado debe mostrar todos los datos de los pedidos y de los comerciales. El listado debe mostrar los datos de los comerciales ordenados alfabéticamente.**

```sql
SELECT co.*, p.*
FROM comercial co
INNER JOIN pedido p ON co.id = p.id_comercial
ORDER BY co.nombre ASC, co.apellido1 ASC, co.apellido2 ASC;
```

### Ejercicio 4
**Devuelve un listado que muestre todos los clientes, con todos los pedidos que han realizado y con los datos de los comerciales asociados a cada pedido.**

```sql
SELECT c.*, p.*, co.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
INNER JOIN comercial co ON co.id = p.id_comercial;
```

### Ejercicio 5
**Devuelve un listado de todos los clientes que realizaron un pedido durante el año 2017, cuya cantidad esté entre 300 € y 1000 €.**

```sql
SELECT DISTINCT c.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
WHERE YEAR(p.fecha) = 2017 AND p.total BETWEEN 300 AND 1000;
```

### Ejercicio 6
**Devuelve el nombre y los apellidos de todos los comerciales que ha participado en algún pedido realizado por `María Santana Moreno`.**

```sql
SELECT DISTINCT co.nombre, co.apellido1, co.apellido2
FROM comercial co
INNER JOIN pedido p ON co.id = p.id_comercial
INNER JOIN cliente c ON c.id = p.id_cliente
WHERE c.nombre = 'María' AND c.apellido1 = 'Santana' AND c.apellido2 = 'Moreno';
```

### Ejercicio 7
**Devuelve el nombre de todos los clientes que han realizado algún pedido con el comercial `Daniel Sáez Vega`.**

```sql
SELECT DISTINCT c.nombre
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
INNER JOIN comercial co ON co.id = p.id_comercial
WHERE co.nombre = 'Daniel' AND co.apellido1 = 'Sáez' AND co.apellido2 = 'Vega';
```

---

## 3.5 Consultas multitabla (Composición externa - OUTER JOIN)

### Ejercicio 1
**Devuelve un listado con todos los clientes junto con los datos de los pedidos que han realizado. Este listado también debe incluir los clientes que no han realizado ningún pedido. El listado debe estar ordenado alfabéticamente por el primer apellido, segundo apellido y nombre de los clientes.**

```sql
SELECT c.*, p.*
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
ORDER BY c.apellido1 ASC, c.apellido2 ASC, c.nombre ASC;
```

### Ejercicio 2
**Devuelve un listado con todos los comerciales junto con los datos de los pedidos que han realizado. Este listado también debe incluir los comerciales que no han realizado ningún pedido. El listado debe estar ordenado alfabéticamente por el primer apellido, segundo apellido y nombre de los comerciales.**

```sql
SELECT co.*, p.*
FROM comercial co
LEFT JOIN pedido p ON co.id = p.id_comercial
ORDER BY co.apellido1 ASC, co.apellido2 ASC, co.nombre ASC;
```

### Ejercicio 3
**Devuelve un listado que solamente muestre los clientes que no han realizado ningún pedido.**

```sql
SELECT c.*
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
WHERE p.id IS NULL;
```

### Ejercicio 4
**Devuelve un listado que solamente muestre los comerciales que no han realizado ningún pedido.**

```sql
SELECT co.*
FROM comercial co
LEFT JOIN pedido p ON co.id = p.id_comercial
WHERE p.id IS NULL;
```

### Ejercicio 5
**Devuelve un listado con los clientes que no han realizado ningún pedido y de los comerciales que no han participado en ningún pedido. Ordene el listado alfabéticamente por los apellidos y el nombre.**

```sql
SELECT 'Cliente' AS tipo, c.nombre, c.apellido1, c.apellido2
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
WHERE p.id IS NULL
UNION
SELECT 'Comercial' AS tipo, co.nombre, co.apellido1, co.apellido2
FROM comercial co
LEFT JOIN pedido p ON co.id = p.id_comercial
WHERE p.id IS NULL
ORDER BY apellido1 ASC, apellido2 ASC, nombre ASC;
```

### Ejercicio 6
**¿Se podrían realizar las consultas anteriores con `NATURAL LEFT JOIN` o `NATURAL RIGHT JOIN`? Justifique su respuesta.**

> **Respuesta:** No sería recomendable usar `NATURAL JOIN` en este caso. El `NATURAL JOIN` une las tablas por todas las columnas que comparten el mismo nombre. En este esquema, las tablas `cliente`, `comercial` y `pedido` comparten columnas como `nombre`, `apellido1`, etc. El `NATURAL JOIN` intentaría hacer la unión por TODAS esas columnas coincidentes en nombre, no sólo por las claves foráneas, lo que produciría resultados incorrectos o vacíos.

---

## 3.6 Consultas resumen (Funciones de agregación)

### Ejercicio 1
**Calcula la cantidad total que suman todos los pedidos que aparecen en la tabla `pedido`.**

```sql
SELECT SUM(total) AS cantidad_total
FROM pedido;
```

### Ejercicio 2
**Calcula la cantidad media de todos los pedidos que aparecen en la tabla `pedido`.**

```sql
SELECT AVG(total) AS cantidad_media
FROM pedido;
```

### Ejercicio 3
**Calcula el número total de comerciales distintos que aparecen en la tabla `pedido`.**

```sql
SELECT COUNT(DISTINCT id_comercial) AS total_comerciales
FROM pedido;
```

### Ejercicio 4
**Calcula el número total de clientes que aparecen en la tabla `cliente`.**

```sql
SELECT COUNT(*) AS total_clientes
FROM cliente;
```

### Ejercicio 5
**Calcula cuál es la mayor cantidad que aparece en la tabla `pedido`.**

```sql
SELECT MAX(total) AS mayor_cantidad
FROM pedido;
```

### Ejercicio 6
**Calcula cuál es la menor cantidad que aparece en la tabla `pedido`.**

```sql
SELECT MIN(total) AS menor_cantidad
FROM pedido;
```

### Ejercicio 7
**Calcula cuál es el valor máximo de categoría para cada una de las ciudades que aparece en la tabla `cliente`.**

```sql
SELECT ciudad, MAX(categoria) AS max_categoria
FROM cliente
GROUP BY ciudad;
```

### Ejercicio 8
**Calcula cuál es el máximo valor de los pedidos realizados durante el mismo día para cada uno de los clientes. Es decir, el mismo cliente puede haber realizado varios pedidos de diferentes cantidades el mismo día. Se pide que se calcule cuál es el pedido de máximo valor para cada uno de los días en los que un cliente ha realizado un pedido. Muestra el identificador del cliente, nombre, apellidos, la fecha y el valor de la cantidad.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2,
       p.fecha, MAX(p.total) AS max_pedido
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2, p.fecha;
```

### Ejercicio 9
**Calcula cuál es el máximo valor de los pedidos realizados durante el mismo día para cada uno de los clientes, teniendo en cuenta que sólo queremos mostrar aquellos pedidos que superen la cantidad de 2000 €.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2,
       p.fecha, MAX(p.total) AS max_pedido
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2, p.fecha
HAVING MAX(p.total) > 2000;
```

### Ejercicio 10
**Calcula el máximo valor de los pedidos realizados para cada uno de los comerciales durante la fecha `2016-08-17`. Muestra el identificador del comercial, nombre, apellidos y total.**

```sql
SELECT co.id, co.nombre, co.apellido1, co.apellido2,
       MAX(p.total) AS max_pedido
FROM comercial co
INNER JOIN pedido p ON co.id = p.id_comercial
WHERE p.fecha = '2016-08-17'
GROUP BY co.id, co.nombre, co.apellido1, co.apellido2;
```

### Ejercicio 11
**Devuelve un listado con el identificador de cliente, nombre y apellidos y el número total de pedidos que ha realizado cada uno de clientes. Tenga en cuenta que pueden existir clientes que no han realizado ningún pedido. Estos clientes también deben aparecer en el listado indicando que el número de pedidos realizados es 0.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2,
       COUNT(p.id) AS total_pedidos
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2;
```

### Ejercicio 12
**Devuelve un listado con el identificador de cliente, nombre y apellidos y el número total de pedidos que ha realizado cada uno de clientes durante el año 2017.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2,
       COUNT(p.id) AS total_pedidos
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
WHERE YEAR(p.fecha) = 2017
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2;
```

### Ejercicio 13
**Devuelve un listado que muestre el identificador de cliente, nombre, primer apellido y el valor de la máxima cantidad del pedido realizado por cada uno de los clientes. El resultado debe mostrar aquellos clientes que no han realizado ningún pedido indicando que la máxima cantidad de sus pedidos realizados es 0. Puede hacer uso de la función `IFNULL`.**

```sql
SELECT c.id, c.nombre, c.apellido1,
       IFNULL(MAX(p.total), 0) AS max_pedido
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1;
```

### Ejercicio 14
**Devuelve cuál ha sido el pedido de máximo valor que se ha realizado cada año.**

```sql
SELECT YEAR(fecha) AS año, MAX(total) AS max_pedido
FROM pedido
GROUP BY YEAR(fecha);
```

### Ejercicio 15
**Devuelve el número total de pedidos que se han realizado cada año.**

```sql
SELECT YEAR(fecha) AS año, COUNT(*) AS total_pedidos
FROM pedido
GROUP BY YEAR(fecha);
```

---

## 3.7 Subconsultas

### 3.7.1 Con operadores básicos de comparación

#### Ejercicio 1
**Devuelve un listado con todos los pedidos que ha realizado `Adela Salas Díaz`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT *
FROM pedido
WHERE id_cliente = (
    SELECT id FROM cliente
    WHERE nombre = 'Adela' AND apellido1 = 'Salas' AND apellido2 = 'Díaz'
);
```

#### Ejercicio 2
**Devuelve el número de pedidos en los que ha participado el comercial `Daniel Sáez Vega`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT COUNT(*) AS total_pedidos
FROM pedido
WHERE id_comercial = (
    SELECT id FROM comercial
    WHERE nombre = 'Daniel' AND apellido1 = 'Sáez' AND apellido2 = 'Vega'
);
```

#### Ejercicio 3
**Devuelve los datos del cliente que realizó el pedido más caro en el año 2019. (Sin utilizar `INNER JOIN`).**

```sql
SELECT *
FROM cliente
WHERE id = (
    SELECT id_cliente
    FROM pedido
    WHERE YEAR(fecha) = 2019
    ORDER BY total DESC
    LIMIT 1
);
```

#### Ejercicio 4
**Devuelve la fecha y la cantidad del pedido de menor valor realizado por el cliente `Pepe Ruiz Santana`.**

```sql
SELECT fecha, total
FROM pedido
WHERE id_cliente = (
    SELECT id FROM cliente
    WHERE nombre = 'Pepe' AND apellido1 = 'Ruiz' AND apellido2 = 'Santana'
)
ORDER BY total ASC
LIMIT 1;
```

#### Ejercicio 5
**Devuelve un listado con los datos de los clientes y los pedidos, de todos los clientes que han realizado un pedido durante el año 2017 con un valor mayor o igual al valor medio de los pedidos realizados durante ese mismo año.**

```sql
SELECT c.*, p.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
WHERE YEAR(p.fecha) = 2017
  AND p.total >= (
    SELECT AVG(total) FROM pedido WHERE YEAR(fecha) = 2017
);
```

### 3.7.2 Subconsultas con ALL y ANY

#### Ejercicio 6
**Devuelve el pedido más caro que existe en la tabla `pedido` sin hacer uso de `MAX`, `ORDER BY` ni `LIMIT`.**

```sql
SELECT *
FROM pedido
WHERE total >= ALL (SELECT total FROM pedido);
```

#### Ejercicio 7
**Devuelve un listado de los clientes que no han realizado ningún pedido. (Utilizando `ANY` o `ALL`).**

```sql
SELECT *
FROM cliente
WHERE id <> ALL (SELECT id_cliente FROM pedido);
```

#### Ejercicio 8
**Devuelve un listado de los comerciales que no han realizado ningún pedido. (Utilizando `ANY` o `ALL`).**

```sql
SELECT *
FROM comercial
WHERE id <> ALL (SELECT id_comercial FROM pedido);
```

### 3.7.3 Subconsultas con IN y NOT IN

#### Ejercicio 9
**Devuelve un listado de los clientes que no han realizado ningún pedido. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT *
FROM cliente
WHERE id NOT IN (SELECT id_cliente FROM pedido);
```

#### Ejercicio 10
**Devuelve un listado de los comerciales que no han realizado ningún pedido. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT *
FROM comercial
WHERE id NOT IN (SELECT id_comercial FROM pedido);
```

### 3.7.4 Subconsultas con EXISTS y NOT EXISTS

#### Ejercicio 11
**Devuelve un listado de los clientes que no han realizado ningún pedido. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT c.*
FROM cliente c
WHERE NOT EXISTS (
    SELECT 1 FROM pedido p WHERE p.id_cliente = c.id
);
```

#### Ejercicio 12
**Devuelve un listado de los comerciales que no han realizado ningún pedido. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT co.*
FROM comercial co
WHERE NOT EXISTS (
    SELECT 1 FROM pedido p WHERE p.id_comercial = co.id
);
```

---
---

# Resumen de Conceptos Clave

## Cláusulas SQL principales

| Cláusula | Descripción | Ejemplo |
|----------|-------------|---------|
| `SELECT` | Selecciona columnas | `SELECT nombre, precio` |
| `FROM` | Indica la tabla | `FROM producto` |
| `WHERE` | Filtra filas | `WHERE precio > 100` |
| `ORDER BY` | Ordena resultados | `ORDER BY precio DESC` |
| `LIMIT` | Limita filas devueltas | `LIMIT 5` |
| `OFFSET` | Salta filas | `LIMIT 5 OFFSET 3` |
| `GROUP BY` | Agrupa filas | `GROUP BY id_fabricante` |
| `HAVING` | Filtra grupos | `HAVING COUNT(*) > 2` |

## Tipos de JOIN

```
INNER JOIN          LEFT JOIN           RIGHT JOIN          FULL OUTER JOIN
┌───┬───┐          ┌───┬───┐           ┌───┬───┐          ┌───┬───┐
│ A │ B │          │ A │ B │           │ A │ B │          │ A │ B │
│   │███│          │███│███│           │███│███│          │███│███│
│   │███│          │███│███│           │███│███│          │███│███│
│   │   │          │███│   │           │   │███│          │███│███│
└───┴───┘          └───┴───┘           └───┴───┘          └───┴───┘
 Solo coincid.      Todo A + coinc.     Coinc. + todo B    Todo A + todo B
```

## Funciones de agregación

| Función    | Descripción                        |
|------------|------------------------------------|
| `COUNT()`  | Cuenta el número de filas          |
| `SUM()`    | Suma los valores                   |
| `AVG()`    | Calcula la media                   |
| `MIN()`    | Obtiene el valor mínimo            |
| `MAX()`    | Obtiene el valor máximo            |

## Tipos de subconsultas

| Tipo | Operadores | Uso |
|------|-----------|-----|
| **Básica** | `=`, `>`, `<`, `>=`, `<=` | Compara con un solo valor |
| **ALL** | `>= ALL`, `<= ALL`, `<> ALL` | Compara con TODOS los valores |
| **ANY** | `= ANY`, `> ANY` | Compara con AL MENOS UN valor |
| **IN / NOT IN** | `IN (subconsulta)` | Verifica pertenencia a un conjunto |
| **EXISTS** | `EXISTS (subconsulta)` | Verifica si la subconsulta devuelve filas |

## Operadores de comparación con patrones

| Operador | Descripción | Ejemplo |
|----------|-------------|---------|
| `LIKE 'A%'` | Empieza por A | `WHERE nombre LIKE 'A%'` |
| `LIKE '%a'` | Termina por a | `WHERE nombre LIKE '%a'` |
| `LIKE '%or%'` | Contiene "or" | `WHERE nombre LIKE '%or%'` |
| `LIKE '____'` | Exactamente 4 caracteres | `WHERE nombre LIKE '____'` |
| `BETWEEN x AND y` | Rango inclusivo | `WHERE precio BETWEEN 100 AND 200` |
| `IN (a, b, c)` | Lista de valores | `WHERE id IN (1, 3, 5)` |
| `IS NULL` | Valor nulo | `WHERE apellido2 IS NULL` |
| `IS NOT NULL` | Valor no nulo | `WHERE apellido2 IS NOT NULL` |

---

> **Tip para estudiar:** Crea las bases de datos en tu MySQL local, ejecuta cada consulta y compara los resultados. La mejor forma de aprender SQL es practicando.
