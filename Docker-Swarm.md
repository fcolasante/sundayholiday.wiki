# Docker Swarm
Docker Swarm is used when it is necessary to load balance the services across more nodes.
In this case, if you do not have 2+ machines, you can create some VM on the same host machine and test it.

## Create the Swarm
Guide: Link Install VirtualBox

```s
sudo apt-get update
sudo apt-get install virtualbox
```

## Install a new Node with Virtuabox

```s
docker-machine create --driver virtualbox manager1
docker-machine create --driver virtualbox worker1
docker-machine create --driver virtualbox worker2
```

### Restart the machines
```s
docker-machine start manager1
Push SundayNode on DockerHub
docker-compose build --no-cache
docker tag sundayholiday_node: latest fcolasante / sundaynode: 1.0.X
docker push fcolasante / sundaynode: 1.0.X
```


#### Difference between Compose and Stack

What is the difference between docker-compose and docker stack?

Docker stack is ignoring “build” instructions. You can't build new images using the stack commands. It need pre-built images to exist. So docker-compose is better suited for development scenarios.

Docker Machine startup
```s
docker-machine start manager1
docker-machine start workerN
```

### Useful commands
```s
docker info
docker node ls
docker-machine ssh manager1
docker swarm init --advertise-addr <MANAGER-IP>
docker-machine ssh worker2 "docker swarm join --token <token> <ip>"
eval $ (docker-machine env manager1)
docker stack deploy -c docker-stack.yml sundaynode
```