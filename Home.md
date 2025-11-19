# APRENDE DE SQL CON MySQL

## Módulo 1: Introducción a las Bases de Datos y MySQL

**Objetivo**: Comprender qué es SQL y cómo funciona MySQL.

**Temas**:

1. Qué es una base de datos relacional
2. Qué es MySQL y su arquitectura
3. Tipos de lenguaje SQL:

    - DDL: Data Definition Language
    - DML: Data Manipulation Language
    - DQL: Data Query Language
    - DCL: Data Control Language
    - TCL: Transaction Control Language

4. Instalación de MySQL y uso de herramientas:
    - MySQL Shell / MySQL Workbench / terminal

5. Comandos básicos:

    - `SHOW DATABASES`;
    - `CREATE DATABASE mi_bd`;
    - `USE mi_bd`;
    - `SHOW TABLES`;

**Ejercicio**: Crear tu primera base de datos y tabla.

## Módulo 2: Consultas básicas con SELECT

**Objetivo**: Aprender a consultar y filtrar datos.

**Temas**:

1. Sintaxis básica de `SELECT`
2. Alias con `AS`
3. Filtrar datos con `WHERE`
4. Operadores lógicos y de comparación (`=`, `<>`, `>`, `<`, `LIKE`, `BETWEEN`, `IN`)
5. Ordenar resultados con `ORDER BY`
6. Limitar resultados con `LIMIT`

**Ejercicio**: Consultar una tabla de empleados y filtrar por salario o departamento.

## Módulo 3: Manipulación de datos

**Objetivo**: Modificar datos dentro de las tablas.

**Temas**:

Insertar registros (INSERT INTO)

Actualizar registros (UPDATE ... SET ... WHERE)

Eliminar registros (DELETE FROM ... WHERE)

Evitar errores comunes (WHERE obligatorio en DELETE o UPDATE)

Ejercicio: Insertar empleados nuevos, cambiar salarios y eliminar registros antiguos.

## Módulo 4: Creación y estructura de tablas

**Objetivo**: Comprender cómo se define y organiza la estructura de una base de datos.

**Temas**:

Tipos de datos en MySQL (INT, DECIMAL, VARCHAR, DATE, BOOLEAN, etc.)

Creación de tablas (CREATE TABLE)

Claves primarias (PRIMARY KEY)

Relaciones entre tablas (FOREIGN KEY y REFERENCES)

Modificar tablas (ALTER TABLE)

Eliminar tablas (DROP TABLE)

**Ejercicio**: Crear un modelo de base de datos para ventas con tablas de clientes, productos y pedidos.

## Módulo 5: Consultas intermedias y relaciones

**Objetivo**: Aprender a combinar y resumir información de varias tablas.

**Temas**:

Tipos de JOIN en MySQL:

INNER JOIN

LEFT JOIN

RIGHT JOIN

Combinación de consultas con UNION

Agrupaciones con GROUP BY

Filtros sobre agregados con HAVING

Funciones de agregación (COUNT, SUM, AVG, MIN, MAX)

**Ejercicio**: Crear reportes de ventas por cliente y totales por mes.

## Módulo 6: Funciones y expresiones

**Objetivo**: Aprender a procesar datos en las consultas.

**Temas**:

Funciones de texto (CONCAT, UPPER, LOWER, SUBSTRING, REPLACE)

Funciones numéricas (ROUND, CEIL, FLOOR, MOD)

Funciones de fecha (NOW, CURDATE, DATEDIFF, YEAR, MONTH, DAY)

Funciones condicionales (IF, CASE, IFNULL, COALESCE)

Alias de columnas y cálculos personalizados

**Ejercicio**: Crear una vista que muestre clientes con su edad y el número de días desde su última compra.

## Módulo 7: Vistas, índices y rendimiento

**Objetivo**: Mejorar la organización y velocidad de consultas.

**Temas**:

Qué son las vistas (CREATE VIEW, ALTER VIEW, DROP VIEW)

Creación de índices (CREATE INDEX, UNIQUE INDEX)

Eliminación de índices (DROP INDEX)

Análisis de rendimiento (EXPLAIN, ANALYZE)

Introducción a la normalización y formas normales

**Ejercicio**: Crear índices sobre campos consultados frecuentemente y medir mejoras.

## Módulo 8: Control, seguridad y transacciones

**Objetivo**: Aprender a manejar usuarios, permisos y consistencia de datos.

**Temas**:

Creación y gestión de usuarios (CREATE USER, DROP USER)

Asignación de permisos (GRANT, REVOKE, SHOW GRANTS)

Transacciones (START TRANSACTION, COMMIT, ROLLBACK)

Aislamiento de transacciones (SET TRANSACTION ISOLATION LEVEL)

Manejo de errores y bloqueos

**Ejercicio**: Simular una transacción de compra con BEGIN, COMMIT y ROLLBACK.

## Módulo 9: SQL avanzado en MySQL

**Objetivo**: Dominar funciones y estructuras complejas.

**Temas**:

CTE (WITH — Common Table Expressions)

Subconsultas correlacionadas

Funciones de ventana (ROW_NUMBER, RANK, LAG, LEAD)

Procedimientos almacenados (CREATE PROCEDURE, CALL)

Triggers (CREATE TRIGGER para automatizar acciones)

Eventos programados (CREATE EVENT, SCHEDULE)

**Ejercicio**: Crear un procedimiento que actualice automáticamente el stock de productos y un trigger que registre los cambios.

## Módulo 10: Proyecto Final — Sistema de gestión de ventas

**Objetivo**: Aplicar todos los conocimientos adquiridos en un entorno real.

Estructura sugerida:

Tablas: clientes, productos, pedidos, detalles_pedido, empleados

Relaciones entre ellas mediante claves foráneas

Consultas avanzadas con JOIN, CTE y GROUP BY

Vistas para reportes de ventas

Procedimientos para registrar nuevos pedidos

Triggers para actualizar inventarios

Usuarios con permisos específicos (administrador, vendedor)

Extras opcionales:

Conexión desde Node.js o Python

Exportar reportes en CSV o JSON
