# Nginx
Nginx will be proxying the calls to the services

The template to the service calls will be:
_service.url.com/**service**/**v(version number)**_

### Nginx.conf
Nginx is controlled by nginx.conf
More on this at [src](http://nginx.org/en/docs/beginners_guide.html#control)

What we are interested is setting up a [proxy](http://nginx.org/en/docs/beginners_guide.html#proxy)

We are going to set up a location block that looks for that our aforementioned pattern

```
server {
        listen 80 default_server;
        server_name service.url.com
 
        location ~* /(.*)/(v\d+)/ {
            proxy_pass http://$1_$2;
        }
    }
```

Creating our server block like this will free us up to just worrying about creating an upstream directive that will receive the proxy like so


```
upstream service_v(version) { ##i.e drive_v4
        server _ip_ ##0.0.0.0:8080
    }
```