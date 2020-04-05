
# Micro Radio


## The project
The goal of this project is to have an accessible, collaborative platform to publish alternative content - music, animation, news - from Lima, Peru. 

Performances can have collaboration from people remotely. Music performances can have visuals so as not to be sad-alone-dj-style.  The setup to stream content should be distributable and accessible from different parts of Lima and/or the world.

#### Table of Contents  
[Technologies](#technologies)  
[Streaming server](g-streamin-server)  
[OBS](#obs)   
[Website](#website)  
[Challenges](#challenges)  
[Equipment Needs](#equipment-needs)  

    

## Technologies

If you want to learn how to start up an instance of the streaming server - [go here](https://github.com/unjust/radio_molecula/wiki/Server-instance-configuration)

We are currently using a [Google cloud account](https://console.cloud.google.com/compute/instancesDeta) to host the streaming server.  

Other services
[Streamyard] (https://www.streamyard.com)
[Vultr ](https://www.vultr.com) was another service we were looking at.

**Technical goal**: 
We want to publish multiple streams to Youtube FB Twitch and save $ on paying for bandwidth.


### Streaming Server 

nginx + rtmp

We spin up an Ubuntu instance on Google Cloud.
This instance uses docker to spin up the nginx-rtmp service.

More about rtmp module https://github.com/arut/nginx-rtmp-module  
and how to set up nginx  https://www.vultr.com/docs/setup-nginx-rtmp-on-ubuntu-14-04

To publish multiple streams, we edit the config `nginx.conf`  
Info on configs:
https://www.iamjack.co.uk/blog/post/setting-multistream-server-nginx
https://ricardobalk.nl/blog/RTMP%20Multiplexer%20with%20Nginx.html


### OBS 

We use OBS to send audio/video to the server.
https://obsproject.com/  

In settings, use `rtmp://SERVER_IP/NAME_OF_STREAM_APP` 
and input a key (sometimes we skip this key) 

Example `rtmp://36.109.22.103/live`  
then go to `rtmp://36.109.22.103/live/KEY` to receive the stream.

We are working on ways for different people / multiple machines to contribute.  
[More about that here](https://github.com/unjust/radio_molecula/wiki/Collaborating-with-OBS)

## Website

~~Right now we have https://radiomolecula.com/ and https://molecularadio.com/~~
with Namecheap and site hosted on Netlify.

**These are getting cancelled soon if we change our name.**

## Challenges

- Facebook and rtmps  
Right now, facebook only uses `rtmps` protocol, which the `nginx` config doesnt like.
We are using `stunnel` to get this protocol - https://dev.to/lax/rtmps-relay-with-stunnel-12d3.

- Dynamic IP  
The Google instance is an ephemeral IP.  
We can get a static one at no cost, but also set up Dynamic IP with namecheap.

- Bandwidth tests   
The stream from my home broadcast sucks. We need to figure out good bandwidth strategy.

- Youtube copyright  
Youtube always seems to have a problem with some song or content, sometimes their errors make no sense.  
Maybe we don't broadcast on yt and just use fb and twitch.

### Equipment needs

* A streaming service or our gcloud server  
* Website/hosting 
* Good internet bandwidth to handle the upload and also support peoples use 
* Computer to upload the stream   
* Sound equipment - turntables, mic, cdjs, support for digital dj setup, mixer  
* Video equipment, for streaming visuals ;)
* Studio space ?  
 