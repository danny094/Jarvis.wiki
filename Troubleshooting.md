### ports

If you already have multiple Docker containers on one server, port overlap can happen very frequently.
Use:
```
wget -qO- http://SERVICE_NAME:PORT
```
* Response received → Port is open & service is running
* Timeout/Hang → Service cannot be reached
* "Connection refused" → Port exists, but no service is listening
* "Name not resolved" → DNS/network/container name is incorrect

Use curl (if wget is missing)

```
curl -v http://SERVICE_NAME:PORT
```
Just check if the port is open (without content)

```
nc -zv SERVICE_NAME PORT
```
* "open" → Port accessible
* "refused" → Accessible, but no service
* "timed out" → Network problem / Firewall

***

### Testing within a Docker container

Go inside the container:
```
docker exec -it CONTAINER bash
```
command:
```
wget -qO- http://NAME:PORT
```
This allows you to check:

1. Whether the container actually has access to the port
2. Whether big-bear-lobe-chat_default / mcp-net is correctly linked
3. Whether internal DNS names are working


***

### Docker network

It can also happen that a service is not properly integrated into the network.

* To check and rule this out, use:

```
sudo docker network inspect big-bear-lobe-chat_default
```
Here are all the networks in the network listed.

```
      "ConfigOnly": false,
        "Containers": {
            "7c4952ec962cfb2c3d98c8c0a6aa72abcf9b8e813c309ffab062aa0100c76b80": {
                "Name": "ollama",
                "EndpointID": "9e893a19963e4eac61b6c353eaa8fb00280c94d14d4f9bf01b99ffd982bfb606",
                "MacAddress": "42:9d:6c:19:01:44",
                "IPv4Address": "172.18.0.3/16",
                "IPv6Address": ""
            },
            "9516a6a6b3954bd15d8310d9c3f6369eb85c0d70729c613c97e2260cd45bda49": {
                "Name": "big-bear-lobe-chat",
                "EndpointID": "03f0cbde8d984b4c586241764bbac963fd4d27f363e753cc2ac12b5b330930a8",
                "MacAddress": "7e:d1:a3:69:25:e5",
                "IPv4Address": "172.18.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {},
        "Labels": {
            "com.docker.compose.network": "default",
            "com.docker.compose.project": "big-bear-lobe-chat",
            "com.docker.compose.version": ""
        }
    }

```

You can also use: `sudo docker network inspect big-bear-lobe-chat_default | grep NAME`
* If your desired network cannot be found, use the following command:

```
docker network connect NAME 
```