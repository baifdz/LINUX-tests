
See the resource usage of databases
~~~mysql
SELECT table_schema AS 'Base de Datos', COUNT(table_name) AS 'Total Tablas', SUM(table_rows) AS 'Registros (Aprox)', ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Peso (MB)' FROM information_schema.TABLES WHERE table_schema NOT IN ('information_schema', 'performance_schema', 'mysql') GROUP BY table_schema ORDER BY SUM(data_length + index_length) DESC;
~~~
