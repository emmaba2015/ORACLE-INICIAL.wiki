**ORATAB ¿Qué es y para qué se utiliza?**
El "Oratab" es un archivo creado por Oracle en el directorio /etc o /var/opt/oracle, dependiendo de distribución de Unix o Linux que se tenga.

El archivo Oratab puede contener comentarios que comienzan con el signo (#) en la primera columna, y líneas que describen registros en el siguiente formato:

**database_sid:oracle_home_dir:Y|N **

- Database_sid es el sistema de identificación (SID) de instancias de Oracle en el servidor.
- Oracle_home_dir es el directorio ORACLE_HOME asociados con este caso. 
- El S | N banderas indican si la instancia de la bd debe comenzar automáticamente en el momento de arranque (S = sí, N = no).
Con el comando cat de linux podemos ver el contenido del archivo oratab.

Además de actuar como un registro de bases de datos y versiones de software que se instalan en el servidor, oratab también se utiliza para los siguientes fines:
Los scripts Oracle "dbstart" y "dbshut" utilizan este archivo para determinar en qué casos se deben arrancar o parar (Usando el tercer campo, Y o N).
El oraenv es una utilidad que utiliza oratab para establecer las variables de entorno correctas.
También se puede escribir secuencias de comandos shell de Unix para pasar por varias instancias utilizando la información en el archivo oratab.
