  

# Basic setup

  

- install command cli [link](https://cloud.google.com/sdk/docs/install)
- set gcloud cofnig **gcloud config configurations <option> ,** be aware I’m setup multiple config so I don’t have to set project back and forth. each config need run auth
- auth config by **gcloud auth login**
- install k8s cluster **[link](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)**

## build and deploy spring boot to k8s

- The kubectl should be setup. the context should point to the one run build. And add auth to the service cluster [**link**](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl) `gcloud container clusters get-credentials`...

[google link](https://codelabs.developers.google.com/codelabs/cloud-springboot-kubernetes?continue=https%3A%2F%2Fdevelopers.google.com%2Flearn%2Fpathways%2Fspringboot-google-cloud%23codelab-https%3A%2F%2Fcodelabs.developers.google.com%2Fcodelabs%2Fcloud-springboot-kubernetes#4)

```JavaScript
this command create image for deployment
/mvnw -DskipTests com.google.cloud.tools:jib-maven-plugin:build \
  -Dimage=gcr.io/$GOOGLE_CLOUD_PROJECT/hello-java:v1

using this command
add this to build.gradle
plugins {
...
id 'com.google.cloud.tools.jib' version '3.3.1'
...
}
//command line
gradle jib --image=gcr.io/$GOOGLE_CLOUD_PROJECT/hello-java:v1
```

  

  

# manager multiple gcp project/k8s

using gcp cli DOCKER image. an image corresponding an environment or whatever fit requirements. using command like this to retain auth… information.

1. **docker run -it --mount type=bind,source=/home/scao/dockerenv/vivistag/config,target=/root/.config,bind-propagation=shared --mount type=bind,source=/home/scao/dockerenv/vivistag/kube,target=/root/.kube,bind-propagation=shared** [gcr.io/google.com/cloudsdktool/google-cloud-cli:latest](http://gcr.io/google.com/cloudsdktool/google-cloud-cli:latest)
    1. or using dockedr-compose

  

NOTE: create local folder first

from command line of docker running image. do regular gcloud setup

1. **gcloud auth login** then follow the instruction.

  

3. **gcloud config set project recovery-ally-218119** to setup gcp project.

then step access token

4 `gcloud auth application-default login`

  

5.gcloud container clusters get-credentials <clusterName> --region=us-central1-a

then set the k8s

# Deployment issue

## permission issue

for mirror repo which indicate source code are port from github to gcp cloud build. (python). we we need make sure the permission of mapping repo allowed access by builder runner.

![[Screenshot_from_2023-10-16_16-22-14.png]]

![[Screenshot_from_2023-10-16_16-22-30.png]]

  

  

[[Log analyst]]