This wiki will detail how i plan to implement a service discovery stack specifically for aws using nginx,etcd, and a general client that will be implemented in python (can be implemented using any language).

I am planing to go the self-registry route

This service discovery stack will be used for the micro services I am planning to build in the near future.

Although i know about Netflix’s Eureka, and  Consul e.t.c, i really like to explore the possibility of my stack and the control and flexibility it gives me 

A reference to microservice: https://www.nginx.com/blog/introduction-to-microservices/

# The pieces
* Etcd
* Nginx
* Python(And a little shell script)

![Service Registry Instance pic](https://github.com/Tinhorn/Service-Descovery-Stack/blob/master/Wiki/Service%20Registry%20Instance.png)



## Etcd
etcd is a distributed, consistent key-value store for shared configuration and service discovery, with a focus on being:
* Simple: well-defined, user-facing API (gRPC)
* Secure: optional SSL client cert authentication
* Fast: benchmarked 1000s of writes/s per instance
* Reliable: properly distributed using Raft
[src](https://coreos.com/etcd/docs/latest/)


This will be the registry for our services. Our services will ping etcd to store the services they provide and their ip and version
ie
```json
service: {
    "hostname": "ip;version"
}
```

[More](https://github.com/Tinhorn/Service-Descovery-Stack/wiki/Etcd)

## Nginx
nginx [engine x] is an HTTP and reverse proxy server, a mail proxy server, and a generic TCP/UDP proxy server, originally written by Igor Sysoev. [src](http://nginx.org/en/)

Nginx will take the values from etcd and route calls to the hostname to the ip adress

[More](https://github.com/Tinhorn/Service-Descovery-Stack/wiki/Nginx)

## Python Script
Appropiately called EnginXLink(**E**tcd **nginX**Link), the python script is what is linking both nginx and etcd

It will poll etcd using its watch api and will update nginx config with any changes

[More](https://github.com/Tinhorn/Service-Descovery-Stack/wiki/Python-Script)


# AWS Architecture
![Micro Service Plan](https://github.com/Tinhorn/Service-Descovery-Stack/raw/master/Wiki/Micro%20Service%20Plan.png)

**To be continued...**