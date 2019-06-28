* download following files from https://github.com/cyokin/ten-d-acd/tree/master/docker/tend
  * db.sql 
  * docker-compose.yml 
  * install-docker-ubuntu.sh
* copy files under **tend** folder
* go to admin (10dacd.com)
  * Go to "Hospital manage" page to add your hospital 
  * copy your **hospital id** to be used next
  * download hospital.cert and copy it into **tend/static** folder
* modify db.sql with new hospital id, name.   
  `INSERT INTO public.hospital(hospital_id,hospital_name,hospital_chinese_name) values ('<new hospital ID>','Renji Hospital','仁济医院');`   
* make sure 80 port are not used yet by other applications with open http://localhost/ from Chrome.  
* run following command under **tend** folder
  * sh install-docker-ubuntu.sh //optional, skip if already installed
  * sudo su  // login as admin
  * docker login //enter username and password, since tend docker private image 
  * docker-compose up -d //start app, it may take 5 mins to start 
* start app from http://localhost/

---------------  Below are reference only ------------------------------------
  * docker-compose logs --follow --tail 10 web //check the status of the job
  * docker-compose down  //stop app 