### 99

using this url to confirm [https://dev-app.viviclinic.com/admin/dashboard](https://dev-app.viviclinic.com/admin/dashboard)

adding log to HealthcareApiAdapterImpl#248 find one for what patient id is .

using patient id collect in previous step see if it’s possible do batch query.

change impl.

```JavaScript
5c48400d-fb3e-4ab1-bb84-853944854cf4
e6c619f9-d8b7-43f6-a7dc-10c145807c10
072e09dd-3b95-40e6-98ee-3b1dcf816e5c
```

### 76

[https://cloud.google.com/healthcare-api/docs/how-tos/fhir-export-bigquery](https://cloud.google.com/healthcare-api/docs/how-tos/fhir-export-bigquery)

### 61 find org id from device id

select * from device_organization_assignment where device_id in (select id from device where name ='VIVI-b08F6A2');

  

## 100

custome JobBuilderFactory class like ViviJobBuilderFactory. and give custom jobRepository. hint: spring.datasource is all properties @EnableScheduling required to persist job.

spring:  
datasource:  

## 87

table

Table "public.supporter_firebase_link"  
Column | Type | Collation | Nullable | Default  
--------------------+-----------------------------+-----------+----------+-----------------------------------------------------  
id | bigint | | not null | nextval('supporter_firebase_link_id_seq'::regclass)  
ha_supporter_id | uuid | | not null |  
fb_user_uid | character varying | | not null |  
creation_timestamp | timestamp without time zone | | not null |  
active_state | character varying | | not null |  

  

**fb_user_uid =** firebase id.

**ha_supporter_id =** internal ha id.

  

## 139

  

  

# hrv

algorithm reading data from tbl_vital_readings,

toron_publish →

ps_vital_data →