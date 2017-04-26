  Primero se define el data pump directory y luego se le da permiso a un determinado usuario:
  
CREATE OR REPLACE DIRECTORY test_dir AS '/u01/app/oracle/oradata/';
GRANT READ, WRITE ON DIRECTORY test_dir TO scott;
  
  Tablas Exports/Imports

expdp scott/tiger@db10g tables=EMP,DEPT directory=TEST_DIR dumpfile=EMP_DEPT.dmp logfile=expdpEMP_DEPT.log

impdp scott/tiger@db10g tables=EMP,DEPT directory=TEST_DIR dumpfile=EMP_DEPT.dmp logfile=impdpEMP_DEPT.log
  
  Los logs corresponden a expdpEMP_DEPT.log and impdpEMP_DEPT.log.

  El parametro TABLE_EXISTS_ACTION=APPEND permite importar datos en tablas existentes.

  Schemas Exports/Imports

expdp scott/tiger@db10g schemas=SCOTT directory=TEST_DIR dumpfile=SCOTT.dmp logfile=expdpSCOTT.log

impdp scott/tiger@db10g schemas=SCOTT directory=TEST_DIR dumpfile=SCOTT.dmp logfile=impdpSCOTT.log

  Database Exports/Imports

  El parámetro FULL indica que se requiere una exportación completa de la base de datos
expdp system/password@db10g full=Y directory=TEST_DIR dumpfile=DB10G.dmp logfile=expdpDB10G.log

impdp system/password@db10g full=Y directory=TEST_DIR dumpfile=DB10G.dmp logfile=impdpDB10G.log

  INCLUDE - EXCLUDE

  Los parámetros INCLUDE y EXCLUDE se pueden utilizar para limitar la exportación / importación a objetos específicos. Cuando se utiliza 
  el parámetro INCLUDE, sólo los objetos especificados por él se incluirán en la exportación / importación. Cuando se utiliza el parámetro 
  EXCLUDE, todos los objetos excepto los especificados por él se incluirán en la exportación / importación. Los dos parámetros son mutuamente
  exclusivos, por lo tanto, utilice el parámetro que requiere las entradas mínimas para darle el resultado que necesita. 
  La sintaxis básica para ambos parámetros es la misma.
  
INCLUDE=object_type[:name_clause] [, ...]
EXCLUDE=object_type[:name_clause] [, ...]

expdp scott/tiger@db10g schemas=SCOTT include=TABLE:"IN ('EMP', 'DEPT')" directory=TEST_DIR dumpfile=SCOTT.dmp logfile=expdpSCOTT.log

expdp scott/tiger@db10g schemas=SCOTT exclude=TABLE:"= 'BONUS'" directory=TEST_DIR dumpfile=SCOTT.dmp logfile=expdpSCOTT.log

  Si el parámetro se utiliza desde la línea de comandos, dependiendo de su sistema operativo, los caracteres especiales de la cláusula 
  pueden necesitar un scape, como sigue. Debido a esto, es más fácil utilizar un archivo de parámetros.

include=TABLE:\"IN (\'EMP\', \'DEPT\')\"

  Un solo import / export puede incluir múltiples referencias a los parámetros, por lo que para exportar tablas, vistas y 
  algunos paquetes podríamos usar cualquiera de los siguientes enfoques.

INCLUDE=TABLE,VIEW,PACKAGE:"LIKE '%API'"
o
INCLUDE=TABLE
INCLUDE=VIEW
INCLUDE=PACKAGE:"LIKE '%API'"

  Múltiples objetos se pueden orientar en una sola sentencia utilizando los operadores LIKE e IN.

EXCLUDE=SCHEMA:"LIKE 'SYS%'"

EXCLUDE=SCHEMA:"IN ('OUTLN','SYSTEM','SYSMAN','FLOWS_FILES','APEX_030200','APEX_PUBLIC_USER','ANONYMOUS')"

  Para visualizarlos podemos usar las siguientes vistas: DATABASE_EXPORT_OBJECTS, SCHEMA_EXPORT_OBJECTS y vistas TABLE_EXPORT_OBJECTS.

CONTENT - QUERY

  El parámetro CONTENT permite modificar el contenido de la exportación. El comando siguiente utiliza el valor del parámetro METADATA_ONLY 
  para exportar el contenido del esquema sin los datos

expdp system/password@db10g schemas=SCOTT directory=TEST_DIR dumpfile=scott_meta.dmp logfile=expdp.log content=METADATA_ONLY

  Para capturar los datos sin los metadatos use el valor del parámetro DATA_ONLY.
expdp system/password@db10g schemas=SCOTT directory=TEST_DIR dumpfile=scott_data.dmp logfile=expdp.log content=DATA_ONLY

  El parámetro QUERY le permite alterar las filas exportadas desde una o más tablas. El siguiente ejemplo realiza una exportación 
  completa de la base de datos, pero no incluye los datos de las tablas EMP y DEPT.
expdp system/password@db10g full=Y directory=TEST_DIR dumpfile=full.dmp logfile=expdp_full.log query=SCOTT.EMP,SCOTT.DEPT:'"WHERE ROWNUM = 0"'  
