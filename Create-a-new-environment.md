## 1. Create a swarm cluster
Before you can start using msplat, you must have a swarm cluster somewhere that you want to deploy stacks onto.

In this tutorial we will create a new docker swarm locally using docker-machine and virtualbox.

### 1a. Create a new docker machine
```bash
docker-machine create --driver virtualbox example
eval `docker-machine env example`
```

### 1b. Create a swarm cluster
```bash
docker swarm init --advertise-addr `docker-machine ip example`
```

This will output a screen similar to below. We only need 1 swarm node so we will ignore the message:
```bash
Swarm initialized: current node (wmq6d33s415tk6aqs7t9q10u0) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-9fdjk923481057-243t7ugwrqiuvrg23o-chq3uob 192.168.99.100:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

## 2. Deploy our first stack
Now we have a docker swarm environment up and running we can start using msplat to deploy our first stack.

A stack contains a list of projects, that are defined in your mtk config.yml file.