We have version **0.0.6**, and we want to update to version **0.0.5**. here are steps.
* Terminate the APP.
* copy "com.tend.acd.backend-**0.0.5**-SNAPSHOT.jar" from backup folder to root.
* copy "com.tend.acd.backend-**0.0.6**-SNAPSHOT.jar" to backup folder 
* run following DB script for rollback DB scripts in PGAdmin, make sure run script under **postgres** admin database, not under **tend** database 

`SELECT pg_terminate_backend (pid) FROM pg_stat_activity WHERE datname = 'tend';`

`ALTER DATABASE tend RENAME TO tend006;`

`CREATE DATABASE tend  WITH TEMPLATE tend005;`

* start and run the APP
