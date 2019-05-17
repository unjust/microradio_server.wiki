Welcome to the radio_molecula wiki!

How to make a radio :)

https://www.wikihow.com/Create-an-Internet-Radio-Station
http://wiki.shoutcast.com/wiki/SHOUTcast_Getting_Started_Guide
ShoutCAST is server software you can run from windows and linux

https://www.pcworld.com/article/190705/start_your_own_internet_radio_station_for_free.html
https://www.wowza.com/resources/what-is-streaming

Streaming server software:
http://icecast.org/
https://www.wowza.com/

Streaming radio services:
https://radio.co/pricing
https://www.primcast.com/dedicated-servers/wowza/
https://www.radiojar.com/ Cloud based streaming service, metrics more. Professional plans $50+ per month
http://voscast.com/about/

What we need
Sound equipment - turntables, mic, cdjs, support for digital dj setup, mixer
Video equipment, for streaming visuals ;)
Studio space
Computer to upload the stream
Good internet bandwidth to handle the upload and also support peoples use
A streaming service
Website/hosting


If we do this with our own server
To make your SHOUTcast system you will need the following software tools and hardware:
A computer running on a supported operating system (see section 2.1)
Server software like SHOUTcast DNAS Server
An input source (Transcoder or Winamp plus Source DSP plug-in)
Good bandwidth support for listeners
Bandwidth

https://www.pcworld.com/article/190705/start_your_own_internet_radio_station_for_free.html
Before you start streaming, you'll need to estimate the size of audience you expect (or want). Your capacity to stream music depends on your Internet connection's upstream speed--the speed at which you can send data to other computers. At faster upstream speeds, you can accommodate more listeners with a higher level of audio quality.
Instead - we can sign up for a dedicated radio server: Far less cost, stronger connection


Questions for The Lot
What service do you use for audio/video streaming?
What do you use for web hosting? Is it the same?
Besides the dj setup, what software and hardware are you using at the station? 



Other hosting
https://www.a2hosting.com/shoutcast-hosting
https://www.siteground.com/whoishostingthis-special?afcode=b970cb6e1a9a290f5103b749a90810f2&campaign=WIHT-streaming

http://www.caster.fm/

Vimeo - Vimeo streaming $75
Wowza - https://www.wowza.com/pricing/streaming-cloud-plans/live-event $49
https://www.primcast.com/radio/ + wowza
https://myradiostream.com/
http://www.netromedia.com/ too $$$
https://radio.co/pricing $49


Cameras
Logitech C922 Pro
https://www.creatorbeat.com/cameras/best-cameras-streaming-facebook-live-youtube-live/
https://www.bestbuy.com/site/logitech-4k-pro-webcam/5761912.p?skuId=5761912&ref=212&loc=1&ref=212&loc=1&ds_rl=1260666&ds_rl=1266837&ds_rl=1266837&gclid=CjwKCAiAmO3gBRBBEiwA8d0Q4h1zFGWVPAX_6nxpqMgWDsLeUT7nxZGd_wlNNzPvHS8KgLgyqlJKZhoCUesQAvD_BwE&gclsrc=aw.ds





Cameras
Multi camera video card?
Laptop - to combine video images
VJ

Laptop or device that can upload the stream

Speakers
Mixer / controller
Sound card
DJ

Internet service
Long ethernet cable to wired connection
Cell phone tether or hub

Cameras are optional if we don’t want video or VJ provides all the content.

Is it possible to provide audio and video streaming separately?
https://www.wowza.com/docs/how-to-mix-audio-and-video-from-different-live-sources-moduleavmix



https://obsproject.com/

For Red Light Radio I'm hosting all live streams from my own servers. You can do the same by installing a VPS or dedicated server with Ubuntu and run a streaming server on there, for example nginx-rtmp, Nimble Streamer or SRS. The streaming server converts the incoming RTMP stream from the broadcaster to a HLS stream which can be embedded on a website with for example Video.js, Clappr or JWplayer).

Now the broadcasters need an RTMP encoder, I would suggest to use OBS for this (obsproject.com). Here you put in the server hostname and stream key and then you can broadcast. In OBS you can choose the video source, for example a webcam or a HDMI capture device. You can also choose the audio source, for best results use an external audio interface.


Also from streamnerd:

nginx-rtmp has the most tutorials, so I think it's best to stick to that if you haven't much command line experience. Don't worry, with a VPS you can easily start over a few times with a fresh install if it doesn't work on the first try.

It's technically complicated to host the website on the same server as the livestream, as you have to serve the HLS files via the same software as everything else. So if you use nginx-rtmp for the livestream, you also need to use nginx-rtmp for the website, because it needs to run on port 80/443 (http/https), you can't run 2 different pieces of software on the same ports.

If you stream for example with a bitrate of 4000kbps we're talking about 1,8GB of traffic per viewer per hour. So keep that in mind when choosing a VPS provider. My network traffic averages around 10-20TB per month at the moment, but of course when you're starting out this will be lower.

In OBS you can add a Media Source. For example you can have someone else stream video to a separate destination on nginx-rtmp, use this as a source in OBS and add local audio and stream the end result to nginx-rtmp. You can also use a Browser Source in OBS for this, then you can stream anything you can access in the browser.

Good luck!

NGINX and RTMP
https://www.vultr.com/docs/setup-nginx-rtmp-on-ubuntu-14-04
https://obsproject.com/forum/threads/how-to-set-up-your-own-private-rtmp-server-using-nginx.12891/page-31
https://hackernoon.com/going-live-with-google-cloud-compute-engine-70542da89aa8


https://www.wowza.com/docs/set-up-wowza-streaming-engine-on-google-cloud-platform?fbclid=IwAR3SwxRhODGf4jNfbADzn7PLV69d-AFUyKHe86Qat5fVZocn70gN6aJhm7U

License ET1E4-QvQpj-ettf4-nHmFV-7j9kn-wAWk8-7R64MFcrHwzm


Using https://vultr.com 
And also google cloud 
https://www.vultr.com/docs/setup-nginx-rtmp-on-ubuntu-14-04

Docker image
https://hub.docker.com/r/tiangolo/nginx-rtmp/
More about rtmp module
https://github.com/arut/nginx-rtmp-module

Streaming players
https://www.dacast.com/blog/mpeg-dash-vs-hls-what-you-should-know/
https://www.dacast.com/blog/optimizing-html5-video-streaming/
http://nginx-rtmp.blogspot.com/
https://sourceforge.net/adobe/smp/home/Strobe%20Media%20Playback/



https://www.google.com/webmasters/verification/verification?domain=test2.cerosyunos.io.&pli=1


Dynamic IP
https://www.namecheap.com/support/knowledgebase/article.aspx/595/11/how-do-i-enable-dynamic-dns-for-a-domain
https://www.lifewire.com/definition-of-dynamic-dns-816294

Namecheap dynamic
https://dynamicdns.park-your-domain.com/update?host=stream&domain=radiomolecula.com&password=22d8f0d2bb6046009ef2679b8c2de608&ip=35.198.55.243

Find a script to ping dynamic dns with update
https://www.namecheap.com/support/knowledgebase/article.aspx/29/11/how-do-i-use-a-browser-to-dynamically-update-the-hosts-ip
https://www.netlify.com/docs/custom-domains/#dns-configuration


https://stackoverflow.com/questions/39275889/how-to-embed-new-youtubes-live-video-permanent-url
https://developers.facebook.com/docs/plugins/embedded-video-player/

