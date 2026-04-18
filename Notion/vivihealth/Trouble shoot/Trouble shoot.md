### duplicate BAC event sent out

  
//how to delete  
1. account_service_db go to prod log determind which job to delete 24ee88f3-6d6a-4dc6-92a8-8b5f14fe9475 because  
this id not existe in "seelct * from patient_schedule where ha_patient_id='xxxx'  
2. schedule_service_db  
1. confirm select * from qrtz_job_details where job_name='24ee88f3-6d6a-4dc6-92a8-8b5f14fe9475';  
2. select sched_name, trigger_name, trigger_group from qrtz_triggers where job_name='24ee88f3-6d6a-4dc6-92a8-8b5f14fe9475';  
3. delete from qrtz_cron_triggers where sched_name = 'quartzScheduler' and trigger_name='24ee88f3-6d6a-4dc6-92a8-8b5f14fe9475' and trigger_group='bac-schedule';//from step 2  
4. delete from qrtz_triggers where job_name='24ee88f3-6d6a-4dc6-92a8-8b5f14fe9475';  
5. delete from qrtz_job_details where job_name='24ee88f3-6d````6a-4dc6-92a8-8b5f14fe9475';  

  

## device error 99 push-service job already running

update indistinguishable_device_patient_assignment set assignment_end='2023-01-23 17:00:00' where ha_patient_id=’3bbbce49-c6ab-422c-ac51-610111848043’

  

do you know how to revert PR in github.

  

```Mermaid
sequenceDiagram
  TT->>AccounService: webhook payload
  AccounService->>AccounService: verify data(ref id ...)
  AccounService->>IngesAPI: TT palload + data required by BQ
  IngesAPI->>PubSub: publish payload
  PubSub->>Store&Publish: 
  Store&Publish->>BQ:tables
  BQ->>PubSub: publish to topic
  Telemetry->>PubSub: subscribe to topic 
  Telemetry->>Telemetry: save to PG
  Telemetry->>OtherServices: up to requirement
```

## push-service crashing because A job execution for this job is already running: JobExecution: id=2714

push_service_db=> delete from batch_step_execution_context where step_execution_id in (select step_execution_id from batch_step_execution where job_execution_id=2714);  
DELETE 1  
push_service_db=> delete from batch_step_execution where job_execution_id=2714;  
DELETE 1  

push_service_db=> delete from batch_job_execution_context where job_execution_id = 2714;  
DELETE 1  
push_service_db=> delete from batch_job_execution where job_execution_id = 2714;  
DELETE 1  

  

### 207

key BacEventsDTO getBacEvents(UUID patientId, of patient-telemetry

patient id 2ac45e2c-8f58-4cfc-bdf6-e1566164867b

### 231

[[Proposal solutions]]

challenge. module involved

1. binary file client
2. binary file service
3. account service
4. patient telemetry service.

entry point Account service BacController.createBacReading.

  

  

Eligibility will have multiple partners, and accessing the API of each partner will require authorization and a token to be carried in the request header. Clearly, we don't want to store partner authorization secrets in plain text or Git. Using GCP Secret Manager brings the following benefits:

1. Dynamic secrets make developer testing more flexible. We don't have to go through the entire round trip of decrypting k8s secrets, adding values to decrypted secrets, encrypting secrets, creating an MR, waiting for MR approval, and merging the MR. Instead, we can simply upload the latest version of secrets.
2. Another potential solution is that developers may not need to upload the entire secret. Instead, they can just upload the new secret, since GCP Secret Manager supports versioning. The consumer (eligibility) can load all versions of the secrets as long as they are active.

  

## 1049

alumni ed410283-ba98-44f2-ba51-abb80c605506 not found in patientFirebaseLinkRepository

  

current in db 2c4ab7f3-f5cd-4daf-9753-938a2762fad5 id 1318

  

  

2e5214f1-af23-40ee-a1bd-56b788d846d7 patient id

  

### 940