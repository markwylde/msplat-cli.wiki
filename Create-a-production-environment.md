## 1. Create a swarm cluster
Before you can start using msplat, you must have a swarm cluster somewhere that you want to deploy stacks onto.

In this tutorial we will create a new docker swarm on DigitalOcean using docker-machine and virtualbox.

### 1a. Create a new docker machine
You can create as many machines as you want. Just like in the development tutorial, you can have a one node swarm, however this isn't recommended as you probably want redundancy and load balancing.

```bash
docker-machine create \
   --driver digitalocean \
   --digitalocean-access-token=$DO_TOKEN \
   --digitalocean-image=coreos-stable \
   example-1

docker-machine create \
   --driver digitalocean \
   --digitalocean-access-token=$DO_TOKEN \
   --digitalocean-image=coreos-stable \
   example-2
```

### 1b. Create a swarm cluster
Initialise the swarm cluster on the `example-1` node.

```bash
eval `docker-machine env example-1`
docker swarm init --advertise-addr `docker-machine ip example-1`
```

This will output a screen similar to below.
```bash
Swarm initialized: current node (wmq6d33s415tk6aqs7t9q10u0) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-9fdjk923481057-243t7ugwrqiuvrg23o-chq3uob 192.168.99.100:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

You now want to connect the `example-2` node to the swarm. Copy the line from above and paste it into your terminal after switching to the `example-2` node. For example:

```bash
eval `docker-machine env example-2`
docker swarm join --token SWMTKN-1-9fdjk923481057-243t7ugwrqiuvrg23o-chq3uob 192.168.99.100:2377
```

Both machines are now connected in a swarm, but you'll probably want to switch back to the `example-1` node, as this is the default master.

```bash
eval `docker-machine env example-2`
```

## 2. Create your environment
Now we have a docker swarm environment up and running we need to configure a new msplat environment.

### 2a. Install msplat cli
As we have created two new digitalocean machines, you'll now need to install the msplat cli on at least one of the master nodes. You can run the following on any nodes you want:

```bash
cd /tmp
docker-machine ssh example-1
wget https://github.com/msplat/msplat-cli/releases/latest/msplat-cli-binary-linux-x64.tar.gz
tar -xcvf msplat-cli-binary-linux-x64.tar.gz
mv mtk /usr/local/bin/mtk
mtk --help
```

### 2b. Create a config.yml file
Let's create a very small msplat config file that contains a gateway and auth stack.

Open your favourite text editor and create the file below.

```yaml
# ~/Documents/example/config.yml
name: Example Configuration
environment: production
stacks:
  gateway:
    configuration:
      url: git@github.com:msplat/gateway-configuration.git

  auth:
    configuration:
      url: git@github.com:msplat/auth-configuration.git
```

## 3. Deploy your environment
Now your environment has been configured let's bring up all the stacks

### 3a. Pull the images
You will now need to pull the docker images from their registries (as specified in the configuration repos).

```bash
export MSPLAT_CONFIG=~/Documents/example/config.yml
mtk image pull
```

This will run through each of the configuration projects listed in your `config.yml` file, and run `docker-compose pull`.

### 3b. Deploy the stacks
We are now ready to launch your environment's stacks.

```bash
mtk stack up
```

### 3c. Playtime
Now your environment is up and running we should have an authentication stack accessible through the gateway stack.

Let's find your platforms URL by running the command below.
```bash
echo "http://`docker-machine ip example`/"
```

Open that in your web browser and you should see the homepage for `auth-ui`.