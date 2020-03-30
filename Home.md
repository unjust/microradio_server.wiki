# Radio Molecula :)

If you want to learn how to start up an instance quick - [go here](https://github.com/unjust/radio_molecula/wiki/Server-instance-configuration)

The goal of this project is to have a platform to publish content like dj/artist performances, news from Lima, Peru. Performances can have optional visuals or collaboration from people remotely. The setup to stream content could be remote and accessible from different parts of Lima.

We are currently using a [Google cloud account](https://console.cloud.google.com/compute/instancesDeta) to host the streaming server.  
[Vultr ](https://www.vultr.com) was another service we were looking at.

**Technical goal**: We want to publish multiple streams to Youtube and FB to save $ on paying for bandwidth.

## Technologies

### Server with nginx and rtmp streaming
Using this docker image to extend 
https://hub.docker.com/r/tiangolo/nginx-rtmp/

More about rtmp module https://github.com/arut/nginx-rtmp-module  
and how to set up nginx  https://www.vultr.com/docs/setup-nginx-rtmp-on-ubuntu-14-04

To publish multiple streams, using this post to add different apps like Youtube to the config `nginx.conf`  
https://www.iamjack.co.uk/blog/post/setting-multistream-server-nginx

How we are starting the server/configuring the instance

### OBS to broadcast the stream
https://obsproject.com/  
In settings, use `rtmp://SERVER_IP/NAME_OF_STREAM` and input a key.  

Example `rtmp://36.109.22.103/live`  
 then go to `rtmp://36.109.22.103/live/KEY` to receive the stream.

It would be nice to figure out how multiple people on different machines can contribute.

### Website
right now we have https://radiomolecula.com/ and https://molecularadio.com/
with namecheap and site hosted on Netlify

## Challenges

- Facebook and rtmps  
Right now, facebook only uses `rtmps` protocol, which the `nginx` config doesnt like.
We are stuck trying to get `stunnel` to work - https://dev.to/lax/rtmps-relay-with-stunnel-12d3.

- Dynamic IP  
The Google instance is an ephemeral IP. We can get a static one at no cost, but also set up Dynamic IP with namecheap.

- Bandwidth tests  
The stream from my home broadcast sucks. We need to figure out good bandwidth strategy.

### Equipment needs
Sound equipment - turntables, mic, cdjs, support for digital dj setup, mixer  
Video equipment, for streaming visuals ;)
Studio space ?  
Computer to upload the stream  
Good internet bandwidth to handle the upload and also support peoples use  
A streaming service  
Website/hosting  

OBS settings for youtube
https://www.youtube.com/watch?v=pBQWUnKzQtA
