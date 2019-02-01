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

A stack contains a list of projects, that are defined in your msplat config.yml file.

### 2a. Create a config.yml file
Let's create a very small msplat config file that contains a gateway and auth stack.

Open your favourite text editor and create the file below.

> **Note**: You can see an explanation of each of the projects by visiting their individual github pages

```yaml
# ~/Documents/example/config.yml
name: Example Configuration
stacks:
  gateway:
    configuration:
      url: git@github.com:msplat/gateway-configuration.git

    api:
      url: git@github.com:msplat/gateway-api.git

    docker-spy:
      url: git@github.com:msplat/gateway-docker-spy.git

    proxy:
      url: git@github.com:msplat/gateway-proxy.git

  auth:
    configuration:
      url: git@github.com:msplat/auth-configuration.git

    api:
      url: git@github.com:msplat/auth-api.git

    ui:
      url: git@github.com:msplat/auth-ui.git
```

### 2b. Configure msplat cli
Before we use the msplat cli we must tell it what config.yml file to use.

If you have a lot of different environments then you can add the flag `--config ~/Documents/example/config.yml` to each mtk command you run. But in this example we only have the one environment so will set an environment variable to save us adding `--config` every time`.

```bash
export MSPLAT_CONFIG=~/Documents/example/config.yml
```

> **Note**: You will need to run the above command for every shell you open. You could add this to your `.bashrc` file to do this automatically.