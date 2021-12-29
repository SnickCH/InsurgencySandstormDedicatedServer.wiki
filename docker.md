# General Docker info and commands for beginners
To make it a bit easier for you to start with Docker, we made a few examples on how to work with the containers

Get logs from the container (example: on watchtower you can check the next run)
"docker logs containername" gives you the output on what is going on inside the container named "watchtower"
```
docker logs watchtower
```
This should give you something similar to 
```
time="2021-12-28T10:46:28Z" level=info msg="Watchtower 1.3.0\nUsing no notifications\nChecking all containers (except explicitly disabled with label)\nScheduling first run: 2021-12-29 10:00:00 +0000 UTC\nNote that the first check will be performed in 23 hours, 13 minutes, 31 seconds"
```

For the sandstorm server (named sandstorm) with many logs you can limit it to the last 20 lines

```
docker logs --tail=20 sandstorm
```

Stop a container named "sandstorm"
```
docker stop sandstorm
```

Delete a stopped container named "sandstorm"
```
docker rm sandstorm
```

show the status of all containers
```
docker ps
```

show the LIVE stats of all containers (CPU, Memory, Traffic,...)
```
docker stats
```

show all docker images that are localy available. Here you get the ImageID for the next command
```
docker images -a
```

Delete a specific docker image (not needed with watchtower)
```
docker image rm ImageID
```

The following parameter which is used here makes sure, the container is always started on server reboot where the container is running and also restarts the container if inside the container the gamen crashes or shutsdown

```
--restart=always
```
