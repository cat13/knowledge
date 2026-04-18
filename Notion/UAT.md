- create testing hospital to UAT
    
    To create a new hospital from the admin UI, follow these steps:
    
    1. Use an existing customer or create a new customer. The process for single sign-on (SSO) is to be determined (TBD).
    
    After creating the hospital, update the UUID of the newly created hospital in this location.
    
    Next, use the customer's client ID and client secret to obtain an external access token.
    
    Using the access token, send a request to the URL (TBD) to confirm that the hospital UUID and customer reference are set up correctly.
    
    If a new customer is created, document (TBD) and set up SSO (TBD) following the security protocol to avoid con
    
      
    
    Hey Brian. Chris has generously agreed to give me a quick training on the GC web UI. We will focus on the features that interact with the services we created. I'm just curious if you are interested in the training as well.
    
      
    
      
    
      
    
      
    
- creating sso for new UAT hospital
- Set up the external Redpanda topic.

Create external topics in the UAT Redpanda cluster. This step has already been completed.

Verify that GC can access the external topics using the SASL credentials. Synchronize with GC.

Check the security properties setup for UAT, gmabit, ig, and eligibility. This task should be done by the GCP security manager or using the k8s secret.

  

  

```Java
set external redpanda topic

create external topics in UAT redpanda cluster, it's done already

verify GC could access external topics with the SASL credentials. sync with GC

check security properties setup for UAT, gmabit, ig and eligibility. done by gcp security manager or k8s secret
```