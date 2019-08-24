Right now we are using Google Cloud Compute.  
The goal of configuring the instance is to not have everything tightly coupled with Google, in case we need to change providers.

Because of this we have decided to go with an Ubuntu 14.04 instance rather than the docker optimized container os of Google. This way we can use the same OS image on AWS or another cloud service if we need to. Alos the docker image had no capabilities other than nginx.

## Elements of the instance:
- OS Ubuntu 14.04  
- startup script, Dockerfile and nginx config in [bucket]( https://console.cloud.google.com/storage/browser/radiomolecula-nginx-config?project=nonameradio) 
- Dockerfile based on https://hub.docker.com/r/tiangolo/nginx-rtmp  
- startup script installs docker and build/run image from our Dockerfile
- nginx config from  

1. Make sure `startup.sh` is in a bucket (`radiomolecula-nginx-config`) on [Google Storage](https://console.cloud.google.com/storage/browser?project=nonameradio). Should also have folders with a `Dockerfile` for each service, stunnel and nginx

2. Create instance from [`instance-template-ubuntu-1404-solid`](https://console.cloud.google.com/compute/instanceTemplates/list?project=nonameradio) with region `southamerica-east1 (Sao Paulo)`  which replaces the following steps:
> 2. Select image from from Ubuntu OS 14.04
>   - Designate startup script with metadata field `startup-script-url` and `gs://radiomolecula-nginx-config/startup.sh` https://cloud.google.com/compute/docs/startupscript  
>  - startup script downloads `nginx.config` and our `Dockerfile` 
>     - this builds the image `radiomolecula-image` based on `nginx-rtmp` but with our own nginx config
>     - runs the container `radiomolecula-server`

## Troubleshooting

View logs Ubuntu 14.04, 16.04, and 16.10: `/var/log/syslog`  
run `sudo docker ps` and `sudo docker images` to see if container is running or image had been built .  

get into docker image `sudo docker exec -it radiomolecula-server bin/bash`
and view logs `/var/log/nginx/error.log` (does this work?)

or `docker logs radiomolecula-server`