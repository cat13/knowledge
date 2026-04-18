  

# you can’t build quality if you are constantly manage crises.

[[Trouble shoot]]

  

knowledge transfer

vivihealth.atlassian.net/wiki

1. what’s the typical workflow.
    1. local testing or cloud testing only.
        1. clone local
        2. setup env
        3. postgres, reddis required
        4. hot fix and feature. prefix branch name go to dev automatically
        5. merge to master build will deploy to stage. new git release will trigger prod deployment. progress db. firebase. fhir stu3
        
    2. most used command or UI for daily works
    3. from modify code to code review→ dev, staging. release.
2. which repo is backend repo

[](https://www.notion.soundefined)

# credential

schedule_read bp28Ds$ajsp!

account_service_read jsA!pBvh36

othe: aqbp$36jK!

  

Longbranch -

meghanleblanc88@gmail.com

00Therapy!

  

Longbranch -

meghanleblanc88@gmail.com

00Therapy!

  

[S236835 investigation](https://www.notion.so/S236835-investigation-8811160cee6e4421942c47283963fcb5?pvs=21)

# Env setup

### add readonly role and user

```JavaScript
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to vivihealth-prod.
Use “gcloud config set project [PROJECT_ID]” to change to a different project.
shengjie_cao@cloudshell:~ (vivihealth-prod)$ gcloud sql connect us-central1-db --user=postgres --quiet
Allowlisting your IP for incoming connection for 5 minutes...done.     
Connecting to database with SQL user [postgres].Password:
psql (15.2 (Debian 15.2-1.pgdg110+1), server 11.16)
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.

postgres=> create role readaccess_only;
CREATE ROLE
postgres=> exit
shengjie_cao@cloudshell:~ (vivihealth-prod)$ gcloud sql connect us-central1-db --user=postgres --database=patient_telemetry_service_db --quiet
Allowlisting your IP for incoming connection for 5 minutes...done.     
Connecting to database with SQL user [postgres].Password:
psql (15.2 (Debian 15.2-1.pgdg110+1), server 11.16)
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.

patient_telemetry_service_db=> create role readaccess_only;
ERROR:  role "readaccess_only" already exists
patient_telemetry_service_db=> grant usage on schema public to readaccess_only;
GRANT
patient_telemetry_service_db=> create user patient_telemetry_read with password 'a9bp$36jK';
CREATE ROLE
patient_telemetry_service_db=> grant readonly_access to ^C
shengjie_cao@cloudshell:~ (vivihealth-prod)$ gcloud sql connect us-central1-db --user=postgres --database=patient_telemetry_service_db --quiet
Allowlisting your IP for incoming connection for 5 minutes...done.     
Connecting to database with SQL user [postgres].Password:
psql (15.2 (Debian 15.2-1.pgdg110+1), server 11.16)
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.

patient_telemetry_service_db=> grant readonly_access to patient_telemetry_read
patient_telemetry_service_db-> ;
ERROR:  role "readonly_access" does not exist
patient_telemetry_service_db=> grant readaccess_only to patient_telemetry_read                                                                                                                    
;
GRANT ROLE
patient_telemetry_service_db=> exit
shengjie_cao@cloudshell:~ (vivihealth-prod)$ gcloud sql connect us-central1-db --user=patient_telemetry_service_user --database=patient_telemetry_service_db --quiet                              
Allowlisting your IP for incoming connection for 5 minutes...done.     
Connecting to database with SQL user [patient_telemetry_service_user].Password:
psql (15.2 (Debian 15.2-1.pgdg110+1), server 11.16)
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.

patient_telemetry_service_db=> grant select on all tables in schema public to readaccess_only;
WARNING:  no privileges were granted for "spatial_ref_sys"
WARNING:  no privileges were granted for "geography_columns"
WARNING:  no privileges were granted for "geometry_columns"
WARNING:  no privileges were granted for "raster_columns"
WARNING:  no privileges were granted for "raster_overviews"
GRANT
patient_telemetry_service_db=> alert default privileges in schema public grant select on tables to readaccess_only;
ERROR:  syntax error at or near "alert"
LINE 1: alert default privileges in schema public grant select on ta...
        ^
patient_telemetry_service_db=> alter default privileges in schema public grant select on tables to readaccess_only;
ALTER DEFAULT PRIVILEGES
patient_telemetry_service_db=> exit
shengjie_cao@cloudshell:~ (vivihealth-prod)$ gcloud sql connect us-central1-db --user=patient_telemetry_read --database=patient_telemetry_service_db --quiet                                      
Allowlisting your IP for incoming connection for 5 minutes...done.     
Connecting to database with SQL user [patient_telemetry_read].Password:
psql (15.2 (Debian 15.2-1.pgdg110+1), server 11.16)
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.

patient_telemetry_service_db=> select count(*) from bac_scheduled_event;
 count
-------
 93782
(1 row)
```

[[Issues]]

[[dev investigation]]

  

## dev setup 2 -on cloud

  

1. install python,
2. install google cli and setup [GOOGLE_APPLICATION_CREDENTIALS](https://cloud.google.com/docs/authentication/application-default-credentials) [https://cloud.google.com/docs/authentication/application-default-credentials](https://cloud.google.com/docs/authentication/application-default-credentials)
3. add VIVI_DEV_NAME to local env no nospace, no spacial character
4. create namespace, the namespace should identical with VIVI_DEV_NAME
5. add VIVI_LOCAL_DEV_DB_PD this db name is shared in this developer’s dev database.

## how security auth works

done by [JwtFilter.java](http://JwtFilter.java) of account service

  

[[survey service]]

  

[[facial recognition]]

[[Doc template]]

[[vivihealth/workflow|workflow]]

[[300 doc]]

[[daily kanban]]

  

  

[[why tracing and monitor and what required]]

[[vhen-611]]