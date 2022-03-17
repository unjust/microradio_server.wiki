# Troubleshooting the server 

## First, ssh into the machine

You can do this by clicking the SSH button on the row of the instance in the list 

or installing `gcloud compute` console tools and

`gcloud compute ssh --project [PROJECT_ID] --zone [ZONE] [INSTANCE_NAME]`

Info here https://cloud.google.com/compute/docs/instances/connecting-to-instance

Our project is names `nonameradio` so for example:

```
gcloud compute ssh --project nonameradio --zone southamerica-east1-b instance-template-ubuntu-1404-solid-1                                                                               
```


## Verify the containers are up

run `sudo docker ps` or `sudo docker container list` to see if container is running 
 
`sudo docker container list -a` will show you all containers, running or exited

If you need to, verify if the images got built correctly -  
run `sudo docker ps` and `sudo docker images` to see image had been built



## See what happened at instance startup

When the startup script ran, maybe something went wrong.

View logs Ubuntu 14.04, 16.04, and 16.10: at `/var/log/syslog`  

`tail -f /var/log/syslog | grep startup:` to see the status messages we printed in our script.

Here you may be able to see things going wrong when starting up the containers.


## Debug the docker containers

If they are still running you can use [loggin](https://docs.docker.com/config/containers/logging/) (note about nginx logs)

```
docker logs my_test_container
docker logs --follow my_test_container
```

If the container already exited, start a new one up but view the output with 

`docker run -it --entrypoint /bin/bash $IMAGE_NAME -s`

Remember the images are in `/radio_config` so cd into that directory before attempting to run an image.
More here: https://vsupalov.com/debug-docker-container/


### To get into docker container

`sudo docker exec -it CONTAINER_NAME bin/bash`

Note: our new nginx-rtmp container is based off Alpine without bash, so  
`sudo docker exec -it radiomolecula-server bin/sh`

# Troubleshooting the stream

**First a quick overview of how the rtmp service is configured...**

When connecting with OBS to the server

- an rtmp app named `live` receives the stream
- it (maybe encodes it and) passes it to `youtube` and `facebook` apps, which contain the specific urls and keys
- the facebook app passes it to the stunnel service instance which then passes the stream over rtmps

All of this can be found in `radio_nginx.config`

## Can OBS connect to the streaming server?

**Yes, but theres a problem with the youtube or facebook stream**  

Verify that the stream itself works by opening the rtmp stream link you put in OBS in VLC (`rtmp://THE_IP/live`)

If it displays, then the rtmp server is receiving but something is wrong when passing to the other apps, which
could be something in the config of the individual apps in `radio_nginx.config`.

At this point, verify the stream keys in the config and test the fb stream and yt streams separately to figure out if its just one of the configs.

**No, its not connecting at all**  

In this case its good to verify that the container is running (see above)  
Get into the container and look around. 

View logs on the rtmp-nginx instance at `/var/log/nginx/error.log` `/var/log/nginx/access.log`

`/usr/local/nginx` on the instance has files...
`/usr/local/nginx/logs` has logs

Maybe restart nginx with...

