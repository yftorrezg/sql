# Ejercicios de Consultas SQL - Guía Completa

> Basado en los ejercicios de [josejuansanchez.org](https://josejuansanchez.org/bd/ejercicios-consultas-sql/index.html)
> Incluye todos los enunciados con sus soluciones SQL (MySQL)

---

## Índice

- [1.1 Tienda de Informática](#11-tienda-de-informática)
  - [1.1.3 Consultas sobre una tabla](#113-consultas-sobre-una-tabla)
  - [1.1.4 Consultas multitabla (Composición interna)](#114-consultas-multitabla---composición-interna)
  - [1.1.5 Consultas multitabla (Composición externa)](#115-consultas-multitabla---composición-externa)
  - [1.1.6 Consultas resumen](#116-consultas-resumen)
  - [1.1.7 Subconsultas (WHERE)](#117-subconsultas-en-la-cláusula-where)
  - [1.1.8 Subconsultas (HAVING)](#118-subconsultas-en-la-cláusula-having)
- [1.2 Gestión de Empleados](#12-gestión-de-empleados)
  - [1.2.3 Consultas sobre una tabla](#123-consultas-sobre-una-tabla)
  - [1.2.4 Consultas multitabla (Composición interna)](#124-consultas-multitabla---composición-interna)
  - [1.2.5 Consultas multitabla (Composición externa)](#125-consultas-multitabla---composición-externa)
  - [1.2.6 Consultas resumen](#126-consultas-resumen)
  - [1.2.7 Subconsultas](#127-subconsultas)
- [1.3 Gestión de Ventas](#13-gestión-de-ventas)
  - [1.3.3 Consultas sobre una tabla](#133-consultas-sobre-una-tabla)
  - [1.3.4 Consultas multitabla (Composición interna)](#134-consultas-multitabla---composición-interna)
  - [1.3.5 Consultas multitabla (Composición externa)](#135-consultas-multitabla---composición-externa)
  - [1.3.6 Consultas resumen](#136-consultas-resumen)
  - [1.3.7 Subconsultas](#137-subconsultas)
- [1.4 Jardinería](#14-jardinería)
  - [1.4.4 Consultas sobre una tabla](#144-consultas-sobre-una-tabla)
  - [1.4.5 Consultas multitabla (Composición interna)](#145-consultas-multitabla---composición-interna)
  - [1.4.6 Consultas multitabla (Composición externa)](#146-consultas-multitabla---composición-externa)
  - [1.4.7 Consultas resumen](#147-consultas-resumen)
  - [1.4.8 Subconsultas](#148-subconsultas)
  - [1.4.9 Consultas variadas](#149-consultas-variadas)
- [1.5 Universidad](#15-universidad)
  - [1.5.4 Consultas sobre una tabla](#154-consultas-sobre-una-tabla)
  - [1.5.5 Consultas multitabla (Composición interna)](#155-consultas-multitabla---composición-interna)
  - [1.5.6 Consultas multitabla (Composición externa)](#156-consultas-multitabla---composición-externa)
  - [1.5.7 Consultas resumen](#157-consultas-resumen)
  - [1.5.8 Subconsultas](#158-subconsultas)

---

## Conceptos Clave

| Concepto | Descripción |
|----------|-------------|
| `SELECT` | Seleccionar columnas de una tabla |
| `WHERE` | Filtrar filas según condiciones |
| `ORDER BY` | Ordenar resultados (ASC/DESC) |
| `LIMIT` | Limitar el número de resultados |
| `DISTINCT` | Eliminar duplicados |
| `INNER JOIN` | Unir tablas por coincidencia |
| `LEFT JOIN` | Incluir todas las filas de la tabla izquierda |
| `RIGHT JOIN` | Incluir todas las filas de la tabla derecha |
| `GROUP BY` | Agrupar filas para funciones de agregado |
| `HAVING` | Filtrar grupos (después de GROUP BY) |
| `COUNT`, `SUM`, `AVG`, `MAX`, `MIN` | Funciones de agregado |
| `IN`, `NOT IN` | Comprobar pertenencia a un conjunto |
| `EXISTS`, `NOT EXISTS` | Comprobar existencia en subconsulta |
| `ALL`, `ANY` | Comparar con todos/algún valor de subconsulta |
| `LIKE` | Búsqueda por patrones (`%` y `_`) |
| `BETWEEN` | Rango de valores |
| `IS NULL` / `IS NOT NULL` | Comprobar valores nulos |

---


---

## 1.1 Tienda de Informática

### 1.1.1 Modelo entidad/relación

![Diagrama ER](img/tienda.png)

### 1.1.2 Esquema de la base de datos y datos de prueba

```sql
CREATE DATABASE IF NOT EXISTS tienda;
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

INSERT INTO fabricante VALUES (1, 'Asus');
INSERT INTO fabricante VALUES (2, 'Lenovo');
INSERT INTO fabricante VALUES (3, 'Hewlett-Packard');
INSERT INTO fabricante VALUES (4, 'Samsung');
INSERT INTO fabricante VALUES (5, 'Seagate');
INSERT INTO fabricante VALUES (6, 'Crucial');
INSERT INTO fabricante VALUES (7, 'Gigabyte');
INSERT INTO fabricante VALUES (8, 'Huawei');
INSERT INTO fabricante VALUES (9, 'Xiaomi');

INSERT INTO producto VALUES (1, 'Disco duro SATA3 1TB', 86.99, 5);
INSERT INTO producto VALUES (2, 'Memoria RAM DDR4 8GB', 120, 6);
INSERT INTO producto VALUES (3, 'Disco SSD 1 TB', 150.99, 4);
INSERT INTO producto VALUES (4, 'GeForce GTX 1050Ti', 185, 7);
INSERT INTO producto VALUES (5, 'GeForce GTX 1080 Xtreme', 755, 6);
INSERT INTO producto VALUES (6, 'Monitor 24 LED Full HD', 202, 1);
INSERT INTO producto VALUES (7, 'Monitor 27 LED Full HD', 245.99, 1);
INSERT INTO producto VALUES (8, 'Portátil Yoga 520', 559, 2);
INSERT INTO producto VALUES (9, 'Portátil Ideapd 320', 444, 2);
INSERT INTO producto VALUES (10, 'Impresora HP Deskjet 3720', 59.99, 3);
INSERT INTO producto VALUES (11, 'Impresora HP Laserjet Pro M26nw', 180, 3);
```

---

### 1.1.3 Consultas sobre una tabla

**1. Lista el nombre de todos los productos que hay en la tabla `producto`.**
```sql
SELECT nombre
FROM producto;
```

**2. Lista los nombres y los precios de todos los productos de la tabla `producto`.**
```sql
SELECT nombre, precio
FROM producto;
```

**3. Lista todas las columnas de la tabla `producto`.**
```sql
SELECT *
FROM producto;
```

**4. Lista el nombre de los productos, el precio en euros y el precio en dólares estadounidenses (USD).**
```sql
SELECT nombre, precio, precio * 1.08 AS dólares
FROM producto;
```

**5. Lista el nombre de los productos, el precio en euros y el precio en dólares estadounidenses (USD). Utiliza los siguientes alias para las columnas: `nombre de producto`, `euros`, `dólares`.**
```sql
SELECT nombre AS 'nombre de producto', precio AS euros, precio * 1.08 AS dólares
FROM producto;
```

**6. Lista los nombres y los precios de todos los productos de la tabla `producto`, convirtiendo los nombres a mayúscula.**
```sql
SELECT UPPER(nombre), precio
FROM producto;
```

**7. Lista los nombres y los precios de todos los productos de la tabla `producto`, convirtiendo los nombres a minúscula.**
```sql
SELECT LOWER(nombre), precio
FROM producto;
```

**8. Lista el nombre de todos los fabricantes en una columna, y en otra columna obtenga en mayúsculas los dos primeros caracteres del nombre del fabricante.**
```sql
SELECT nombre, UPPER(SUBSTRING(nombre, 1, 2))
FROM fabricante;
```

**9. Lista los nombres y los precios de todos los productos de la tabla `producto`, redondeando el valor del precio.**
```sql
SELECT nombre, ROUND(precio)
FROM producto;
```

**10. Lista los nombres y los precios de todos los productos de la tabla `producto`, truncando el valor del precio para mostrarlo sin ninguna cifra decimal.**
```sql
SELECT nombre, TRUNCATE(precio, 0)
FROM producto;
```

**11. Lista el identificador de los fabricantes que tienen productos en la tabla `producto`.**
```sql
SELECT id_fabricante
FROM producto;
```

**12. Lista el identificador de los fabricantes que tienen productos en la tabla `producto`, eliminando los identificadores que aparecen repetidos.**
```sql
SELECT DISTINCT id_fabricante
FROM producto;
```

**13. Lista los nombres de los fabricantes ordenados de forma ascendente.**
```sql
SELECT nombre
FROM fabricante
ORDER BY nombre ASC;
```

**14. Lista los nombres de los fabricantes ordenados de forma descendente.**
```sql
SELECT nombre
FROM fabricante
ORDER BY nombre DESC;
```

**15. Lista los nombres de los productos ordenados en primer lugar por el nombre de forma ascendente y en segundo lugar por el precio de forma descendente.**
```sql
SELECT nombre, precio
FROM producto
ORDER BY nombre ASC, precio DESC;
```

**16. Devuelve una lista con las 5 primeras filas de la tabla `fabricante`.**
```sql
SELECT *
FROM fabricante
LIMIT 5;
```

**17. Devuelve una lista con 2 filas a partir de la cuarta fila de la tabla `fabricante`. La cuarta fila también se debe incluir en la respuesta.**
```sql
SELECT *
FROM fabricante
LIMIT 3, 2;

-- otra opcion
SElECT *
FROM fabricante
LIMIT 2 OFFSET 3;
```

**18. Lista el nombre y el precio del producto más barato. (Utilice solamente las cláusulas `ORDER BY` y `LIMIT`)**
```sql
SELECT nombre, precio
FROM producto
ORDER BY precio ASC
LIMIT 1;
```

**19. Lista el nombre y el precio del producto más caro. (Utilice solamente las cláusulas `ORDER BY` y `LIMIT`)**
```sql
SELECT nombre, precio
FROM producto
ORDER BY precio DESC
LIMIT 1;
```

**20. Lista el nombre de todos los productos del fabricante cuyo identificador de fabricante es igual a 2.**
```sql
SELECT nombre
FROM producto
WHERE id_fabricante = 2;
```

**21. Lista el nombre de los productos que tienen un precio menor o igual a 120 euros.**
```sql
SELECT nombre
FROM producto
WHERE precio <= 120;
```

**22. Lista el nombre de los productos que tienen un precio mayor o igual a 400 euros.**
```sql
SELECT nombre
FROM producto
WHERE precio >= 400;
```

**23. Lista el nombre de los productos que no tienen un precio mayor o igual a 400 euros.**
```sql
SELECT nombre
FROM producto
WHERE NOT precio >= 400;
```

**24. Lista todos los productos que tengan un precio entre 80 euros y 300 euros. Sin utilizar el operador `BETWEEN`.**
```sql
SELECT *
FROM producto
WHERE precio >= 80 AND precio <= 300;
```

**25. Lista todos los productos que tengan un precio entre 60 euros y 200 euros. Utilizando el operador `BETWEEN`.**
```sql
SELECT *
FROM producto
WHERE precio BETWEEN 60 AND 200;
```

**26. Lista todos los productos que tengan un precio mayor que 200 euros y que el identificador de fabricante sea igual a 6.**
```sql
SELECT *
FROM producto
WHERE precio > 200 AND id_fabricante = 6;
```

**27. Lista todos los productos donde el identificador de fabricante sea 1, 3 o 5. Sin utilizar el operador `IN`.**
```sql
SELECT *
FROM producto
WHERE id_fabricante = 1 OR id_fabricante = 3 OR id_fabricante = 5;
```

**28. Lista todos los productos donde el identificador de fabricante sea 1, 3 o 5. Utilizando el operador `IN`.**
```sql
SELECT *
FROM producto
WHERE id_fabricante IN (1, 3, 5);
```

**29. Lista el nombre y el precio de los productos en centimos (Habra que multiplicar por 100 el valor del precio). Cree un alias para la columna que contiene el precio que se llame `centimos`.**
```sql
SELECT nombre, precio * 100 AS céntimos
FROM producto;
```

**30. Lista los nombres de los fabricantes cuyo nombre empiece por la letra `S`.**
```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE 'S%';
```

**31. Lista los nombres de los fabricantes cuyo nombre termine por la vocal `e`.**
```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE '%e';
```

**32. Lista los nombres de los fabricantes cuyo nombre contenga el caracter `w`.**
```sql
SELECT nombre
FROM fabricante
WHERE nombre LIKE '%w%';
```

**33. Lista los nombres de los fabricantes cuyo nombre sea de 4 caracteres.**
```sql
SELECT nombre
FROM fabricante
WHERE LENGTH(nombre) = 4;
```

**34. Devuelve una lista con el nombre de todos los productos que contienen la cadena `Portatil` en el nombre.**
```sql
SELECT nombre
FROM producto
WHERE nombre LIKE '%Portátil%';
```

**35. Devuelve una lista con el nombre de todos los productos que contienen la cadena `Monitor` en el nombre y tienen un precio inferior a 215 euros.**
```sql
SELECT nombre
FROM producto
WHERE nombre LIKE '%Monitor%' AND precio < 215;
```

**36. Lista el nombre y el precio de todos los productos que tengan un precio mayor o igual a 180 euros. Ordene el resultado en primer lugar por el precio (en orden descendente) y en segundo lugar por el nombre (en orden ascendente).**
```sql
SELECT nombre, precio
FROM producto
WHERE precio >= 180
ORDER BY precio DESC, nombre ASC;
```

---

### 1.1.4 Consultas multitabla - Composicion interna

**1. Devuelve una lista con el nombre del producto, precio y nombre de fabricante de todos los productos de la base de datos.**
```sql
SELECT p.nombre, p.precio, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id;
```

**2. Devuelve una lista con el nombre del producto, precio y nombre de fabricante de todos los productos de la base de datos. Ordene el resultado por el nombre del fabricante, por orden alfabetico.**
```sql
SELECT p.nombre, p.precio, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
ORDER BY f.nombre ASC;
```

**3. Devuelve una lista con el identificador del producto, nombre del producto, identificador del fabricante y nombre del fabricante, de todos los productos de la base de datos.**
```sql
SELECT p.id, p.nombre, f.id, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id;
```

**4. Devuelve el nombre del producto, su precio y el nombre de su fabricante, del producto mas barato.**
```sql
SELECT p.nombre, p.precio, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
ORDER BY p.precio ASC
LIMIT 1;
```

**5. Devuelve el nombre del producto, su precio y el nombre de su fabricante, del producto mas caro.**
```sql
SELECT p.nombre, p.precio, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
ORDER BY p.precio DESC
LIMIT 1;
```

**6. Devuelve una lista de todos los productos del fabricante `Lenovo`.**
```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Lenovo';
```

**7. Devuelve una lista de todos los productos del fabricante `Crucial` que tengan un precio mayor que 200 euros.**
```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Crucial' AND p.precio > 200;
```

**8. Devuelve un listado con todos los productos de los fabricantes `Asus`, `Hewlett-Packard` y `Seagate`. Sin utilizar el operador `IN`.**
```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus' OR f.nombre = 'Hewlett-Packard' OR f.nombre = 'Seagate';
```

**9. Devuelve un listado con todos los productos de los fabricantes `Asus`, `Hewlett-Packard` y `Seagate`. Utilizando el operador `IN`.**
```sql
SELECT p.*
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre IN ('Asus', 'Hewlett-Packard', 'Seagate');
```

**10. Devuelve un listado con el nombre y el precio de todos los productos de los fabricantes cuyo nombre termine por la vocal `e`.**
```sql
SELECT p.nombre, p.precio
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre LIKE '%e';
```

**11. Devuelve un listado con el nombre y el precio de todos los productos cuyo nombre de fabricante contenga el caracter `w` en su nombre.**
```sql
SELECT p.nombre, p.precio
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre LIKE '%w%';
```

**12. Devuelve un listado con el nombre de producto, precio y nombre de fabricante, de todos los productos que tengan un precio mayor o igual a 180 euros. Ordene el resultado en primer lugar por el precio (en orden descendente) y en segundo lugar por el nombre (en orden ascendente).**
```sql
SELECT p.nombre, p.precio, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio >= 180
ORDER BY p.precio DESC, p.nombre ASC;
```

**13. Devuelve un listado con el identificador y el nombre de fabricante, solamente de aquellos fabricantes que tienen productos asociados en la base de datos.**
```sql
SELECT DISTINCT f.id, f.nombre
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante;
```

---

### 1.1.5 Consultas multitabla - Composicion externa

**1. Devuelve un listado de todos los fabricantes que existen en la base de datos, junto con los productos que tiene cada uno de ellos. El listado debera mostrar tambien aquellos fabricantes que no tienen productos asociados.**
```sql
SELECT f.id, f.nombre, p.id, p.nombre, p.precio
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante;
```

**2. Devuelve un listado donde solo aparezcan aquellos fabricantes que no tienen ningun producto asociado.**
```sql
SELECT f.*
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante
WHERE p.id IS NULL;
```

**3. Pueden existir productos que no esten relacionados con un fabricante? Justifique su respuesta.**

No pueden existir productos sin fabricante. La columna `id_fabricante` en la tabla `producto` esta definida como `NOT NULL` y ademas tiene una restriccion de clave foranea (`FOREIGN KEY`) que referencia a la tabla `fabricante`. Esto garantiza que todo producto debe tener obligatoriamente un fabricante valido asociado.

---

### 1.1.6 Consultas resumen

**1. Calcula el numero total de productos que hay en la tabla `productos`.**
```sql
SELECT COUNT(*)
FROM producto;
```

**2. Calcula el numero total de fabricantes que hay en la tabla `fabricante`.**
```sql
SELECT COUNT(*)
FROM fabricante;
```

**3. Calcula el numero de valores distintos de identificador de fabricante aparecen en la tabla `productos`.**
```sql
SELECT COUNT(DISTINCT id_fabricante)
FROM producto;
```

**4. Calcula la media del precio de todos los productos.**
```sql
SELECT AVG(precio)
FROM producto;
```

**5. Calcula el precio mas barato de todos los productos.**
```sql
SELECT MIN(precio)
FROM producto;
```

**6. Calcula el precio mas caro de todos los productos.**
```sql
SELECT MAX(precio)
FROM producto;
```

**7. Lista el nombre y el precio del producto mas barato.**
```sql
SELECT nombre, precio
FROM producto
WHERE precio = (SELECT MIN(precio) FROM producto);
```

**8. Lista el nombre y el precio del producto mas caro.**
```sql
SELECT nombre, precio
FROM producto
WHERE precio = (SELECT MAX(precio) FROM producto);
```

**9. Calcula la suma de los precios de todos los productos.**
```sql
SELECT SUM(precio)
FROM producto;
```

**10. Calcula el numero de productos que tiene el fabricante `Asus`.**
```sql
SELECT COUNT(*)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

**11. Calcula la media del precio de todos los productos del fabricante `Asus`.**
```sql
SELECT AVG(p.precio)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

**12. Calcula el precio mas barato de todos los productos del fabricante `Asus`.**
```sql
SELECT MIN(p.precio)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

**13. Calcula el precio mas caro de todos los productos del fabricante `Asus`.**
```sql
SELECT MAX(p.precio)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

**14. Calcula la suma de todos los productos del fabricante `Asus`.**
```sql
SELECT SUM(p.precio)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Asus';
```

**15. Muestra el precio maximo, precio minimo, precio medio y el numero total de productos que tiene el fabricante `Crucial`.**
```sql
SELECT MAX(p.precio), MIN(p.precio), AVG(p.precio), COUNT(*)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE f.nombre = 'Crucial';
```

**16. Muestra el numero total de productos que tiene cada uno de los fabricantes. El listado tambien debe incluir los fabricantes que no tienen ningun producto. El resultado mostrara dos columnas, una con el nombre del fabricante y otra con el numero de productos que tiene. Ordene el resultado descendentemente por el numero de productos.**
```sql
SELECT f.nombre, COUNT(p.id) AS num_productos
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre
ORDER BY num_productos DESC;
```

**17. Muestra el precio maximo, precio minimo y precio medio de los productos de cada uno de los fabricantes. El resultado mostrara el nombre del fabricante junto con los datos que se solicitan.**
```sql
SELECT f.nombre, MAX(p.precio), MIN(p.precio), AVG(p.precio)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
GROUP BY f.id, f.nombre;
```

**18. Muestra el precio maximo, precio minimo, precio medio y el numero total de productos de los fabricantes que tienen un precio medio superior a 200 euros. No es necesario mostrar el nombre del fabricante, con el identificador del fabricante es suficiente.**
```sql
SELECT p.id_fabricante, MAX(p.precio), MIN(p.precio), AVG(p.precio), COUNT(*)
FROM producto p
GROUP BY p.id_fabricante
HAVING AVG(p.precio) > 200;
```

**19. Muestra el nombre de cada fabricante, junto con el precio maximo, precio minimo, precio medio y el numero total de productos de los fabricantes que tienen un precio medio superior a 200 euros.**
```sql
SELECT f.nombre, MAX(p.precio), MIN(p.precio), AVG(p.precio), COUNT(*)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
GROUP BY f.id, f.nombre
HAVING AVG(p.precio) > 200;
```

**20. Calcula el numero de productos que tienen un precio mayor o igual a 180 euros.**
```sql
SELECT COUNT(*)
FROM producto
WHERE precio >= 180;
```

**21. Calcula el numero de productos que tiene cada fabricante con un precio mayor o igual a 180 euros.**
```sql
SELECT f.nombre, COUNT(p.id)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio >= 180
GROUP BY f.id, f.nombre;
```

**22. Lista el precio medio los productos de cada fabricante, mostrando solamente el identificador del fabricante.**
```sql
SELECT id_fabricante, AVG(precio)
FROM producto
GROUP BY id_fabricante;
```

**23. Lista el precio medio los productos de cada fabricante, mostrando solamente el nombre del fabricante.**
```sql
SELECT f.nombre, AVG(p.precio)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
GROUP BY f.id, f.nombre;
```

**24. Lista los nombres de los fabricantes cuyos productos tienen un precio medio mayor o igual a 150 euros.**
```sql
SELECT f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
GROUP BY f.id, f.nombre
HAVING AVG(p.precio) >= 150;
```

**25. Devuelve un listado con los nombres de los fabricantes que tienen 2 o mas productos.**
```sql
SELECT f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
GROUP BY f.id, f.nombre
HAVING COUNT(*) >= 2;
```

**26. Devuelve un listado con los nombres de los fabricantes y el numero de productos que tiene cada uno con un precio superior o igual a 220 euros. No es necesario mostrar el nombre de los fabricantes que no tienen productos que cumplan la condicion.**
```sql
SELECT f.nombre, COUNT(p.id)
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio >= 220
GROUP BY f.id, f.nombre;
```

**27. Devuelve un listado con los nombres de los fabricantes y el numero de productos que tiene cada uno con un precio superior o igual a 220 euros. El listado debe mostrar el nombre de todos los fabricantes, es decir, si hay algun fabricante que no tiene productos con un precio superior o igual a 220 euros debera aparecer en el listado con un valor igual a 0 en el numero de productos.**
```sql
SELECT f.nombre, COUNT(CASE WHEN p.precio >= 220 THEN 1 END) AS num_productos
FROM fabricante f
LEFT JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre;
```

**28. Devuelve un listado con los nombres de los fabricantes donde la suma del precio de todos sus productos es superior a 1000 euros.**
```sql
SELECT f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
GROUP BY f.id, f.nombre
HAVING SUM(p.precio) > 1000;
```

**29. Devuelve un listado con el nombre del producto mas caro que tiene cada fabricante. El resultado debe tener tres columnas: nombre del producto, precio y nombre del fabricante. El resultado tiene que estar ordenado alfabeticamente de menor a mayor por el nombre del fabricante.**
```sql
SELECT p.nombre, p.precio, f.nombre
FROM producto p
INNER JOIN fabricante f ON p.id_fabricante = f.id
WHERE p.precio = (
  SELECT MAX(p2.precio)
  FROM producto p2
  WHERE p2.id_fabricante = f.id
)
ORDER BY f.nombre ASC;
```

---

### 1.1.7 Subconsultas en WHERE

**1. Devuelve todos los productos del fabricante `Lenovo`. (Sin utilizar `INNER JOIN`).**
```sql
SELECT *
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo');
```

**2. Devuelve todos los datos de los productos que tienen el mismo precio que el producto mas caro del fabricante `Lenovo`. (Sin utilizar `INNER JOIN`).**
```sql
SELECT *
FROM producto
WHERE precio = (
  SELECT MAX(precio)
  FROM producto
  WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

**3. Lista el nombre del producto mas caro del fabricante `Lenovo`.**
```sql
SELECT nombre
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
ORDER BY precio DESC
LIMIT 1;
```

**4. Lista el nombre del producto mas barato del fabricante `Hewlett-Packard`.**
```sql
SELECT nombre
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Hewlett-Packard')
ORDER BY precio ASC
LIMIT 1;
```

**5. Devuelve todos los productos de la base de datos que tienen un precio mayor o igual al producto mas caro del fabricante `Lenovo`.**
```sql
SELECT *
FROM producto
WHERE precio >= (
  SELECT MAX(precio)
  FROM producto
  WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

**6. Lista todos los productos del fabricante `Asus` que tienen un precio superior al precio medio de todos sus productos.**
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

**7. Devuelve el producto mas caro que existe en la tabla `producto` sin hacer uso de `MAX`, `ORDER BY` ni `LIMIT`.**
```sql
SELECT *
FROM producto
WHERE precio >= ALL (SELECT precio FROM producto);
```

**8. Devuelve el producto mas barato que existe en la tabla `producto` sin hacer uso de `MIN`, `ORDER BY` ni `LIMIT`.**
```sql
SELECT *
FROM producto
WHERE precio <= ALL (SELECT precio FROM producto);
```

**9. Devuelve los nombres de los fabricantes que tienen productos asociados. (Utilizando `ALL` o `ANY`).**
```sql
SELECT nombre
FROM fabricante
WHERE id = ANY (SELECT id_fabricante FROM producto);
```

**10. Devuelve los nombres de los fabricantes que no tienen productos asociados. (Utilizando `ALL` o `ANY`).**
```sql
SELECT nombre
FROM fabricante
WHERE id <> ALL (SELECT id_fabricante FROM producto);
```

**11. Devuelve los nombres de los fabricantes que tienen productos asociados. (Utilizando `IN` o `NOT IN`).**
```sql
SELECT nombre
FROM fabricante
WHERE id IN (SELECT id_fabricante FROM producto);
```

**12. Devuelve los nombres de los fabricantes que no tienen productos asociados. (Utilizando `IN` o `NOT IN`).**
```sql
SELECT nombre
FROM fabricante
WHERE id NOT IN (SELECT id_fabricante FROM producto);
```

**13. Devuelve los nombres de los fabricantes que tienen productos asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**
```sql
SELECT f.nombre
FROM fabricante f
WHERE EXISTS (SELECT 1 FROM producto p WHERE p.id_fabricante = f.id);
```

**14. Devuelve los nombres de los fabricantes que no tienen productos asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**
```sql
SELECT f.nombre
FROM fabricante f
WHERE NOT EXISTS (SELECT 1 FROM producto p WHERE p.id_fabricante = f.id);
```

**15. Lista el nombre de cada fabricante con el nombre y el precio de su producto mas caro.**
```sql
SELECT f.nombre AS fabricante, p.nombre AS producto, p.precio
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
WHERE p.precio = (
  SELECT MAX(p2.precio)
  FROM producto p2
  WHERE p2.id_fabricante = f.id
);
```

**16. Devuelve un listado de todos los productos que tienen un precio mayor o igual a la media de todos los productos de su mismo fabricante.**
```sql
SELECT p.*
FROM producto p
WHERE p.precio >= (
  SELECT AVG(p2.precio)
  FROM producto p2
  WHERE p2.id_fabricante = p.id_fabricante
);
```

**17. Lista el nombre del producto mas caro del fabricante `Lenovo`.**
```sql
SELECT nombre
FROM producto
WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
AND precio = (
  SELECT MAX(precio)
  FROM producto
  WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

---

### 1.1.8 Subconsultas en HAVING

**1. Devuelve un listado con todos los nombres de los fabricantes que tienen el mismo numero de productos que el fabricante `Lenovo`.**
```sql
SELECT f.nombre
FROM fabricante f
INNER JOIN producto p ON f.id = p.id_fabricante
GROUP BY f.id, f.nombre
HAVING COUNT(*) = (
  SELECT COUNT(*)
  FROM producto
  WHERE id_fabricante = (SELECT id FROM fabricante WHERE nombre = 'Lenovo')
);
```

---

## 1.2 Gestión de Empleados

### 1.2.1 Esquema de la base de datos

```sql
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

### 1.2.2 Datos de prueba

```sql
INSERT INTO departamento VALUES
(1, 'Desarrollo', 120000, 6000),
(2, 'Sistemas', 150000, 21000),
(3, 'Recursos Humanos', 280000, 25000),
(4, 'Contabilidad', 110000, 3000),
(5, 'I+D', 375000, 380000),
(6, 'Proyectos', 0, 0),
(7, 'Publicidad', 0, 1000);

INSERT INTO empleado VALUES
(1, '32481596F', 'Aarón', 'Rivero', 'Gómez', 1),
(2, 'Y5575632D', 'Adela', 'Salas', 'Díaz', 2),
(3, 'R6970642B', 'Adolfo', 'Rubio', 'Flores', 3),
(4, '77705545E', 'Adrián', 'Suárez', NULL, 4),
(5, '17087203C', 'Marcos', 'Loyola', 'Méndez', 5),
(6, '38382980M', 'María', 'Santana', 'Moreno', 1),
(7, '80576669X', 'Pilar', 'Ruiz', NULL, 2),
(8, '71651431Z', 'Pepe', 'Ruiz', 'Santana', 3),
(9, '56399183D', 'Juan', 'Gómez', 'López', 2),
(10, '46384486H', 'Diego', 'Flores', 'Salas', 5),
(11, '67389283A', 'Marta', 'Herrera', 'Gil', 1),
(12, '41234836R', 'Irene', 'Salas', 'Flores', NULL),
(13, '82635162B', 'Juan Antonio', 'Sáez', 'Guerrero', NULL);
```

---

### 1.2.3 Consultas sobre una tabla

**1. Lista el primer apellido de todos los empleados.**
```sql
SELECT apellido1
FROM empleado;
```

**2. Lista el primer apellido de los empleados eliminando los apellidos que estén repetidos.**
```sql
SELECT DISTINCT apellido1
FROM empleado;
```

**3. Lista todas las columnas de la tabla `empleado`.**
```sql
SELECT *
FROM empleado;
```

**4. Lista el nombre y los apellidos de todos los empleados.**
```sql
SELECT nombre, apellido1, apellido2
FROM empleado;
```

**5. Lista el identificador de los departamentos de los empleados que aparecen en la tabla `empleado`.**
```sql
SELECT id_departamento
FROM empleado;
```

**6. Lista el identificador de los departamentos de los empleados que aparecen en la tabla `empleado`, eliminando los identificadores que aparecen repetidos.**
```sql
SELECT DISTINCT id_departamento
FROM empleado;
```

**7. Lista el nombre y apellidos de los empleados en una única columna.**
```sql
SELECT CONCAT(nombre, ' ', apellido1, ' ', IFNULL(apellido2, '')) AS nombre_completo
FROM empleado;
```

**8. Lista el nombre y apellidos de los empleados en una única columna, convirtiendo todos los caracteres en mayúscula.**
```sql
SELECT UPPER(CONCAT(nombre, ' ', apellido1, ' ', IFNULL(apellido2, ''))) AS nombre_completo
FROM empleado;
```

**9. Lista el nombre y apellidos de los empleados en una única columna, convirtiendo todos los caracteres en minúscula.**
```sql
SELECT LOWER(CONCAT(nombre, ' ', apellido1, ' ', IFNULL(apellido2, ''))) AS nombre_completo
FROM empleado;
```

**10. Lista el identificador de los empleados junto al nif, pero el nif deberá aparecer en dos columnas, una mostrará únicamente los dígitos del nif y la otra la letra.**
```sql
SELECT id,
       LEFT(nif, LENGTH(nif) - 1) AS digitos,
       RIGHT(nif, 1) AS letra
FROM empleado;
```

**11. Lista el nombre de cada departamento y el valor del presupuesto actual del que dispone. Para calcular este dato tendrá que restar al valor del presupuesto inicial (columna presupuesto) los gastos que se han generado (columna gastos). Tenga en cuenta que en algunos casos pueden existir valores negativos. Utilice un alias apropiado para la nueva columna.**
```sql
SELECT nombre, (presupuesto - gastos) AS presupuesto_actual
FROM departamento;
```

**12. Lista el nombre de los departamentos y el valor del presupuesto actual ordenado de forma ascendente.**
```sql
SELECT nombre, (presupuesto - gastos) AS presupuesto_actual
FROM departamento
ORDER BY presupuesto_actual ASC;
```

**13. Lista el nombre de todos los departamentos ordenados de forma ascendente.**
```sql
SELECT nombre
FROM departamento
ORDER BY nombre ASC;
```

**14. Lista el nombre de todos los departamentos ordenados de forma descendente.**
```sql
SELECT nombre
FROM departamento
ORDER BY nombre DESC;
```

**15. Lista los apellidos y el nombre de todos los empleados, ordenados de forma alfabética tendiendo en cuenta en primer lugar sus apellidos y luego su nombre.**
```sql
SELECT apellido1, apellido2, nombre
FROM empleado
ORDER BY apellido1 ASC, apellido2 ASC, nombre ASC;
```

**16. Devuelve una lista con el nombre y el presupuesto, de los 3 departamentos que tienen mayor presupuesto.**
```sql
SELECT nombre, presupuesto
FROM departamento
ORDER BY presupuesto DESC
LIMIT 3;
```

**17. Devuelve una lista con el nombre y el presupuesto, de los 3 departamentos que tienen menor presupuesto.**
```sql
SELECT nombre, presupuesto
FROM departamento
ORDER BY presupuesto ASC
LIMIT 3;
```

**18. Devuelve una lista con el nombre y el gasto, de los 2 departamentos que tienen mayor gasto.**
```sql
SELECT nombre, gastos
FROM departamento
ORDER BY gastos DESC
LIMIT 2;
```

**19. Devuelve una lista con el nombre y el gasto, de los 2 departamentos que tienen menor gasto.**
```sql
SELECT nombre, gastos
FROM departamento
ORDER BY gastos ASC
LIMIT 2;
```

**20. Devuelve una lista con 5 filas a partir de la tercera fila de la tabla `empleado`. La tercera fila se debe incluir en la respuesta. La respuesta debe incluir todas las columnas de la tabla `empleado`.**
```sql
SELECT *
FROM empleado
LIMIT 5 OFFSET 2;
```

**21. Devuelve una lista con el nombre de los departamentos y el presupuesto, de aquellos que tienen un presupuesto mayor o igual a 150000 euros.**
```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto >= 150000;
```

**22. Devuelve una lista con el nombre de los departamentos y el gasto, de aquellos que tienen menos de 5000 euros de gastos.**
```sql
SELECT nombre, gastos
FROM departamento
WHERE gastos < 5000;
```

**23. Devuelve una lista con el nombre de los departamentos y el presupuesto, de aquellos que tienen un presupuesto entre 100000 y 200000 euros. Sin utilizar el operador `BETWEEN`.**
```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto >= 100000 AND presupuesto <= 200000;
```

**24. Devuelve una lista con el nombre de los departamentos que no tienen un presupuesto entre 100000 y 200000 euros. Sin utilizar el operador `BETWEEN`.**
```sql
SELECT nombre
FROM departamento
WHERE presupuesto < 100000 OR presupuesto > 200000;
```

**25. Devuelve una lista con el nombre de los departamentos que tienen un presupuesto entre 100000 y 200000 euros. Utilizando el operador `BETWEEN`.**
```sql
SELECT nombre
FROM departamento
WHERE presupuesto BETWEEN 100000 AND 200000;
```

**26. Devuelve una lista con el nombre de los departamentos que no tienen un presupuesto entre 100000 y 200000 euros. Utilizando el operador `BETWEEN`.**
```sql
SELECT nombre
FROM departamento
WHERE presupuesto NOT BETWEEN 100000 AND 200000;
```

**27. Devuelve una lista con el nombre de los departamentos, gastos y presupuesto, de aquellos departamentos donde los gastos sean mayores que el presupuesto del que disponen.**
```sql
SELECT nombre, gastos, presupuesto
FROM departamento
WHERE gastos > presupuesto;
```

**28. Devuelve una lista con el nombre de los departamentos, gastos y presupuesto, de aquellos departamentos donde los gastos sean menores que el presupuesto del que disponen.**
```sql
SELECT nombre, gastos, presupuesto
FROM departamento
WHERE gastos < presupuesto;
```

**29. Devuelve una lista con el nombre de los departamentos, gastos y presupuesto, de aquellos departamentos donde los gastos sean iguales al presupuesto del que disponen.**
```sql
SELECT nombre, gastos, presupuesto
FROM departamento
WHERE gastos = presupuesto;
```

**30. Lista todos los datos de los empleados cuyo segundo apellido sea `NULL`.**
```sql
SELECT *
FROM empleado
WHERE apellido2 IS NULL;
```

**31. Lista todos los datos de los empleados cuyo segundo apellido no sea `NULL`.**
```sql
SELECT *
FROM empleado
WHERE apellido2 IS NOT NULL;
```

**32. Lista todos los datos de los empleados cuyo segundo apellido sea `López`.**
```sql
SELECT *
FROM empleado
WHERE apellido2 = 'López';
```

**33. Lista todos los datos de los empleados cuyo segundo apellido sea `Díaz` o `Moreno`. Sin utilizar el operador `IN`.**
```sql
SELECT *
FROM empleado
WHERE apellido2 = 'Díaz' OR apellido2 = 'Moreno';
```

**34. Lista todos los datos de los empleados cuyo segundo apellido sea `Díaz` o `Moreno`. Utilizando el operador `IN`.**
```sql
SELECT *
FROM empleado
WHERE apellido2 IN ('Díaz', 'Moreno');
```

**35. Lista los nombres, apellidos y nif de los empleados que trabajan en el departamento `3`.**
```sql
SELECT nombre, apellido1, apellido2, nif
FROM empleado
WHERE id_departamento = 3;
```

**36. Lista los nombres, apellidos y nif de los empleados que trabajan en los departamentos `2`, `4` o `5`.**
```sql
SELECT nombre, apellido1, apellido2, nif
FROM empleado
WHERE id_departamento IN (2, 4, 5);
```

---

### 1.2.4 Consultas multitabla - Composición interna

**1. Devuelve un listado con los empleados y los datos de los departamentos donde trabaja cada uno.**
```sql
SELECT e.*, d.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id;
```

**2. Devuelve un listado con los empleados y los datos de los departamentos donde trabaja cada uno. Ordena el resultado, en primer lugar por el nombre del departamento (en orden alfabético) y en segundo lugar por los apellidos y el nombre de los empleados.**
```sql
SELECT e.*, d.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
ORDER BY d.nombre ASC, e.apellido1 ASC, e.apellido2 ASC, e.nombre ASC;
```

**3. Devuelve un listado con el identificador y el nombre del departamento, solamente de aquellos departamentos que tienen empleados.**
```sql
SELECT DISTINCT d.id, d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento;
```

**4. Devuelve un listado con el identificador, el nombre del departamento y el valor del presupuesto actual del que dispone, solamente de aquellos departamentos que tienen empleados. El valor del presupuesto actual lo puede calcular restando al valor del presupuesto inicial (columna presupuesto) el valor de los gastos que ha generado (columna gastos).**
```sql
SELECT DISTINCT d.id, d.nombre, (d.presupuesto - d.gastos) AS presupuesto_actual
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento;
```

**5. Devuelve el nombre del departamento donde trabaja el empleado que tiene el nif `38382980M`.**
```sql
SELECT d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE e.nif = '38382980M';
```

**6. Devuelve el nombre del departamento donde trabaja el empleado `Pepe Ruiz Santana`.**
```sql
SELECT d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE e.nombre = 'Pepe' AND e.apellido1 = 'Ruiz' AND e.apellido2 = 'Santana';
```

**7. Devuelve un listado con los datos de los empleados que trabajan en el departamento de `I+D`. Ordena el resultado alfabéticamente.**
```sql
SELECT e.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
WHERE d.nombre = 'I+D'
ORDER BY e.apellido1 ASC, e.apellido2 ASC, e.nombre ASC;
```

**8. Devuelve un listado con los datos de los empleados que trabajan en el departamento de `Sistemas`, `Contabilidad` o `I+D`. Ordena el resultado alfabéticamente.**
```sql
SELECT e.*
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
WHERE d.nombre IN ('Sistemas', 'Contabilidad', 'I+D')
ORDER BY e.apellido1 ASC, e.apellido2 ASC, e.nombre ASC;
```

**9. Devuelve una lista con el nombre de los empleados que tienen los departamentos que no tienen un presupuesto entre 100000 y 200000 euros.**
```sql
SELECT e.nombre
FROM empleado e
INNER JOIN departamento d ON e.id_departamento = d.id
WHERE d.presupuesto NOT BETWEEN 100000 AND 200000;
```

**10. Devuelve un listado con el nombre de los departamentos donde existe algún empleado cuyo segundo apellido sea `NULL`. Tenga en cuenta que no debe mostrar nombres de departamentos que estén repetidos.**
```sql
SELECT DISTINCT d.nombre
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE e.apellido2 IS NULL;
```

---

### 1.2.5 Consultas multitabla - Composición externa

**1. Devuelve un listado con todos los empleados junto con los datos de los departamentos donde trabajan. Este listado también debe incluir los empleados que no tienen ningún departamento asociado.**
```sql
SELECT e.*, d.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id;
```

**2. Devuelve un listado donde sólo aparezcan aquellos empleados que no tienen ningún departamento asociado.**
```sql
SELECT e.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id
WHERE d.id IS NULL;
```

**3. Devuelve un listado donde sólo aparezcan aquellos departamentos que no tienen ningún empleado asociado.**
```sql
SELECT d.*
FROM departamento d
LEFT JOIN empleado e ON d.id = e.id_departamento
WHERE e.id IS NULL;
```

**4. Devuelve un listado con todos los empleados junto con los datos de los departamentos donde trabajan. El listado debe incluir los empleados que no tienen ningún departamento asociado y los departamentos que no tienen ningún empleado asociado. Ordene el listado alfabéticamente por el nombre del departamento.**
```sql
SELECT e.*, d.*
FROM empleado e
LEFT JOIN departamento d ON e.id_departamento = d.id
UNION
SELECT e.*, d.*
FROM empleado e
RIGHT JOIN departamento d ON e.id_departamento = d.id
ORDER BY nombre;
```

**5. Devuelve un listado con los empleados que no tienen ningún departamento asociado y los departamentos que no tienen ningún empleado asociado. Ordene el listado alfabéticamente por el nombre del departamento.**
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
ORDER BY nombre;
```

---

### 1.2.6 Consultas resumen

**1. Calcula la suma del presupuesto de todos los departamentos.**
```sql
SELECT SUM(presupuesto) AS suma_presupuesto
FROM departamento;
```

**2. Calcula la media del presupuesto de todos los departamentos.**
```sql
SELECT AVG(presupuesto) AS media_presupuesto
FROM departamento;
```

**3. Calcula el valor mínimo del presupuesto de todos los departamentos.**
```sql
SELECT MIN(presupuesto) AS presupuesto_minimo
FROM departamento;
```

**4. Calcula el nombre del departamento y el presupuesto que tiene asignado, del departamento con menor presupuesto.**
```sql
SELECT nombre, presupuesto
FROM departamento
ORDER BY presupuesto ASC
LIMIT 1;
```

**5. Calcula el valor máximo del presupuesto de todos los departamentos.**
```sql
SELECT MAX(presupuesto) AS presupuesto_maximo
FROM departamento;
```

**6. Calcula el nombre del departamento y el presupuesto que tiene asignado, del departamento con mayor presupuesto.**
```sql
SELECT nombre, presupuesto
FROM departamento
ORDER BY presupuesto DESC
LIMIT 1;
```

**7. Calcula el número total de empleados que hay en la tabla `empleado`.**
```sql
SELECT COUNT(*) AS total_empleados
FROM empleado;
```

**8. Calcula el número de empleados que no tienen `NULL` en su segundo apellido.**
```sql
SELECT COUNT(apellido2) AS empleados_con_apellido2
FROM empleado;
```

**9. Calcula el número de empleados que hay en cada departamento. Tienes que devolver dos columnas, una con el nombre del departamento y otra con el número de empleados que tiene asignados.**
```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
GROUP BY d.id, d.nombre;
```

**10. Calcula el nombre de los departamentos que tienen más de 2 empleados. El resultado debe tener dos columnas, una con el nombre del departamento y otra con el número de empleados que tiene asignados.**
```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
GROUP BY d.id, d.nombre
HAVING COUNT(e.id) > 2;
```

**11. Calcula el número de empleados que trabajan en cada uno de los departamentos. El resultado de esta consulta también tiene que incluir aquellos departamentos que no tienen ningún empleado asociado.**
```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
LEFT JOIN empleado e ON d.id = e.id_departamento
GROUP BY d.id, d.nombre;
```

**12. Calcula el número de empleados que trabajan en cada unos de los departamentos que tienen un presupuesto mayor a 200000 euros.**
```sql
SELECT d.nombre, COUNT(e.id) AS num_empleados
FROM departamento d
INNER JOIN empleado e ON d.id = e.id_departamento
WHERE d.presupuesto > 200000
GROUP BY d.id, d.nombre;
```

---

### 1.2.7 Subconsultas

**1. Devuelve un listado con todos los empleados que tiene el departamento de `Sistemas`. (Sin utilizar `INNER JOIN`).**
```sql
SELECT *
FROM empleado
WHERE id_departamento = (
  SELECT id
  FROM departamento
  WHERE nombre = 'Sistemas'
);
```

**2. Devuelve el nombre del departamento con mayor presupuesto y la cantidad que tiene asignada.**
```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto = (
  SELECT MAX(presupuesto)
  FROM departamento
);
```

**3. Devuelve el nombre del departamento con menor presupuesto y la cantidad que tiene asignada.**
```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto = (
  SELECT MIN(presupuesto)
  FROM departamento
);
```

**4. Devuelve el nombre del departamento con mayor presupuesto y la cantidad que tiene asignada. Sin hacer uso de `MAX`, `ORDER BY` ni `LIMIT`.**
```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto >= ALL (
  SELECT presupuesto
  FROM departamento
);
```

**5. Devuelve el nombre del departamento con menor presupuesto y la cantidad que tiene asignada. Sin hacer uso de `MIN`, `ORDER BY` ni `LIMIT`.**
```sql
SELECT nombre, presupuesto
FROM departamento
WHERE presupuesto <= ALL (
  SELECT presupuesto
  FROM departamento
);
```

**6. Devuelve los nombres de los departamentos que tienen empleados asociados. (Utilizando `ALL` o `ANY`).**
```sql
SELECT nombre
FROM departamento
WHERE id = ANY (
  SELECT id_departamento
  FROM empleado
  WHERE id_departamento IS NOT NULL
);
```

**7. Devuelve los nombres de los departamentos que no tienen empleados asociados. (Utilizando `ALL` o `ANY`).**
```sql
SELECT nombre
FROM departamento
WHERE id <> ALL (
  SELECT id_departamento
  FROM empleado
  WHERE id_departamento IS NOT NULL
);
```

**8. Devuelve los nombres de los departamentos que tienen empleados asociados. (Utilizando `IN` o `NOT IN`).**
```sql
SELECT nombre
FROM departamento
WHERE id IN (
  SELECT id_departamento
  FROM empleado
  WHERE id_departamento IS NOT NULL
);
```

**9. Devuelve los nombres de los departamentos que no tienen empleados asociados. (Utilizando `IN` o `NOT IN`).**
```sql
SELECT nombre
FROM departamento
WHERE id NOT IN (
  SELECT id_departamento
  FROM empleado
  WHERE id_departamento IS NOT NULL
);
```

**10. Devuelve los nombres de los departamentos que tienen empleados asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**
```sql
SELECT d.nombre
FROM departamento d
WHERE EXISTS (
  SELECT 1
  FROM empleado e
  WHERE e.id_departamento = d.id
);
```

**11. Devuelve los nombres de los departamentos que no tienen empleados asociados. (Utilizando `EXISTS` o `NOT EXISTS`).**
```sql
SELECT d.nombre
FROM departamento d
WHERE NOT EXISTS (
  SELECT 1
  FROM empleado e
  WHERE e.id_departamento = d.id
);
```

---

## 1.3 Gestion de Ventas

### 1.3.1 Esquema de la base de datos

La base de datos para esta seccion consta de tres tablas: `cliente`, `comercial` y `pedido`.

```sql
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

### 1.3.2 Datos de prueba

```sql
INSERT INTO cliente VALUES
(1, 'Aaron', 'Rivero', 'Gomez', 'Almeria', 100),
(2, 'Adela', 'Salas', 'Diaz', 'Granada', 200),
(3, 'Adolfo', 'Rubio', 'Flores', 'Sevilla', NULL),
(4, 'Adrian', 'Suarez', NULL, 'Jaen', 300),
(5, 'Marcos', 'Loyola', 'Mendez', 'Almeria', 200),
(6, 'Maria', 'Santana', 'Moreno', 'Cadiz', 100),
(7, 'Pilar', 'Ruiz', NULL, 'Sevilla', 300),
(8, 'Pepe', 'Ruiz', 'Santana', 'Huelva', 200),
(9, 'Guillermo', 'Lopez', 'Gomez', 'Granada', 225),
(10, 'Daniel', 'Santana', 'Loyola', 'Sevilla', 125);

INSERT INTO comercial VALUES
(1, 'Daniel', 'Saez', 'Vega', 0.15),
(2, 'Juan', 'Gomez', 'Lopez', 0.13),
(3, 'Diego', 'Flores', 'Salas', 0.11),
(4, 'Marta', 'Herrera', 'Gil', 0.14),
(5, 'Antonio', 'Carretero', 'Ortega', 0.12),
(6, 'Manuel', 'Dominguez', 'Hernandez', 0.13),
(7, 'Antonio', 'Vega', 'Hernandez', 0.11),
(8, 'Alfredo', 'Ruiz', 'Flores', 0.05);

INSERT INTO pedido VALUES
(1, 150.5, '2017-10-05', 5, 2),
(2, 270.65, '2016-09-10', 1, 5),
(3, 65.26, '2017-10-05', 2, 1),
(4, 110.5, '2016-08-17', 8, 3),
(5, 948.5, '2017-09-10', 5, 2),
(6, 2400.6, '2016-07-27', 7, 1),
(7, 5760, '2015-09-10', 2, 1),
(8, 1983.43, '2017-10-10', 4, 6),
(9, 2480.4, '2016-10-10', 8, 3),
(10, 250.45, '2015-06-27', 8, 2),
(11, 75.29, '2016-08-17', 3, 7),
(12, 3045.6, '2017-04-25', 2, 1),
(13, 545.75, '2019-01-25', 6, 1),
(14, 145.82, '2017-02-02', 6, 1),
(15, 370.85, '2019-03-11', 1, 5),
(16, 2389.23, '2019-03-11', 1, 5);
```

---

### 1.3.3 Consultas sobre una tabla

**1. Devuelve un listado con todos los pedidos que se han realizado. Los pedidos deben estar ordenados por la fecha de realizacion, mostrando en primer lugar los pedidos mas recientes.**

```sql
SELECT *
FROM pedido
ORDER BY fecha DESC;
```

**2. Devuelve todos los datos de los dos pedidos de mayor valor.**

```sql
SELECT *
FROM pedido
ORDER BY total DESC
LIMIT 2;
```

**3. Devuelve un listado con los identificadores de los clientes que han realizado algun pedido. Tenga en cuenta que no debe mostrar identificadores que esten repetidos.**

```sql
SELECT DISTINCT id_cliente
FROM pedido;
```

**4. Devuelve un listado de todos los pedidos que se realizaron durante el anio 2017, cuya cantidad total sea superior a 500 euros.**

```sql
SELECT *
FROM pedido
WHERE YEAR(fecha) = 2017
  AND total > 500;
```

**5. Devuelve un listado con el nombre y los apellidos de los comerciales que tienen una comision entre 0.05 y 0.11.**

```sql
SELECT nombre, apellido1, apellido2
FROM comercial
WHERE comision BETWEEN 0.05 AND 0.11;
```

**6. Devuelve el valor de la comision de mayor valor que existe en la tabla `comercial`.**

```sql
SELECT MAX(comision)
FROM comercial;
```

**7. Devuelve el identificador, nombre y primer apellido de aquellos clientes cuyo segundo apellido no es `NULL`. El listado debera estar ordenado alfabeticamente por apellidos y nombre.**

```sql
SELECT id, nombre, apellido1
FROM cliente
WHERE apellido2 IS NOT NULL
ORDER BY apellido1, apellido2, nombre;
```

**8. Devuelve un listado de los nombres de los clientes que empiezan por `A` y terminan por `n` y tambien los nombres que empiezan por `P`. El listado debera estar ordenado alfabeticamente.**

```sql
SELECT nombre
FROM cliente
WHERE (nombre LIKE 'A%n' OR nombre LIKE 'P%')
ORDER BY nombre;
```

**9. Devuelve un listado de los nombres de los clientes que no empiezan por `A`. El listado debera estar ordenado alfabeticamente.**

```sql
SELECT nombre
FROM cliente
WHERE nombre NOT LIKE 'A%'
ORDER BY nombre;
```

**10. Devuelve un listado con los nombres de los comerciales que terminan por `el` o `o`. Tenga en cuenta que se deberan eliminar los nombres repetidos.**

```sql
SELECT DISTINCT nombre
FROM comercial
WHERE nombre LIKE '%el' OR nombre LIKE '%o';
```

---

### 1.3.4 Consultas multitabla - Composicion interna

**1. Devuelve un listado con el identificador, nombre y los apellidos de todos los clientes que han realizado algun pedido. El listado debe estar ordenado alfabeticamente y se deben eliminar los elementos repetidos.**

```sql
SELECT DISTINCT c.id, c.nombre, c.apellido1, c.apellido2
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
ORDER BY c.nombre, c.apellido1, c.apellido2;
```

**2. Devuelve un listado que muestre todos los pedidos que ha realizado cada cliente. El resultado debe mostrar todos los datos de los pedidos y del cliente. El listado debe mostrar los datos de los clientes ordenados alfabeticamente.**

```sql
SELECT c.*, p.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
ORDER BY c.nombre, c.apellido1, c.apellido2;
```

**3. Devuelve un listado que muestre todos los pedidos en los que ha participado un comercial. El resultado debe mostrar todos los datos de los pedidos y de los comerciales. El listado debe mostrar los datos de los comerciales ordenados alfabeticamente.**

```sql
SELECT co.*, p.*
FROM comercial co
INNER JOIN pedido p ON co.id = p.id_comercial
ORDER BY co.nombre, co.apellido1, co.apellido2;
```

**4. Devuelve un listado que muestre todos los clientes, con todos los pedidos que han realizado y con los datos de los comerciales asociados a cada pedido.**

```sql
SELECT c.*, p.*, co.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
INNER JOIN comercial co ON co.id = p.id_comercial;
```

**5. Devuelve un listado de todos los clientes que realizaron un pedido durante el anio `2017`, cuya cantidad este entre `300` euros y `1000` euros.**

```sql
SELECT DISTINCT c.*
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
WHERE YEAR(p.fecha) = 2017
  AND p.total BETWEEN 300 AND 1000;
```

**6. Devuelve el nombre y los apellidos de todos los comerciales que ha participado en algun pedido realizado por `Maria Santana Moreno`.**

```sql
SELECT DISTINCT co.nombre, co.apellido1, co.apellido2
FROM comercial co
INNER JOIN pedido p ON co.id = p.id_comercial
INNER JOIN cliente c ON c.id = p.id_cliente
WHERE c.nombre = 'Maria'
  AND c.apellido1 = 'Santana'
  AND c.apellido2 = 'Moreno';
```

**7. Devuelve el nombre de todos los clientes que han realizado algun pedido con el comercial `Daniel Saez Vega`.**

```sql
SELECT DISTINCT c.nombre, c.apellido1, c.apellido2
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
INNER JOIN comercial co ON co.id = p.id_comercial
WHERE co.nombre = 'Daniel'
  AND co.apellido1 = 'Saez'
  AND co.apellido2 = 'Vega';
```

---

### 1.3.5 Consultas multitabla - Composicion externa

**1. Devuelve un listado con todos los clientes junto con los datos de los pedidos que han realizado. Este listado tambien debe incluir los clientes que no han realizado ningun pedido. El listado debe estar ordenado alfabeticamente por el primer apellido, segundo apellido y nombre de los clientes.**

```sql
SELECT c.*, p.*
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
ORDER BY c.apellido1, c.apellido2, c.nombre;
```

**2. Devuelve un listado con todos los comerciales junto con los datos de los pedidos que han realizado. Este listado tambien debe incluir los comerciales que no han realizado ningun pedido. El listado debe estar ordenado alfabeticamente por el primer apellido, segundo apellido y nombre de los comerciales.**

```sql
SELECT co.*, p.*
FROM comercial co
LEFT JOIN pedido p ON co.id = p.id_comercial
ORDER BY co.apellido1, co.apellido2, co.nombre;
```

**3. Devuelve un listado que solamente muestre los clientes que no han realizado ningun pedido.**

```sql
SELECT c.*
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
WHERE p.id IS NULL;
```

**4. Devuelve un listado que solamente muestre los comerciales que no han realizado ningun pedido.**

```sql
SELECT co.*
FROM comercial co
LEFT JOIN pedido p ON co.id = p.id_comercial
WHERE p.id IS NULL;
```

**5. Devuelve un listado con los clientes que no han realizado ningun pedido y de los comerciales que no han participado en ningun pedido. Ordene el listado alfabeticamente por los apellidos y el nombre. En el listado debera diferenciar de algun modo los clientes y los comerciales.**

```sql
SELECT c.nombre, c.apellido1, c.apellido2, 'Cliente' AS tipo
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
WHERE p.id IS NULL
UNION
SELECT co.nombre, co.apellido1, co.apellido2, 'Comercial' AS tipo
FROM comercial co
LEFT JOIN pedido p ON co.id = p.id_comercial
WHERE p.id IS NULL
ORDER BY apellido1, apellido2, nombre;
```

**6. Se podrian realizar las consultas anteriores con `NATURAL LEFT JOIN` o `NATURAL RIGHT JOIN`? Justifique su respuesta.**

No, no se podrian utilizar `NATURAL LEFT JOIN` ni `NATURAL RIGHT JOIN` de forma correcta en estas consultas. La razon es que `NATURAL JOIN` une las tablas automaticamente por las columnas que tengan el mismo nombre. En este esquema, las tablas `cliente`, `comercial` y `pedido` comparten columnas con el mismo nombre como `id` y `nombre`. Si se realizara un `NATURAL JOIN`, la union se haria por todas esas columnas coincidentes, lo cual produciria resultados incorrectos, ya que la relacion real entre las tablas se establece a traves de las claves foraneas `id_cliente` e `id_comercial` de la tabla `pedido`, no a traves de las columnas `id` o `nombre`.

---

### 1.3.6 Consultas resumen

**1. Calcula la cantidad total que suman todos los pedidos que aparecen en la tabla `pedido`.**

```sql
SELECT SUM(total)
FROM pedido;
```

**2. Calcula la cantidad media de todos los pedidos que aparecen en la tabla `pedido`.**

```sql
SELECT AVG(total)
FROM pedido;
```

**3. Calcula el numero total de comerciales distintos que aparecen en la tabla `pedido`.**

```sql
SELECT COUNT(DISTINCT id_comercial)
FROM pedido;
```

**4. Calcula el numero total de clientes que aparecen en la tabla `cliente`.**

```sql
SELECT COUNT(*)
FROM cliente;
```

**5. Calcula cual es la mayor cantidad que aparece en la tabla `pedido`.**

```sql
SELECT MAX(total)
FROM pedido;
```

**6. Calcula cual es la menor cantidad que aparece en la tabla `pedido`.**

```sql
SELECT MIN(total)
FROM pedido;
```

**7. Calcula cual es el valor maximo de categoria para cada una de las ciudades que aparece en la tabla `cliente`.**

```sql
SELECT ciudad, MAX(categoria)
FROM cliente
GROUP BY ciudad;
```

**8. Calcula cual es el maximo valor de los pedidos realizados durante el mismo dia para cada uno de los clientes. Es decir, el mismo cliente puede haber realizado varios pedidos de diferentes cantidades el mismo dia. Se pide que se calcule cual es el pedido de maximo valor para cada uno de los dias en los que un cliente ha realizado un pedido. Muestra el identificador del cliente, nombre, apellidos, la fecha y el valor de la cantidad.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2, p.fecha, MAX(p.total) AS maximo
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2, p.fecha;
```

**9. Calcula cual es el maximo valor de los pedidos realizados durante el mismo dia para cada uno de los clientes, teniendo en cuenta que solo queremos mostrar aquellos pedidos que superen la cantidad de 2000 euros.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2, p.fecha, MAX(p.total) AS maximo
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2, p.fecha
HAVING MAX(p.total) > 2000;
```

**10. Calcula el maximo valor de los pedidos realizados para cada uno de los comerciales durante la fecha `2016-08-17`. Muestra el identificador del comercial, nombre, apellidos y total.**

```sql
SELECT co.id, co.nombre, co.apellido1, co.apellido2, MAX(p.total) AS total
FROM comercial co
INNER JOIN pedido p ON co.id = p.id_comercial
WHERE p.fecha = '2016-08-17'
GROUP BY co.id, co.nombre, co.apellido1, co.apellido2;
```

**11. Devuelve un listado con el identificador de cliente, nombre y apellidos y el numero total de pedidos que ha realizado cada uno de clientes. Tenga en cuenta que pueden existir clientes que no han realizado ningun pedido. Estos clientes tambien deben aparecer en el listado indicando que el numero de pedidos realizados es `0`.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2, COUNT(p.id) AS total_pedidos
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2;
```

**12. Devuelve un listado con el identificador de cliente, nombre y apellidos y el numero total de pedidos que ha realizado cada uno de clientes durante el anio 2017.**

```sql
SELECT c.id, c.nombre, c.apellido1, c.apellido2, COUNT(p.id) AS total_pedidos
FROM cliente c
INNER JOIN pedido p ON c.id = p.id_cliente
WHERE YEAR(p.fecha) = 2017
GROUP BY c.id, c.nombre, c.apellido1, c.apellido2;
```

**13. Devuelve un listado que muestre el identificador de cliente, nombre, primer apellido y el valor de la maxima cantidad del pedido realizado por cada uno de los clientes. El resultado debe mostrar aquellos clientes que no han realizado ningun pedido indicando que la maxima cantidad de sus pedidos realizados es `0`. Puede hacer uso de la funcion `IFNULL`.**

```sql
SELECT c.id, c.nombre, c.apellido1, IFNULL(MAX(p.total), 0) AS maximo_pedido
FROM cliente c
LEFT JOIN pedido p ON c.id = p.id_cliente
GROUP BY c.id, c.nombre, c.apellido1;
```

**14. Devuelve cual ha sido el pedido de maximo valor que se ha realizado cada anio.**

```sql
SELECT YEAR(fecha) AS anio, MAX(total) AS maximo
FROM pedido
GROUP BY YEAR(fecha);
```

**15. Devuelve el numero total de pedidos que se han realizado cada anio.**

```sql
SELECT YEAR(fecha) AS anio, COUNT(*) AS total_pedidos
FROM pedido
GROUP BY YEAR(fecha);
```

---

### 1.3.7 Subconsultas

**1. Devuelve un listado con todos los pedidos que ha realizado `Adela Salas Diaz`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT *
FROM pedido
WHERE id_cliente = (
  SELECT id
  FROM cliente
  WHERE nombre = 'Adela'
    AND apellido1 = 'Salas'
    AND apellido2 = 'Diaz'
);
```

**2. Devuelve el numero de pedidos en los que ha participado el comercial `Daniel Saez Vega`. (Sin utilizar `INNER JOIN`).**

```sql
SELECT COUNT(*)
FROM pedido
WHERE id_comercial = (
  SELECT id
  FROM comercial
  WHERE nombre = 'Daniel'
    AND apellido1 = 'Saez'
    AND apellido2 = 'Vega'
);
```

**3. Devuelve los datos del cliente que realizo el pedido mas caro en el anio `2019`. (Sin utilizar `INNER JOIN`).**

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

**4. Devuelve la fecha y la cantidad del pedido de menor valor realizado por el cliente `Pepe Ruiz Santana`.**

```sql
SELECT fecha, total
FROM pedido
WHERE id_cliente = (
  SELECT id
  FROM cliente
  WHERE nombre = 'Pepe'
    AND apellido1 = 'Ruiz'
    AND apellido2 = 'Santana'
)
ORDER BY total
LIMIT 1;
```

**5. Devuelve un listado con los datos de los clientes y los pedidos, de todos los clientes que han realizado un pedido durante el anio `2017` con un valor mayor o igual al valor medio de los pedidos realizados durante ese mismo anio.**

```sql
SELECT c.*, p.*
FROM cliente c, pedido p
WHERE c.id = p.id_cliente
  AND YEAR(p.fecha) = 2017
  AND p.total >= (
    SELECT AVG(total)
    FROM pedido
    WHERE YEAR(fecha) = 2017
  );
```

**6. Devuelve el pedido mas caro que existe en la tabla `pedido` sin hacer uso de `MAX`, `ORDER BY` ni `LIMIT`.**

```sql
SELECT *
FROM pedido
WHERE total >= ALL (
  SELECT total
  FROM pedido
);
```

**7. Devuelve un listado de los clientes que no han realizado ningun pedido. (Utilizando `ANY` o `ALL`).**

```sql
SELECT *
FROM cliente
WHERE id <> ALL (
  SELECT id_cliente
  FROM pedido
);
```

**8. Devuelve un listado de los comerciales que no han realizado ningun pedido. (Utilizando `ANY` o `ALL`).**

```sql
SELECT *
FROM comercial
WHERE id <> ALL (
  SELECT id_comercial
  FROM pedido
);
```

**9. Devuelve un listado de los clientes que no han realizado ningun pedido. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT *
FROM cliente
WHERE id NOT IN (
  SELECT id_cliente
  FROM pedido
);
```

**10. Devuelve un listado de los comerciales que no han realizado ningun pedido. (Utilizando `IN` o `NOT IN`).**

```sql
SELECT *
FROM comercial
WHERE id NOT IN (
  SELECT id_comercial
  FROM pedido
);
```

**11. Devuelve un listado de los clientes que no han realizado ningun pedido. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT *
FROM cliente c
WHERE NOT EXISTS (
  SELECT 1
  FROM pedido p
  WHERE p.id_cliente = c.id
);
```

**12. Devuelve un listado de los comerciales que no han realizado ningun pedido. (Utilizando `EXISTS` o `NOT EXISTS`).**

```sql
SELECT *
FROM comercial co
WHERE NOT EXISTS (
  SELECT 1
  FROM pedido p
  WHERE p.id_comercial = co.id
);
```

---

## 1.4 Jardinería

### Esquema de la base de datos

```sql
CREATE TABLE oficina (
  codigo_oficina VARCHAR(10) NOT NULL PRIMARY KEY,
  ciudad VARCHAR(30) NOT NULL,
  pais VARCHAR(50) NOT NULL,
  region VARCHAR(50) DEFAULT NULL,
  codigo_postal VARCHAR(10) NOT NULL,
  telefono VARCHAR(20) NOT NULL,
  linea_direccion1 VARCHAR(50) NOT NULL,
  linea_direccion2 VARCHAR(50) DEFAULT NULL
);

CREATE TABLE empleado (
  codigo_empleado INTEGER NOT NULL PRIMARY KEY,
  nombre VARCHAR(50) NOT NULL,
  apellido1 VARCHAR(50) NOT NULL,
  apellido2 VARCHAR(50) DEFAULT NULL,
  extension VARCHAR(10) NOT NULL,
  email VARCHAR(100) NOT NULL,
  codigo_oficina VARCHAR(10) NOT NULL,
  codigo_jefe INTEGER DEFAULT NULL,
  puesto VARCHAR(50) DEFAULT NULL,
  FOREIGN KEY (codigo_oficina) REFERENCES oficina(codigo_oficina),
  FOREIGN KEY (codigo_jefe) REFERENCES empleado(codigo_empleado)
);

CREATE TABLE gama_producto (
  gama VARCHAR(50) NOT NULL PRIMARY KEY,
  descripcion_texto TEXT,
  descripcion_html TEXT,
  imagen VARCHAR(256)
);

CREATE TABLE cliente (
  codigo_cliente INTEGER NOT NULL PRIMARY KEY,
  nombre_cliente VARCHAR(50) NOT NULL,
  nombre_contacto VARCHAR(30) DEFAULT NULL,
  apellido_contacto VARCHAR(30) DEFAULT NULL,
  telefono VARCHAR(15) NOT NULL,
  fax VARCHAR(15) NOT NULL,
  linea_direccion1 VARCHAR(50) NOT NULL,
  linea_direccion2 VARCHAR(50) DEFAULT NULL,
  ciudad VARCHAR(50) NOT NULL,
  region VARCHAR(50) DEFAULT NULL,
  pais VARCHAR(50) DEFAULT NULL,
  codigo_postal VARCHAR(10) DEFAULT NULL,
  codigo_empleado_rep_ventas INTEGER DEFAULT NULL,
  limite_credito NUMERIC(15,2) DEFAULT NULL,
  FOREIGN KEY (codigo_empleado_rep_ventas) REFERENCES empleado(codigo_empleado)
);

CREATE TABLE pedido (
  codigo_pedido INTEGER NOT NULL PRIMARY KEY,
  fecha_pedido DATE NOT NULL,
  fecha_esperada DATE NOT NULL,
  fecha_entrega DATE DEFAULT NULL,
  estado VARCHAR(15) NOT NULL,
  comentarios TEXT,
  codigo_cliente INTEGER NOT NULL,
  FOREIGN KEY (codigo_cliente) REFERENCES cliente(codigo_cliente)
);

CREATE TABLE producto (
  codigo_producto VARCHAR(15) NOT NULL PRIMARY KEY,
  nombre VARCHAR(70) NOT NULL,
  gama VARCHAR(50) NOT NULL,
  dimensiones VARCHAR(25) NULL,
  proveedor VARCHAR(50) DEFAULT NULL,
  descripcion TEXT NULL,
  cantidad_en_stock SMALLINT NOT NULL,
  precio_venta NUMERIC(15,2) NOT NULL,
  precio_proveedor NUMERIC(15,2) DEFAULT NULL,
  FOREIGN KEY (gama) REFERENCES gama_producto(gama)
);

CREATE TABLE detalle_pedido (
  codigo_pedido INTEGER NOT NULL,
  codigo_producto VARCHAR(15) NOT NULL,
  cantidad INTEGER NOT NULL,
  precio_unidad NUMERIC(15,2) NOT NULL,
  numero_linea SMALLINT NOT NULL,
  PRIMARY KEY (codigo_pedido, codigo_producto),
  FOREIGN KEY (codigo_pedido) REFERENCES pedido(codigo_pedido),
  FOREIGN KEY (codigo_producto) REFERENCES producto(codigo_producto)
);

CREATE TABLE pago (
  codigo_cliente INTEGER NOT NULL,
  forma_pago VARCHAR(40) NOT NULL,
  id_transaccion VARCHAR(50) NOT NULL,
  fecha_pago DATE NOT NULL,
  total NUMERIC(15,2) NOT NULL,
  PRIMARY KEY (codigo_cliente, id_transaccion),
  FOREIGN KEY (codigo_cliente) REFERENCES cliente(codigo_cliente)
);
```

---

### 1.4.4 Consultas sobre una tabla

**1. Devuelve un listado con el codigo de oficina y la ciudad donde hay oficinas.**

```sql
SELECT codigo_oficina, ciudad
FROM oficina;
```

**2. Devuelve un listado con la ciudad y el telefono de las oficinas de Espana.**

```sql
SELECT ciudad, telefono
FROM oficina
WHERE pais = 'España';
```

**3. Devuelve un listado con el nombre, apellidos y email de los empleados cuyo jefe tiene un codigo de jefe igual a 7.**

```sql
SELECT nombre, apellido1, apellido2, email
FROM empleado
WHERE codigo_jefe = 7;
```

**4. Devuelve el nombre del puesto, nombre, apellidos y email del jefe de la empresa.**

```sql
SELECT puesto, nombre, apellido1, apellido2, email
FROM empleado
WHERE codigo_jefe IS NULL;
```

**5. Devuelve un listado con el nombre, apellidos y puesto de aquellos empleados que no sean representantes de ventas.**

```sql
SELECT nombre, apellido1, apellido2, puesto
FROM empleado
WHERE puesto <> 'Representante Ventas';
```

**6. Devuelve un listado con el nombre de todos los clientes espanoles.**

```sql
SELECT nombre_cliente
FROM cliente
WHERE pais = 'Spain';
```

**7. Devuelve un listado con los distintos estados por los que puede pasar un pedido.**

```sql
SELECT DISTINCT estado
FROM pedido;
```

**8. Devuelve un listado con el codigo de cliente de aquellos clientes que realizaron algun pago en 2008. Tenga en cuenta que debera eliminar aquellos codigos de cliente que aparezcan repetidos. Resuelva la consulta utilizando la funcion `YEAR` de MySQL.**

```sql
SELECT DISTINCT codigo_cliente
FROM pago
WHERE YEAR(fecha_pago) = 2008;
```

**9. Utilizando la funcion `DATE_FORMAT` de MySQL.**

```sql
SELECT DISTINCT codigo_cliente
FROM pago
WHERE DATE_FORMAT(fecha_pago, '%Y') = '2008';
```

**10. Sin utilizar ninguna de las funciones anteriores.**

```sql
SELECT DISTINCT codigo_cliente
FROM pago
WHERE fecha_pago >= '2008-01-01' AND fecha_pago < '2009-01-01';
```

**11. Devuelve un listado con el codigo de pedido, codigo de cliente, fecha esperada y fecha de entrega de los pedidos que no han sido entregados a tiempo.**

```sql
SELECT codigo_pedido, codigo_cliente, fecha_esperada, fecha_entrega
FROM pedido
WHERE fecha_entrega > fecha_esperada;
```

**12. Devuelve un listado con el codigo de pedido, codigo de cliente, fecha esperada y fecha de entrega de los pedidos cuya fecha de entrega ha sido al menos dos dias antes de la fecha esperada. Utilizando la funcion `ADDDATE` de MySQL.**

```sql
SELECT codigo_pedido, codigo_cliente, fecha_esperada, fecha_entrega
FROM pedido
WHERE fecha_entrega <= ADDDATE(fecha_esperada, INTERVAL -2 DAY);
```

**13. Utilizando la funcion `DATEDIFF` de MySQL.**

```sql
SELECT codigo_pedido, codigo_cliente, fecha_esperada, fecha_entrega
FROM pedido
WHERE DATEDIFF(fecha_esperada, fecha_entrega) >= 2;
```

**14. Seria posible resolver esta consulta utilizando el operador de suma `+` o resta `-`?**

```sql
SELECT codigo_pedido, codigo_cliente, fecha_esperada, fecha_entrega
FROM pedido
WHERE fecha_esperada - INTERVAL 2 DAY >= fecha_entrega;
```

**15. Devuelve un listado de todos los pedidos que fueron rechazados en 2009.**

```sql
SELECT *
FROM pedido
WHERE estado = 'Rechazado' AND YEAR(fecha_pedido) = 2009;
```

**16. Devuelve un listado de todos los pedidos que han sido entregados en el mes de enero de cualquier ano.**

```sql
SELECT *
FROM pedido
WHERE MONTH(fecha_entrega) = 1;
```

**17. Devuelve un listado con todos los pagos que se realizaron en el ano 2008 mediante Paypal. Ordene el resultado de mayor a menor.**

```sql
SELECT *
FROM pago
WHERE YEAR(fecha_pago) = 2008 AND forma_pago = 'Paypal'
ORDER BY total DESC;
```

**18. Devuelve un listado con todas las formas de pago que aparecen en la tabla pago. Tenga en cuenta que no deben aparecer formas de pago repetidas.**

```sql
SELECT DISTINCT forma_pago
FROM pago;
```

**19. Devuelve un listado con todos los productos que pertenecen a la gama Ornamentales y que tienen mas de 100 unidades en stock. El listado debera estar ordenado por su precio de venta, mostrando en primer lugar los de mayor precio.**

```sql
SELECT *
FROM producto
WHERE gama = 'Ornamentales' AND cantidad_en_stock > 100
ORDER BY precio_venta DESC;
```

**20. Devuelve un listado con todos los clientes que sean de la ciudad de Madrid y cuyo representante de ventas tenga el codigo de empleado 11 o 30.**

```sql
SELECT *
FROM cliente
WHERE ciudad = 'Madrid' AND codigo_empleado_rep_ventas IN (11, 30);
```

---

### 1.4.5 Consultas multitabla - Composicion interna

**1. Obten un listado con el nombre de cada cliente y el nombre y apellido de su representante de ventas.**

```sql
SELECT c.nombre_cliente, e.nombre, e.apellido1, e.apellido2
FROM cliente c
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado;
```

**2. Muestra el nombre de los clientes que hayan realizado pagos junto con el nombre de sus representantes de ventas.**

```sql
SELECT DISTINCT c.nombre_cliente, e.nombre, e.apellido1, e.apellido2
FROM cliente c
INNER JOIN pago p ON c.codigo_cliente = p.codigo_cliente
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado;
```

**3. Muestra el nombre de los clientes que no hayan realizado pagos junto con el nombre de sus representantes de ventas.**

```sql
SELECT DISTINCT c.nombre_cliente, e.nombre, e.apellido1, e.apellido2
FROM cliente c
LEFT JOIN pago p ON c.codigo_cliente = p.codigo_cliente
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
WHERE p.codigo_cliente IS NULL;
```

**4. Devuelve el nombre de los clientes que han hecho pagos y el nombre de sus representantes junto con la ciudad de la oficina a la que pertenece el representante.**

```sql
SELECT DISTINCT c.nombre_cliente, e.nombre, e.apellido1, o.ciudad
FROM cliente c
INNER JOIN pago p ON c.codigo_cliente = p.codigo_cliente
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina;
```

**5. Devuelve el nombre de los clientes que no hayan hecho pagos y el nombre de sus representantes junto con la ciudad de la oficina a la que pertenece el representante.**

```sql
SELECT DISTINCT c.nombre_cliente, e.nombre, e.apellido1, o.ciudad
FROM cliente c
LEFT JOIN pago p ON c.codigo_cliente = p.codigo_cliente
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
WHERE p.codigo_cliente IS NULL;
```

**6. Lista la direccion de las oficinas que tengan clientes en Fuenlabrada.**

```sql
SELECT DISTINCT o.linea_direccion1, o.linea_direccion2, o.ciudad
FROM oficina o
INNER JOIN empleado e ON o.codigo_oficina = e.codigo_oficina
INNER JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
WHERE c.ciudad = 'Fuenlabrada';
```

**7. Devuelve el nombre de los clientes y el nombre de sus representantes junto con la ciudad de la oficina a la que pertenece el representante.**

```sql
SELECT c.nombre_cliente, e.nombre, e.apellido1, o.ciudad
FROM cliente c
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina;
```

**8. Devuelve un listado con el nombre de los empleados junto con el nombre de sus jefes.**

```sql
SELECT e.nombre AS nombre_empleado, e.apellido1 AS apellido_empleado,
       j.nombre AS nombre_jefe, j.apellido1 AS apellido_jefe
FROM empleado e
INNER JOIN empleado j ON e.codigo_jefe = j.codigo_empleado;
```

**9. Devuelve un listado que muestre el nombre de cada empleado, el nombre de su jefe y el nombre del jefe de su jefe.**

```sql
SELECT e.nombre AS nombre_empleado,
       j.nombre AS nombre_jefe,
       jj.nombre AS nombre_jefe_del_jefe
FROM empleado e
INNER JOIN empleado j ON e.codigo_jefe = j.codigo_empleado
INNER JOIN empleado jj ON j.codigo_jefe = jj.codigo_empleado;
```

**10. Devuelve el nombre de los clientes a los que no se les ha entregado a tiempo un pedido.**

```sql
SELECT DISTINCT c.nombre_cliente
FROM cliente c
INNER JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
WHERE p.fecha_entrega > p.fecha_esperada;
```

**11. Devuelve un listado de las diferentes gamas de producto que ha comprado cada cliente.**

```sql
SELECT DISTINCT c.nombre_cliente, gp.gama
FROM cliente c
INNER JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
INNER JOIN detalle_pedido dp ON p.codigo_pedido = dp.codigo_pedido
INNER JOIN producto pr ON dp.codigo_producto = pr.codigo_producto
INNER JOIN gama_producto gp ON pr.gama = gp.gama;
```

---

### 1.4.6 Consultas multitabla - Composicion externa

**1. Devuelve un listado que muestre solamente los clientes que no han realizado ningun pago.**

```sql
SELECT c.*
FROM cliente c
LEFT JOIN pago p ON c.codigo_cliente = p.codigo_cliente
WHERE p.codigo_cliente IS NULL;
```

**2. Devuelve un listado que muestre solamente los clientes que no han realizado ningun pedido.**

```sql
SELECT c.*
FROM cliente c
LEFT JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
WHERE p.codigo_pedido IS NULL;
```

**3. Devuelve un listado que muestre los clientes que no han realizado ningun pago y los que no han realizado ningun pedido.**

```sql
SELECT c.*
FROM cliente c
LEFT JOIN pago pa ON c.codigo_cliente = pa.codigo_cliente
LEFT JOIN pedido pe ON c.codigo_cliente = pe.codigo_cliente
WHERE pa.codigo_cliente IS NULL AND pe.codigo_pedido IS NULL;
```

**4. Devuelve un listado que muestre solamente los empleados que no tienen una oficina asociada.**

```sql
SELECT e.*
FROM empleado e
LEFT JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
WHERE o.codigo_oficina IS NULL;
```

**5. Devuelve un listado que muestre solamente los empleados que no tienen un cliente asociado.**

```sql
SELECT e.*
FROM empleado e
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
WHERE c.codigo_cliente IS NULL;
```

**6. Devuelve un listado que muestre solamente los empleados que no tienen un cliente asociado junto con los datos de la oficina donde trabajan.**

```sql
SELECT e.*, o.*
FROM empleado e
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
WHERE c.codigo_cliente IS NULL;
```

**7. Devuelve un listado que muestre los empleados que no tienen una oficina asociada y los que no tienen un cliente asociado.**

```sql
SELECT e.*
FROM empleado e
LEFT JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
WHERE o.codigo_oficina IS NULL OR c.codigo_cliente IS NULL;
```

**8. Devuelve un listado de los productos que nunca han aparecido en un pedido.**

```sql
SELECT p.*
FROM producto p
LEFT JOIN detalle_pedido dp ON p.codigo_producto = dp.codigo_producto
WHERE dp.codigo_producto IS NULL;
```

**9. Devuelve un listado de los productos que nunca han aparecido en un pedido. El resultado debe mostrar el nombre, la descripcion y la imagen del producto.**

```sql
SELECT p.nombre, p.descripcion, gp.imagen
FROM producto p
LEFT JOIN detalle_pedido dp ON p.codigo_producto = dp.codigo_producto
INNER JOIN gama_producto gp ON p.gama = gp.gama
WHERE dp.codigo_producto IS NULL;
```

**10. Devuelve las oficinas donde no trabajan ninguno de los empleados que hayan sido los representantes de ventas de algun cliente que haya realizado la compra de algun producto de la gama Frutales.**

```sql
SELECT o.*
FROM oficina o
WHERE o.codigo_oficina NOT IN (
  SELECT DISTINCT e.codigo_oficina
  FROM empleado e
  INNER JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
  INNER JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
  INNER JOIN detalle_pedido dp ON p.codigo_pedido = dp.codigo_pedido
  INNER JOIN producto pr ON dp.codigo_producto = pr.codigo_producto
  WHERE pr.gama = 'Frutales'
);
```

**11. Devuelve un listado con los clientes que han realizado algun pedido pero no han realizado ningun pago.**

```sql
SELECT DISTINCT c.*
FROM cliente c
INNER JOIN pedido pe ON c.codigo_cliente = pe.codigo_cliente
LEFT JOIN pago pa ON c.codigo_cliente = pa.codigo_cliente
WHERE pa.codigo_cliente IS NULL;
```

**12. Devuelve un listado con los datos de los empleados que no tienen clientes asociados y el nombre de su jefe asociado.**

```sql
SELECT e.*, j.nombre AS nombre_jefe, j.apellido1 AS apellido_jefe
FROM empleado e
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
LEFT JOIN empleado j ON e.codigo_jefe = j.codigo_empleado
WHERE c.codigo_cliente IS NULL;
```

---

### 1.4.7 Consultas resumen

**1. Cuantos empleados hay en la compania?**

```sql
SELECT COUNT(*)
FROM empleado;
```

**2. Cuantos clientes tiene cada pais?**

```sql
SELECT pais, COUNT(*) AS total_clientes
FROM cliente
GROUP BY pais;
```

**3. Cual fue el pago medio en 2009?**

```sql
SELECT AVG(total) AS pago_medio
FROM pago
WHERE YEAR(fecha_pago) = 2009;
```

**4. Cuantos pedidos hay en cada estado? Ordena el resultado de forma descendente por el numero de pedidos.**

```sql
SELECT estado, COUNT(*) AS total_pedidos
FROM pedido
GROUP BY estado
ORDER BY total_pedidos DESC;
```

**5. Calcula el precio de venta del producto mas caro y mas barato en una misma consulta.**

```sql
SELECT MAX(precio_venta) AS precio_maximo, MIN(precio_venta) AS precio_minimo
FROM producto;
```

**6. Calcula el numero de clientes que tiene la empresa.**

```sql
SELECT COUNT(*) AS total_clientes
FROM cliente;
```

**7. Cuantos clientes existen con domicilio en la ciudad de Madrid?**

```sql
SELECT COUNT(*) AS total_clientes
FROM cliente
WHERE ciudad = 'Madrid';
```

**8. Calcula cuantos clientes tiene cada una de las ciudades que empiezan por M.**

```sql
SELECT ciudad, COUNT(*) AS total_clientes
FROM cliente
WHERE ciudad LIKE 'M%'
GROUP BY ciudad;
```

**9. Devuelve el nombre de los representantes de ventas y el numero de clientes al que atiende cada uno.**

```sql
SELECT e.nombre, e.apellido1, COUNT(c.codigo_cliente) AS total_clientes
FROM empleado e
INNER JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
GROUP BY e.codigo_empleado, e.nombre, e.apellido1;
```

**10. Calcula el numero de clientes que no tiene asignado representante de ventas.**

```sql
SELECT COUNT(*) AS total_clientes_sin_representante
FROM cliente
WHERE codigo_empleado_rep_ventas IS NULL;
```

**11. Calcula la fecha del primer y ultimo pago realizado por cada uno de los clientes. El listado debera mostrar el nombre y los apellidos de cada cliente.**

```sql
SELECT c.nombre_cliente, c.nombre_contacto, c.apellido_contacto,
       MIN(p.fecha_pago) AS primer_pago,
       MAX(p.fecha_pago) AS ultimo_pago
FROM cliente c
INNER JOIN pago p ON c.codigo_cliente = p.codigo_cliente
GROUP BY c.codigo_cliente, c.nombre_cliente, c.nombre_contacto, c.apellido_contacto;
```

**12. Calcula el numero de productos diferentes que hay en cada uno de los pedidos.**

```sql
SELECT codigo_pedido, COUNT(DISTINCT codigo_producto) AS total_productos
FROM detalle_pedido
GROUP BY codigo_pedido;
```

**13. Calcula la suma de la cantidad total de todos los productos que aparecen en cada uno de los pedidos.**

```sql
SELECT codigo_pedido, SUM(cantidad) AS cantidad_total
FROM detalle_pedido
GROUP BY codigo_pedido;
```

**14. Devuelve un listado de los 20 productos mas vendidos y el numero total de unidades que se han vendido de cada uno. El listado debera estar ordenado por el numero total de unidades vendidas.**

```sql
SELECT dp.codigo_producto, p.nombre, SUM(dp.cantidad) AS total_unidades
FROM detalle_pedido dp
INNER JOIN producto p ON dp.codigo_producto = p.codigo_producto
GROUP BY dp.codigo_producto, p.nombre
ORDER BY total_unidades DESC
LIMIT 20;
```

**15. La facturacion que ha tenido la empresa en toda la historia, indicando la base imponible, el IVA y el total facturado. La base imponible se calcula sumando el coste del producto por el numero de unidades vendidas de la tabla detalle_pedido. El IVA es el 21% de la base imponible, y el total la suma de los dos campos anteriores.**

```sql
SELECT SUM(dp.cantidad * dp.precio_unidad) AS base_imponible,
       SUM(dp.cantidad * dp.precio_unidad) * 0.21 AS iva,
       SUM(dp.cantidad * dp.precio_unidad) * 1.21 AS total_facturado
FROM detalle_pedido dp;
```

**16. La misma informacion que en la pregunta anterior, pero agrupada por codigo de producto.**

```sql
SELECT dp.codigo_producto,
       SUM(dp.cantidad * dp.precio_unidad) AS base_imponible,
       SUM(dp.cantidad * dp.precio_unidad) * 0.21 AS iva,
       SUM(dp.cantidad * dp.precio_unidad) * 1.21 AS total_facturado
FROM detalle_pedido dp
GROUP BY dp.codigo_producto;
```

**17. La misma informacion que en la pregunta anterior, pero agrupada por codigo de producto filtrada por los codigos que empiecen por OR.**

```sql
SELECT dp.codigo_producto,
       SUM(dp.cantidad * dp.precio_unidad) AS base_imponible,
       SUM(dp.cantidad * dp.precio_unidad) * 0.21 AS iva,
       SUM(dp.cantidad * dp.precio_unidad) * 1.21 AS total_facturado
FROM detalle_pedido dp
WHERE dp.codigo_producto LIKE 'OR%'
GROUP BY dp.codigo_producto;
```

**18. Lista las ventas totales de los productos que hayan facturado mas de 3000 euros. Se mostrara el nombre, unidades vendidas, total facturado y total facturado con impuestos (21% IVA).**

```sql
SELECT p.nombre,
       SUM(dp.cantidad) AS unidades_vendidas,
       SUM(dp.cantidad * dp.precio_unidad) AS total_facturado,
       SUM(dp.cantidad * dp.precio_unidad) * 1.21 AS total_con_iva
FROM detalle_pedido dp
INNER JOIN producto p ON dp.codigo_producto = p.codigo_producto
GROUP BY dp.codigo_producto, p.nombre
HAVING total_facturado > 3000;
```

**19. Muestre la suma total de todos los pagos que se realizaron para cada uno de los anos que aparecen en la tabla pagos.**

```sql
SELECT YEAR(fecha_pago) AS ano, SUM(total) AS total_pagos
FROM pago
GROUP BY YEAR(fecha_pago);
```

---

### 1.4.8 Subconsultas

**1. Devuelve el nombre del cliente con mayor limite de credito.**

```sql
SELECT nombre_cliente
FROM cliente
WHERE limite_credito = (SELECT MAX(limite_credito) FROM cliente);
```

**2. Devuelve el nombre del producto que tenga el precio de venta mas caro.**

```sql
SELECT nombre
FROM producto
WHERE precio_venta = (SELECT MAX(precio_venta) FROM producto);
```

**3. Devuelve el nombre del producto del que se han vendido mas unidades. (Tenga en cuenta que tendra que calcular cual es el numero total de unidades que se han vendido de cada producto a partir de los datos de la tabla detalle_pedido)**

```sql
SELECT p.nombre
FROM producto p
INNER JOIN detalle_pedido dp ON p.codigo_producto = dp.codigo_producto
GROUP BY p.codigo_producto, p.nombre
HAVING SUM(dp.cantidad) = (
  SELECT SUM(dp2.cantidad)
  FROM detalle_pedido dp2
  GROUP BY dp2.codigo_producto
  ORDER BY SUM(dp2.cantidad) DESC
  LIMIT 1
);
```

**4. Los clientes cuyo limite de credito sea mayor que los pagos que haya realizado. (Sin utilizar INNER JOIN).**

```sql
SELECT nombre_cliente
FROM cliente
WHERE limite_credito > (
  SELECT IFNULL(SUM(total), 0)
  FROM pago
  WHERE pago.codigo_cliente = cliente.codigo_cliente
);
```

**5. Devuelve el producto que mas unidades tiene en stock.**

```sql
SELECT *
FROM producto
WHERE cantidad_en_stock = (SELECT MAX(cantidad_en_stock) FROM producto);
```

**6. Devuelve el producto que menos unidades tiene en stock.**

```sql
SELECT *
FROM producto
WHERE cantidad_en_stock = (SELECT MIN(cantidad_en_stock) FROM producto);
```

**7. Devuelve el nombre, los apellidos y el email de los empleados que estan a cargo de Alberto Soria.**

```sql
SELECT nombre, apellido1, apellido2, email
FROM empleado
WHERE codigo_jefe = (
  SELECT codigo_empleado
  FROM empleado
  WHERE nombre = 'Alberto' AND apellido1 = 'Soria'
);
```

**8. Devuelve el nombre del cliente con mayor limite de credito. (Usando ALL o ANY)**

```sql
SELECT nombre_cliente
FROM cliente
WHERE limite_credito >= ALL (SELECT limite_credito FROM cliente);
```

**9. Devuelve el nombre del producto que tenga el precio de venta mas caro. (Usando ALL o ANY)**

```sql
SELECT nombre
FROM producto
WHERE precio_venta >= ALL (SELECT precio_venta FROM producto);
```

**10. Devuelve el producto que menos unidades tiene en stock. (Usando ALL o ANY)**

```sql
SELECT *
FROM producto
WHERE cantidad_en_stock <= ALL (SELECT cantidad_en_stock FROM producto);
```

**11. Devuelve el nombre, apellido1 y cargo de los empleados que no representen a ningun cliente. (Usando IN/NOT IN)**

```sql
SELECT nombre, apellido1, puesto
FROM empleado
WHERE codigo_empleado NOT IN (
  SELECT DISTINCT codigo_empleado_rep_ventas
  FROM cliente
  WHERE codigo_empleado_rep_ventas IS NOT NULL
);
```

**12. Devuelve un listado que muestre solamente los clientes que no han realizado ningun pago. (Usando IN/NOT IN)**

```sql
SELECT *
FROM cliente
WHERE codigo_cliente NOT IN (
  SELECT DISTINCT codigo_cliente
  FROM pago
);
```

**13. Devuelve un listado que muestre solamente los clientes que si han realizado algun pago. (Usando IN/NOT IN)**

```sql
SELECT *
FROM cliente
WHERE codigo_cliente IN (
  SELECT DISTINCT codigo_cliente
  FROM pago
);
```

**14. Devuelve un listado de los productos que nunca han aparecido en un pedido. (Usando IN/NOT IN)**

```sql
SELECT *
FROM producto
WHERE codigo_producto NOT IN (
  SELECT DISTINCT codigo_producto
  FROM detalle_pedido
);
```

**15. Devuelve el nombre, apellidos, puesto y telefono de la oficina de aquellos empleados que no sean representante de ventas de ningun cliente. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT e.nombre, e.apellido1, e.apellido2, e.puesto, o.telefono
FROM empleado e
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
WHERE NOT EXISTS (
  SELECT 1
  FROM cliente c
  WHERE c.codigo_empleado_rep_ventas = e.codigo_empleado
);
```

**16. Devuelve las oficinas donde no trabajan ninguno de los empleados que hayan sido los representantes de ventas de algun cliente que haya realizado la compra de algun producto de la gama Frutales. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT o.*
FROM oficina o
WHERE NOT EXISTS (
  SELECT 1
  FROM empleado e
  INNER JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
  INNER JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
  INNER JOIN detalle_pedido dp ON p.codigo_pedido = dp.codigo_pedido
  INNER JOIN producto pr ON dp.codigo_producto = pr.codigo_producto
  WHERE pr.gama = 'Frutales'
  AND e.codigo_oficina = o.codigo_oficina
);
```

**17. Devuelve un listado con los clientes que han realizado algun pedido pero no han realizado ningun pago. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT c.*
FROM cliente c
WHERE EXISTS (
  SELECT 1
  FROM pedido p
  WHERE p.codigo_cliente = c.codigo_cliente
)
AND NOT EXISTS (
  SELECT 1
  FROM pago pa
  WHERE pa.codigo_cliente = c.codigo_cliente
);
```

**18. Devuelve un listado que muestre solamente los clientes que no han realizado ningun pago. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT c.*
FROM cliente c
WHERE NOT EXISTS (
  SELECT 1
  FROM pago p
  WHERE p.codigo_cliente = c.codigo_cliente
);
```

**19. Devuelve un listado que muestre solamente los clientes que si han realizado algun pago. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT c.*
FROM cliente c
WHERE EXISTS (
  SELECT 1
  FROM pago p
  WHERE p.codigo_cliente = c.codigo_cliente
);
```

**20. Devuelve un listado de los productos que nunca han aparecido en un pedido. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT p.*
FROM producto p
WHERE NOT EXISTS (
  SELECT 1
  FROM detalle_pedido dp
  WHERE dp.codigo_producto = p.codigo_producto
);
```

**21. Devuelve un listado de los productos que han aparecido en un pedido alguna vez. (Usando EXISTS/NOT EXISTS)**

```sql
SELECT p.*
FROM producto p
WHERE EXISTS (
  SELECT 1
  FROM detalle_pedido dp
  WHERE dp.codigo_producto = p.codigo_producto
);
```

---

### 1.4.9 Consultas variadas

**1. Devuelve el listado de clientes indicando el nombre del cliente y cuantos pedidos ha realizado. Tenga en cuenta que pueden existir clientes que no han realizado ningun pedido.**

```sql
SELECT c.nombre_cliente, COUNT(p.codigo_pedido) AS total_pedidos
FROM cliente c
LEFT JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
GROUP BY c.codigo_cliente, c.nombre_cliente;
```

**2. Devuelve un listado con los nombres de los clientes y el total pagado por cada uno de ellos. Tenga en cuenta que pueden existir clientes que no han realizado ningun pago.**

```sql
SELECT c.nombre_cliente, IFNULL(SUM(p.total), 0) AS total_pagado
FROM cliente c
LEFT JOIN pago p ON c.codigo_cliente = p.codigo_cliente
GROUP BY c.codigo_cliente, c.nombre_cliente;
```

**3. Devuelve el nombre de los clientes que hayan hecho pedidos en 2008 ordenados alfabeticamente de menor a mayor.**

```sql
SELECT DISTINCT c.nombre_cliente
FROM cliente c
INNER JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
WHERE YEAR(p.fecha_pedido) = 2008
ORDER BY c.nombre_cliente ASC;
```

**4. Devuelve el nombre del cliente, el nombre y primer apellido de su representante de ventas y el numero de telefono de la oficina del representante de ventas, de aquellos clientes que no hayan realizado ningun pago.**

```sql
SELECT c.nombre_cliente, e.nombre, e.apellido1, o.telefono
FROM cliente c
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
LEFT JOIN pago p ON c.codigo_cliente = p.codigo_cliente
WHERE p.codigo_cliente IS NULL;
```

**5. Devuelve el listado de clientes donde aparezca el nombre del cliente, el nombre y primer apellido de su representante de ventas y la ciudad donde esta su oficina.**

```sql
SELECT c.nombre_cliente, e.nombre, e.apellido1, o.ciudad
FROM cliente c
INNER JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina;
```

**6. Devuelve el nombre, apellidos, puesto y telefono de la oficina de aquellos empleados que no sean representante de ventas de ningun cliente.**

```sql
SELECT e.nombre, e.apellido1, e.apellido2, e.puesto, o.telefono
FROM empleado e
INNER JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
WHERE c.codigo_cliente IS NULL;
```

**7. Devuelve un listado indicando todas las ciudades donde hay oficinas y el numero de empleados que tiene.**

```sql
SELECT o.ciudad, COUNT(e.codigo_empleado) AS total_empleados
FROM oficina o
LEFT JOIN empleado e ON o.codigo_oficina = e.codigo_oficina
GROUP BY o.codigo_oficina, o.ciudad;
```

---

## 1.5 Universidad

### Esquema de la base de datos

```sql
CREATE TABLE departamento (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL
);

CREATE TABLE persona (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nif VARCHAR(9) UNIQUE,
    nombre VARCHAR(25) NOT NULL,
    apellido1 VARCHAR(50) NOT NULL,
    apellido2 VARCHAR(50),
    ciudad VARCHAR(25) NOT NULL,
    direccion VARCHAR(50) NOT NULL,
    telefono VARCHAR(9),
    fecha_nacimiento DATE NOT NULL,
    sexo ENUM('H', 'M') NOT NULL,
    tipo ENUM('profesor', 'alumno') NOT NULL
);

CREATE TABLE profesor (
    id_profesor INT UNSIGNED PRIMARY KEY,
    id_departamento INT UNSIGNED NOT NULL,
    FOREIGN KEY (id_profesor) REFERENCES persona(id),
    FOREIGN KEY (id_departamento) REFERENCES departamento(id)
);

CREATE TABLE grado (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE asignatura (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    creditos FLOAT UNSIGNED NOT NULL,
    tipo ENUM('básica', 'obligatoria', 'optativa') NOT NULL,
    curso TINYINT UNSIGNED NOT NULL,
    cuatrimestre TINYINT UNSIGNED NOT NULL,
    id_profesor INT UNSIGNED,
    id_grado INT UNSIGNED NOT NULL,
    FOREIGN KEY(id_profesor) REFERENCES profesor(id_profesor),
    FOREIGN KEY(id_grado) REFERENCES grado(id)
);

CREATE TABLE curso_escolar (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    anyo_inicio YEAR NOT NULL,
    anyo_fin YEAR NOT NULL
);

CREATE TABLE alumno_se_matricula_asignatura (
    id_alumno INT UNSIGNED NOT NULL,
    id_asignatura INT UNSIGNED NOT NULL,
    id_curso_escolar INT UNSIGNED NOT NULL,
    PRIMARY KEY (id_alumno, id_asignatura, id_curso_escolar),
    FOREIGN KEY (id_alumno) REFERENCES persona(id),
    FOREIGN KEY (id_asignatura) REFERENCES asignatura(id),
    FOREIGN KEY (id_curso_escolar) REFERENCES curso_escolar(id)
);
```

**Notas importantes sobre el esquema:**

- La tabla `persona` contiene tanto alumnos (`tipo = 'alumno'`) como profesores (`tipo = 'profesor'`).
- Los profesores tienen un registro en `persona` y otro en `profesor`.
- Los alumnos se identifican por `tipo = 'alumno'` en la tabla `persona`.
- La tabla `profesor` se vincula con `persona` mediante `id_profesor = persona.id`.
- El grado con `id = 4` corresponde a "Grado en Ingeniería Informática (Plan 2015)".

---

### 1.5.4 Consultas sobre una tabla

**1. Devuelve un listado con el primer apellido, segundo apellido y el nombre de todos los alumnos. El listado deberá estar ordenado alfabéticamente de menor a mayor por el primer apellido, segundo apellido y nombre.**

```sql
SELECT apellido1, apellido2, nombre
FROM persona
WHERE tipo = 'alumno'
ORDER BY apellido1 ASC, apellido2 ASC, nombre ASC;
```

**2. Averigua el nombre y los dos apellidos de los alumnos que no han dado de alta su número de teléfono en la base de datos.**

```sql
SELECT nombre, apellido1, apellido2
FROM persona
WHERE tipo = 'alumno' AND telefono IS NULL;
```

**3. Devuelve el listado de los alumnos que nacieron en `1999`.**

```sql
SELECT *
FROM persona
WHERE tipo = 'alumno' AND YEAR(fecha_nacimiento) = 1999;
```

**4. Devuelve el listado de profesores que no han dado de alta su número de teléfono en la base de datos y además su nif termina en `K`.**

```sql
SELECT *
FROM persona
WHERE tipo = 'profesor' AND telefono IS NULL AND nif LIKE '%K';
```

**5. Devuelve el listado de las asignaturas que se imparten en el primer cuatrimestre, en el tercer curso del grado que tiene el identificador `7`.**

```sql
SELECT *
FROM asignatura
WHERE cuatrimestre = 1 AND curso = 3 AND id_grado = 7;
```

---

### 1.5.5 Consultas multitabla - Composición interna

**1. Devuelve un listado con los datos de todas las alumnas que se han matriculado alguna vez en el `Grado en Ingeniería Informática (Plan 2015)`.**

```sql
SELECT DISTINCT p.*
FROM persona p
INNER JOIN alumno_se_matricula_asignatura asma ON p.id = asma.id_alumno
INNER JOIN asignatura a ON asma.id_asignatura = a.id
INNER JOIN grado g ON a.id_grado = g.id
WHERE p.tipo = 'alumno' AND p.sexo = 'M'
  AND g.nombre = 'Grado en Ingeniería Informática (Plan 2015)';
```

**2. Devuelve un listado con todas las asignaturas ofertadas en el `Grado en Ingeniería Informática (Plan 2015)`.**

```sql
SELECT a.*
FROM asignatura a
INNER JOIN grado g ON a.id_grado = g.id
WHERE g.nombre = 'Grado en Ingeniería Informática (Plan 2015)';
```

**3. Devuelve un listado de los profesores junto con el nombre del departamento al que están vinculados. El listado debe devolver cuatro columnas, primer apellido, segundo apellido, nombre y nombre del departamento. El resultado estará ordenado alfabéticamente de menor a mayor por los apellidos y el nombre.**

```sql
SELECT p.apellido1, p.apellido2, p.nombre, d.nombre AS nombre_departamento
FROM persona p
INNER JOIN profesor pr ON p.id = pr.id_profesor
INNER JOIN departamento d ON pr.id_departamento = d.id
ORDER BY p.apellido1 ASC, p.apellido2 ASC, p.nombre ASC;
```

**4. Devuelve un listado con el nombre de las asignaturas, año de inicio y año de fin del curso escolar del alumno con nif `26902806M`.**

```sql
SELECT a.nombre, ce.anyo_inicio, ce.anyo_fin
FROM alumno_se_matricula_asignatura asma
INNER JOIN persona p ON asma.id_alumno = p.id
INNER JOIN asignatura a ON asma.id_asignatura = a.id
INNER JOIN curso_escolar ce ON asma.id_curso_escolar = ce.id
WHERE p.nif = '26902806M';
```

**5. Devuelve un listado con el nombre de todos los departamentos que tienen profesores que imparten alguna asignatura en el `Grado en Ingeniería Informática (Plan 2015)`.**

```sql
SELECT DISTINCT d.nombre
FROM departamento d
INNER JOIN profesor pr ON d.id = pr.id_departamento
INNER JOIN asignatura a ON pr.id_profesor = a.id_profesor
INNER JOIN grado g ON a.id_grado = g.id
WHERE g.nombre = 'Grado en Ingeniería Informática (Plan 2015)';
```

**6. Devuelve un listado con todos los alumnos que se han matriculado en alguna asignatura durante el curso escolar 2018/2019.**

```sql
SELECT DISTINCT p.*
FROM persona p
INNER JOIN alumno_se_matricula_asignatura asma ON p.id = asma.id_alumno
INNER JOIN curso_escolar ce ON asma.id_curso_escolar = ce.id
WHERE ce.anyo_inicio = 2018 AND ce.anyo_fin = 2019;
```

---

### 1.5.6 Consultas multitabla - Composición externa

**1. Devuelve un listado con los nombres de todos los profesores y los departamentos que tienen vinculados. El listado también debe mostrar aquellos profesores que no tienen ningún departamento asociado. El listado debe devolver cuatro columnas, nombre del departamento, primer apellido, segundo apellido y nombre del profesor. El resultado estará ordenado alfabéticamente de menor a mayor por el nombre del departamento, apellidos y el nombre.**

```sql
SELECT d.nombre AS nombre_departamento, p.apellido1, p.apellido2, p.nombre
FROM persona p
INNER JOIN profesor pr ON p.id = pr.id_profesor
LEFT JOIN departamento d ON pr.id_departamento = d.id
ORDER BY d.nombre ASC, p.apellido1 ASC, p.apellido2 ASC, p.nombre ASC;
```

**2. Devuelve un listado con los profesores que no están asociados a un departamento.**

```sql
SELECT p.*
FROM persona p
LEFT JOIN profesor pr ON p.id = pr.id_profesor
WHERE p.tipo = 'profesor' AND pr.id_profesor IS NULL;
```

**3. Devuelve un listado con los departamentos que no tienen profesores asociados.**

```sql
SELECT d.*
FROM departamento d
LEFT JOIN profesor pr ON d.id = pr.id_departamento
WHERE pr.id_profesor IS NULL;
```

**4. Devuelve un listado con los profesores que no imparten ninguna asignatura.**

```sql
SELECT p.*
FROM persona p
INNER JOIN profesor pr ON p.id = pr.id_profesor
LEFT JOIN asignatura a ON pr.id_profesor = a.id_profesor
WHERE a.id IS NULL;
```

**5. Devuelve un listado con las asignaturas que no tienen un profesor asignado.**

```sql
SELECT a.*
FROM asignatura a
WHERE a.id_profesor IS NULL;
```

**6. Devuelve un listado con todos los departamentos que tienen alguna asignatura que no se haya impartido en ningún curso escolar. El resultado debe mostrar el nombre del departamento y el nombre de la asignatura que no se haya impartido nunca.**

```sql
SELECT DISTINCT d.nombre AS nombre_departamento, a.nombre AS nombre_asignatura
FROM departamento d
INNER JOIN profesor pr ON d.id = pr.id_departamento
INNER JOIN asignatura a ON pr.id_profesor = a.id_profesor
LEFT JOIN alumno_se_matricula_asignatura asma ON a.id = asma.id_asignatura
WHERE asma.id_asignatura IS NULL;
```

---

### 1.5.7 Consultas resumen

**1. Devuelve el número total de alumnas que hay.**

```sql
SELECT COUNT(*) AS total_alumnas
FROM persona
WHERE tipo = 'alumno' AND sexo = 'M';
```

**2. Calcula cuántos alumnos nacieron en `1999`.**

```sql
SELECT COUNT(*) AS total_alumnos_1999
FROM persona
WHERE tipo = 'alumno' AND YEAR(fecha_nacimiento) = 1999;
```

**3. Calcula cuántos profesores hay en cada departamento. El resultado sólo debe mostrar dos columnas, una con el nombre del departamento y otra con el número de profesores que hay en ese departamento. El resultado sólo debe incluir los departamentos que tienen profesores asociados y deberá estar ordenado de mayor a menor por el número de profesores.**

```sql
SELECT d.nombre, COUNT(*) AS numero_profesores
FROM departamento d
INNER JOIN profesor pr ON d.id = pr.id_departamento
GROUP BY d.id, d.nombre
ORDER BY numero_profesores DESC;
```

**4. Devuelve un listado con todos los departamentos y el número de profesores que hay en cada uno de ellos. Tenga en cuenta que pueden existir departamentos que no tienen profesores asociados. Estos departamentos también tienen que aparecer en el listado.**

```sql
SELECT d.nombre, COUNT(pr.id_profesor) AS numero_profesores
FROM departamento d
LEFT JOIN profesor pr ON d.id = pr.id_departamento
GROUP BY d.id, d.nombre;
```

**5. Devuelve un listado con el nombre de todos los grados existentes en la base de datos y el número de asignaturas que tiene cada uno. Tenga en cuenta que pueden existir grados que no tienen asignaturas asociadas. Estos grados también tienen que aparecer en el listado. El resultado deberá estar ordenado de mayor a menor por el número de asignaturas.**

```sql
SELECT g.nombre, COUNT(a.id) AS numero_asignaturas
FROM grado g
LEFT JOIN asignatura a ON g.id = a.id_grado
GROUP BY g.id, g.nombre
ORDER BY numero_asignaturas DESC;
```

**6. Devuelve un listado con el nombre de todos los grados existentes en la base de datos y el número de asignaturas que tiene cada uno, de los grados que tengan más de `40` asignaturas asociadas.**

```sql
SELECT g.nombre, COUNT(a.id) AS numero_asignaturas
FROM grado g
INNER JOIN asignatura a ON g.id = a.id_grado
GROUP BY g.id, g.nombre
HAVING COUNT(a.id) > 40;
```

**7. Devuelve un listado que muestre el nombre de los grados y la suma del número total de créditos que hay para cada tipo de asignatura. El resultado debe tener tres columnas: nombre del grado, tipo de asignatura y la suma de los créditos de todas las asignaturas que hay de ese tipo. Ordene el resultado de mayor a menor por el número total de créditos.**

```sql
SELECT g.nombre, a.tipo, SUM(a.creditos) AS total_creditos
FROM grado g
INNER JOIN asignatura a ON g.id = a.id_grado
GROUP BY g.nombre, a.tipo
ORDER BY total_creditos DESC;
```

**8. Devuelve un listado que muestre cuántos alumnos se han matriculado de alguna asignatura en cada uno de los cursos escolares. El resultado deberá mostrar dos columnas, una columna con el año de inicio del curso escolar y otra con el número de alumnos matriculados.**

```sql
SELECT ce.anyo_inicio, COUNT(DISTINCT asma.id_alumno) AS numero_alumnos
FROM curso_escolar ce
INNER JOIN alumno_se_matricula_asignatura asma ON ce.id = asma.id_curso_escolar
GROUP BY ce.anyo_inicio;
```

**9. Devuelve un listado con el número de asignaturas que imparte cada profesor. El listado debe tener en cuenta aquellos profesores que no imparten ninguna asignatura. El resultado mostrará cinco columnas: id, nombre, primer apellido, segundo apellido y número de asignaturas. El resultado estará ordenado de mayor a menor por el número de asignaturas.**

```sql
SELECT p.id, p.nombre, p.apellido1, p.apellido2, COUNT(a.id) AS numero_asignaturas
FROM persona p
INNER JOIN profesor pr ON p.id = pr.id_profesor
LEFT JOIN asignatura a ON pr.id_profesor = a.id_profesor
GROUP BY p.id, p.nombre, p.apellido1, p.apellido2
ORDER BY numero_asignaturas DESC;
```

---

### 1.5.8 Subconsultas

**1. Devuelve todos los datos del alumno más joven.**

```sql
SELECT *
FROM persona
WHERE tipo = 'alumno'
  AND fecha_nacimiento = (
    SELECT MAX(fecha_nacimiento)
    FROM persona
    WHERE tipo = 'alumno'
  );
```

**2. Devuelve un listado con los profesores que no están asociados a un departamento.**

```sql
SELECT *
FROM persona
WHERE tipo = 'profesor'
  AND id NOT IN (
    SELECT id_profesor
    FROM profesor
  );
```

**3. Devuelve un listado con los departamentos que no tienen profesores asociados.**

```sql
SELECT *
FROM departamento
WHERE id NOT IN (
    SELECT id_departamento
    FROM profesor
);
```

**4. Devuelve un listado con los profesores que tienen un departamento asociado y que no imparten ninguna asignatura.**

```sql
SELECT p.*
FROM persona p
WHERE p.tipo = 'profesor'
  AND p.id IN (
    SELECT pr.id_profesor
    FROM profesor pr
  )
  AND p.id NOT IN (
    SELECT a.id_profesor
    FROM asignatura a
    WHERE a.id_profesor IS NOT NULL
  );
```

**5. Devuelve un listado con las asignaturas que no tienen un profesor asignado.**

```sql
SELECT *
FROM asignatura
WHERE id_profesor IS NULL;
```

**6. Devuelve un listado con todos los departamentos que no han impartido asignaturas en ningún curso escolar.**

```sql
SELECT *
FROM departamento
WHERE id NOT IN (
    SELECT DISTINCT pr.id_departamento
    FROM profesor pr
    INNER JOIN asignatura a ON pr.id_profesor = a.id_profesor
    INNER JOIN alumno_se_matricula_asignatura asma ON a.id = asma.id_asignatura
);
```

---

> **Fin de los ejercicios.** ¡Buena suerte con el estudio de SQL!
