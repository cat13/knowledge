![[sample.jpg]]

## find all resource type

```SQL
SELECT
  DISTINCT resource.type
FROM
  `vivihealth-prod.global._Default._AllLogs`
ORDER BY
  resource.type

api
2	
bigquery_dataset
3	
bigquery_dts_config
4	
bigquery_project
5	
bigquery_resource
6	
cloud_function
7	
cloud_scheduler_job
8	
cloudsql_database
9	
dataflow_step
10	
firebase_domain
11	
gce_instance
12	
gce_instance_group_manager
13	
k8s_cluster
14	
k8s_container
15	
k8s_node
16	
k8s_pod
17	
networking.googleapis.com/Location
18	
reported_errors
19	
service_account
Now viewing project "ViviHealth Prod" in organization "vivihealth.com"
```

## Get specific field from a json payload

```SQL
SELECT
  timestamp, labels, resource.type, log_name, 
JSON_VALUE(json_payload, '$.involvedObject.name') as name,
  JSON_VALUE(json_payload, '$.metadata.managedFields[0].manager') as manager, 
 json_payload
FROM
  `vivihealth-prod.global._Default._AllLogs`
where 
resource.type = "k8s_pod"
limit 500
```

![[Untitled.png]]