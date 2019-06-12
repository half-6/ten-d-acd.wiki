* download following files from https://github.com/cyokin/ten-d-acd/tree/master/docker
  * db.sql 
  * docker-compose.yml 
  * install-docker-ubuntu.sh
* copy files under **tend** folder
* go to admin
  * register your hospital 
  * get your **hospital id** 
  * download hospital.cert and copy it into **tend/static** folder
* modify db.sql with new hospital id, name.   
  `INSERT INTO public.hospital(hospital_id,hospital_name,hospital_chinese_name) values ('<new hospital ID>','Renji Hospital','仁济医院');`     
* run following command under **tend** folder
  * sh install-docker-ubuntu.sh //optional, skip if already installed
  * docker-compose up -d //start app, it may take 5 mins to start 
  * docker-compose logs --follow --tail 10 web //check the status of the job
  * docker-compose down  //stop app 
