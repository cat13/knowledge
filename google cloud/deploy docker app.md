# key points
- build Dockerfile as usual. nothing special to GCP unless some gcp dependencies required to image.
- the image name should follow pattern gived here. [build image](https://cloud.google.com/kubernetes-engine/docs/tutorials/hello-app) 
		- ```docker build -t <gcp_artifact_registry>/hello-app:v1 .```
		**us-central1-a-docker.pkg.dev/${PROJECT_ID}/hello-repo** is the path of [gcp artifact registry](https://cloud.google.com/artifact-registry/docs)