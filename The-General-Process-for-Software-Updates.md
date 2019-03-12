We have version **0.0.5**, and we want to update to version **0.0.6**. here are steps.
* Terminate the APP.
* Download latest version from server, in this case, it is "com.tend.acd.backend-**0.0.6**-SNAPSHOT.jar", and copy to specific folder.

* Backup old JAR file, each release will have unique JAR file to identity the version of the app. 
  Copy "com.tend.acd.backend-**0.0.5**-SNAPSHOT.jar" to backup folder

* Clone DB if have any DB changes by run below SQL script. make sure the DB name has same version number of the app. 

  `CREATE DATABASE tend005  WITH TEMPLATE tend;`

  After run above SQL script, you will see there are new database **tend005** has been created in PGAdmin 

* follow the steps from wiki if have DB changes, in this case, you should be able to find wiki "0.0.5 to 0.0.6"

* run app by using latest version of JAR, in this case it is "com.tend.acd.backend-**0.0.6**-SNAPSHOT.jar", and verify the version on the about page. make sure it is "0.0.6"

  




