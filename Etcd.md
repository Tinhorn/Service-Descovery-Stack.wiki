# Etcd

Etcd will hold all the information about the services and which machine provides said services

You can find out more about etcd at the [docs](https://coreos.com/etcd/docs/latest/api.html)

But what it does is basically create a key value store that can be synced across multiple clusters


The service will make a call to the service registry instances like so

```
curl http://ServiceRegistryELB-977958502.us-east-1.elb.amazonaws.com:2379/v2/keys/services/drive/i-675f04e1 -XPUT -d value=ipaddress;version -d ttl=30
```

creating an entry in etcd like so

```
{
    "action": "get",
    "node": {
        "key": "/",
        "dir": true,
        "nodes": [
            {
                "key": "/services",
                "dir": true,
                "nodes": [
                    {
                        "key": "/services/drive",
                        "dir": "true",
                        "nodes: [
                             {
                                 "key": "/services/drive/i-675f04e1",
                                 "value": "ipaddress;version",
                                 "modifiedIndex": 3,
                                 "createdIndex": 3
                             }
                        ]
                        "modifiedIndex": 3,
                        "createdIndex": 3
                    }
                ],
                "modifiedIndex": 2,
                "createdIndex": 2
            }
        ]
    }
}
```

etcd also has a [watch api](https://coreos.com/etcd/docs/latest/api.html#waiting-for-a-change) that you can watch for changes in etcd
This is the what my python script is going to be using