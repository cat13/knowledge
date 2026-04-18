  

# image trick

## Dockerfile

- CMD, this is the command will be run at the time of instance of image boot. This instruction will ignore if “docker run” present or multiple CMD present(last win) using **entrypoint** if you want ot guarentee run.
- RUN. this is the command run at the time build/create image.
- WORKDIR affect the command after this instruction. the default working folder changed for command like run, cmd, entrypoint, add, copy
- ENTRYPOINT using Exec format. this instruction will be executed at the time instance of container up.

- run command of an image
    
    we can run command of an image from its hash like. the docker build will generate list of image hash each step so we can pick the image hash where having error.
    
    docker run -it <image hash>
    
    example **docker run -it 164b3cd7cedd**
    

  

## mount notes

### run image which mount to host os local path

_docker run -it -v <hoster_path>:<container_path> image_name_

this command will create a new container of image. it will mount ot local path. the container could be stop.

_docker attach <container_name>_

**run command again will create a NEW container and mount to exact same local path. this is how we retain data crossing container.**

_docker run -it -v <hoster_path>:<container_path> image_name_

restart the container will automatically mount the local path.

  

# trouble shoot

## network

if port exposed with 8080:80 but can’t connect container port with 8080 from host, it might because the loopback address not listen from container. which means container only listen 127.0.0.1:80 so find out way to make it 0.0.0.0:80

```JavaScript
brctl //should show docker0 interface. 
ip address show docker0 //should not be null
docker network inspect default //should not be null
```