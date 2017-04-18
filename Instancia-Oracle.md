Datos de la instancia Oracle
En una base de datos Oracle podemos encontrar vistas para casi todo lo que podamos imaginar. El estado de la instancia no puede ser una excepción.

Para obtener el estado (demás de otros datos como la versión o su nombre) podemos usar la vista v$instance:

SQL> select * from v$instance;

INSTANCE_NUMBER INSTANCE_NAME
--------------- ----------------
hostname
----------------------------------------------------------------
VERSION 	  STARTUP_ STATUS	PAR    THREAD# ARCHIVE LOG_SWITCH_WAIT
----------------- -------- ------------ --- ---------- ------- ---------------
LOGINS	   SHU DATABASE_STATUS	 INSTANCE_ROLE	    ACTIVE_ST BLO
---------- --- ----------------- ------------------ --------- ---
	      1 kalgon
granit.systemadmin.es
10.2.0.1.0	  08/03/11 OPEN 	NO	     1 STOPPED
ALLOWED    NO  ACTIVE		 PRIMARY_INSTANCE   NORMAL    NO


Sus campos más destacados son:

INSTANCE_NAME: Nombre de la instancia
HOST_NAME: Nombre del host donde se encuentra
STARTUP_TIME: Fecha en que la instancia se arrancó por última vez
STATUS: Estado de la instancia (STARTED, MOUNTED, OPEN o OPEN MIGRATE)
SHUTDOWN_PENDING: Si se esta apagando
DATABASE_STATUS: Estado de la base de datos
LOGINS: Podemos ver ALLOWED o RESTRICTED si esta en modo restringido por mantenimiento