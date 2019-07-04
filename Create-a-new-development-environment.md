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

## 2. Create your environment
Now we have a docker swarm environment up and running we need to configure a new msplat environment.

An environment contains a collection of stacks, which themselves contains a list of projects, that are defined in your msplat config.yml file.

### 2a. Create a config.yml file
Let's create a new project directory and add a very small msplat config file that contains a gateway and auth stack.

Create a folder somewhere on your machine. Then open your favourite text editor and create the file below. For example, you could use `~/Documents/example/config.yml`.

> **Note**: You can see an explanation of each of the projects by visiting their individual github pages

```yaml
name: Example Configuration
stacks:
  gateway:
    configuration:
      compose: true
      url: git@github.com:msplat/gateway-configuration.git
      variables:
        auth_url: http://sso.msplat.test

    api:
      url: git@github.com:msplat/gateway-api.git

    proxy:
      url: git@github.com:msplat/gateway-proxy.git

  auth:
    configuration:
      compose: true
      url: git@github.com:msplat/auth-configuration.git
      variables:
        domain: sso.msplat.test

    api:
      url: git@github.com:msplat/auth-api.git

    ui:
      url: git@github.com:msplat/auth-ui.git

  platform:
    configuration:
      compose: true
      url: git@github.com:msplat/platform-configuration.git
```

### 2b. Configure msplat cli
Before we use the msplat cli we must tell it what `config.yml` file to use.

If you have a lot of different environments then you can add the flag `--config ~/Documents/example/config.yml` to each mtk command you run. But in this example we only have the one environment so we will set an environment variable to save us adding `--config` every time`.

```bash
export MSPLAT_CONFIG=~/Documents/example/config.yml
```

> **Note**: You will need to run the above command for every shell you open. You could add this to your `.bashrc` file to do this automatically.

## 3. Deploy your environment
Now your environment has been configured let's bring up all the stacks

### 3a. Clone the projects
In your configuration file we have specified the projects as git repositories. This means we need to have those repositories cloned locally before we can run them.

The msplat cli can do this for you.

```bash
mtk projects clone
``` 

This will run through each of the projects listed in your `config.yml` file, and clone them into a `stacks` folder. The default location for `stacks` is in the same directory as your `config.yml`. So in this tutorial's case it would be `~/Documents/example/stacks`.

You can change this location by specifying a path in the `config.yml` file as such:

```yaml
paths:
  stacks: changed_stacks_path
```

### 3b. Build the images
We now need to build docker images from the cloned git repositories.

```bash
mtk projects build
``` 

This will run through each of the projects listed in your `config.yml` file and run `docker build`.

### 3c. Deploy the stacks
We are now ready to launch your environment's stacks.

```bash
mtk stacks up
```

This will run through each stack's `configuration` project, and look for a `docker-compose.yml` file. By default it will look at `configuration/default/docker-compose.yml`. You can change this by specifying an environment in your `config.yml` file, either globally or for individual projects. For example:

```yaml
# ~/Documents/example/config.yml
name: Example Configuration
environment: production # This is the default configuration environment to use
stacks:
  gateway:
    configuration:
      url: git@github.com:msplat/gateway-configuration.git
      environment: development # This overrides the default configuration environment

    api:
      url: git@github.com:msplat/gateway-api.git
```

### 3d. Playtime
Now your environment is up and running we should have an authentication stack accessible through the gateway stack.

Get the IP address of your docker-machine:
```bash
echo `docker-machine ip example`
```

Add a record to your hosts file (Probably `/etc/hosts`). For example if your docker-machine is on `192.168.0.100` then you should add the line below:
```
192.168.0.100   sso.msplat.test
```

Open the following link in your web browser and you should see the homepage for `auth-ui`.

```
http://sso.msplat.test
```