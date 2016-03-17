##  Support for long requests (Web sockets / long polling)

Current version of esigate is not designed to handle this kind of requests. Long polling requests will keep connections opened so you need to increase the maximum allowed connections. 

We are currently investigating switching on an async architecture to better support this. 
In the mean time, we recommend to make this requests directly on a dedicated host. This should be a minor issue since these requests do not benefit of esigate features.
 
