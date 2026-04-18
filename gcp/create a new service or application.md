## check list
- [ ] create service account in k8s
	- ```kubectl create serviceaccount KSA_NAME \    --namespace NAMESPACE```
- [ ] create a new service account, the service account is the identity of application.
		```gcloud iam service-accounts create <abcname>```
- [ ] bind new created account with work identity
	  ```gcloud iam service-accounts add-iam-policy-binding \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:<PROJECT_ID>.svc.id.goog[<NAMESPACE_NAME>/default]" \
  <abcname>@PROJECT_ID.iam.gserviceaccount.com \
  ```
  