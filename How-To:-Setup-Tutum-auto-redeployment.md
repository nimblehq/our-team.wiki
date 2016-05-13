## Tutum configuration

Tutum divides configuration into a few separate layers:

* Repository - Docker repository with image history.
* Node - a machine, for example EC2 or DO droplet.
* Stack - several images configuration that work togather, for example: web and db images. Configuration is stored in yml file called Stackfile.
* Service - docker image and list of all containers from that image.
* Container - particular docker container.

To set auto redeployment service, for example web app, first you need to create a Repository. Every time you have new changes in code you should build new docker image and push it to Repository.

To have autoredeployement of your code, you need to create Stack with Service pointing to the Repository. Additionally `auto redeploy flag` needs to be set to true. 

`tutum.yml` Stackfile with basic configuration:
```
kub-experiments-web:
  image: 'tutum.co/nimbl3/kub-experiments:latest'
  autoredeploy: true
  ports:
    - '80:4567'
```

Sample api calls to setup basic web app done via `tutum cli`:

```
#!/bin/bash
TUTUM_USER='nimbl3' #user not email! 
TUTUM_APIKEY='***'


# Create a node
CLUSTER_ID=$(tutum nodecluster create kuba-node aws ap-northeast-1 t2.micro)

# Create repository
# (It looks like it has to be done manually from web UI)

# Push code to repository
(see release-new-version.sh)

# Create stack 
# (tutum.yml file needed in same dir)
tutum stack create --name kub-experiments-stack

# Run stack
tutum stack start kub-experiments-stack

# See app ip
tutum node inspect $CLUSTER_ID | grep public_ip

# Remove whole node
tutum nodecluster rm $CLUSTER_ID
```