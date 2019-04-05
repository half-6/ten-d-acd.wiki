You have two way to run TSQL under docker environment
1. run following command on terminal, then enter SQL script manually    
docker exec -i -t tend_postgres psql -d tend -U postgres  
2. run batch script 
  * create a update.sql with TSQL need to batch,i.e /mnt/tend/update.sql 
  * run following command   
docker cp /mnt/tend/update.sql tend_postgres:/update.sql  
docker exec -t tend_postgres psql -U postgres -d tend -f /update.sql  
