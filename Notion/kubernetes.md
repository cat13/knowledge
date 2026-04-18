# Useful tools

[telepresence](https://www.telepresence.io/)

krew [https://krew.sigs.k8s.io/docs/user-guide/setup/install/#bash](https://krew.sigs.k8s.io/docs/user-guide/setup/install/#bash)

  

  

  

# commands

### Dump pod execution env variables

```JavaScript
$ kubectl get pods
NAME
robohash-6c96c64448-7fn24 xxxxxx

$ kubectl exec robohash-6c96c64448-7fn24 -- env
```

### copy secrets between namespace

get secret <secret_name> --namespace=<namespace_from> -o yaml | sed 's/namespace: .*/namespace: <target_namespace>/' | kubectl apply -f -

### get a pod environment values

```Shell
$ kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
push-service-795578c866-fsks5   1/1     Running   0          3h3m
push-service-795578c866-rdsss   1/1     Running   0          4h11m
$ kubectl exec push-service-795578c866-rdsss -- env
```

  

# trouble shoot

### no kubectl config

kubectl need a config to execution. kubectl could have multiple configs and it’s ${HOME}/.kube/config. DON’T manually create config file because it have many value hard to get

GCP. following command will create config file for specific cluster.

```Shell
gcloud components install gke-gcloud-auth-plugin
/***** output *****
Fetching cluster endpoint and auth data.
kubeconfig entry generated for vivihealth-dev-1.
```