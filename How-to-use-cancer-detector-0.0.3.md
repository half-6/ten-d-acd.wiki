* Run below TSQL to enable Liver  
`
insert into public.cancer_type(cancer_type_id,cancer_type_name,cancer_type_short_name,cancer_type_chinese_name,status)
values (6,'Liver','LR','肝癌','active') ON CONFLICT ON CONSTRAINT cancer_type_pkey DO UPDATE SET status = 'active'
`
* Replace Image_Recognition.jar with new version (JAVA version)
* Install new MATLAB version R2019a (9.6) (JAVA version)  
   https://www.mathworks.com/products/compiler/matlab-runtime.html   

* Change version cyokin/tend:1.0.0 to cyokin/tend:1.0.1 (Docker version)