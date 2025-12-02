### Server

* Testet on Ubuntu server 24.04.3 LTS
* Docker version 28.5.2, build ecc6942
*  CUDA Version: 13.0

***

***
### Network
If you want to use your own network, you must specify this in the `docker-compose.yml` file.
* You can find the Docker-compose.yml file in `ai-proxybridge/assistant-proxy/docker-compose.yml`

The following is selected as the default in service:
```
networks:
      - big-bear-lobe-chat_default

```
And right at the bottom:
```
networks:
  big-bear-lobe-chat_default:
    external: true
```
If you want to use this network (recommended) Create a Docker network with this name:

`Docker network creat big-bear-lobe-chat_default`


* If you want to add your own network, Add it to the `docker-compose` file.
* But don't forget Ollama. Because Ollama ***needs*** to be on the same network.
* The same applies to `sql-memory` and `Sequential Thinking`
***

### Installation:

1. git clone https://github.com/danny094/ai-proxybridge 
2. cd /to/directory/assistant-proxy
3. docker compose build 
4. docker compose up -d

***

### Important
* If you want to monitor the logs live in the terminal, use `docker compose up` without the `-d` option.
* After `docker compose up` Can you use `Docker ps` check if all containers have started correctly
* You can find more detailed information in the wiki under Troubleshooting.
