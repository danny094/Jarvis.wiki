1. Here I explain the installation process using the unmodified base version.
***
### Install Ollama in its own container

My 1:1 ollama original Dockercompose:

```
services:
  ollama:
    image: ollama/ollama
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - /DATA/AppData/ollama:/root/.ollama
    networks:
      - big-bear-lobe-chat_default
    runtime: nvidia
    environment:
      - OLLAMA_ORIGINS=*
      - OLLAMA_HOST=0.0.0.0
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=all
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
networks:
  big-bear-lobe-chat_default:
    external: true

```

***
### Important:
big-bear-lobe-chat_default It's already pre-configured everywhere; if the network does NOT exist, it creates it.

```docker network create big-bear-lobe-chat_default```

> If you want to create your own network, you have to change that in Compose.

> Please leave the default port at 11434:11434 if you don't know what you're doing.

If you want to leave it as is, simply save the docker compose file to: **/DATA/AppData/ollama/docker-compose.yml**

3. After installing Ollama, you go into the container >> `docker exec -it ollama bash` 

1. `ollama pull hellord/mxbai-embed-large-v1:f16`.  | EMBEDDING_MODEL
2. `ollama pull qwen2.5:0.5b-instruct`.  | VALIDATOR_MODEL
3. `ollama pull deepseek-r1:8b`.  | Thinking model


You can use any model you want to install as your base model.
However, I recommend using a weak model as your base model. 8 - 5 B
Always use the strongest model as your thinking model.

`OLLAMA_BASE_URL=http://ollama:11434` This is now important for the bridge.

Why this is so important:
Because the Assistant proxy will later access Ollama not via localhost, but via the shared network:

***

***

### Check if ollama is on the network after the build | up.

`docker network inspect  big-bear-lobe-chat_default | grep ollama`

`docker network inspect  big-bear-lobe-chat_default | grep ollama
                "Name": "ollama",`

5. For more information: `docker network inspect  big-bear-lobe-chat_default`

       ```   "7c4952ec962cfb2c3d98c8c0a6aa72abcf9b8e813c309ffab062aa0100c76b80": {
                "Name": "ollama",
                "EndpointID": "9e893a19963e4eac61b6c353eaa8fb00280c94d14d4f9bf01b99ffd982bfb606",
                "MacAddress": "42:9d:6c:19:01:44",
                "IPv4Address": "172.18.0.3/16",
                "IPv6Address": ""
            }, ```


The Ollama container is now on the network and stable.




