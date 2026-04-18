## access from local cli

switch namespace and kubenates project

start terminal
```
kubectl run -i --tty busybox --image=busybox -- sh
```

then telnet to redis node

```
telnet ip port  //get ip and port from gcp console web
```