## Deployment Process Overview

```
1 User merges code to development branch
|
2 bitbucket sends webhook to SemaphoreCI
|
3 SemaphoreCI runs specs
|
4 SemaphoreCI builds new docker image
|
5 SemaphoreCI pushes new docker image to Tutum cloud
|
6 Tutum auto redeploys app after new image is pushed
```

#### step 4/5 - Build and Push new docker image
To build image and push it into Tutum cloud use script, be sure proper ENVs are set on SemaphoreCI (for password you can use encrypt option):

```bash
#!/bin/bash
set -e
# 
# Run this script from same dir where app's Dockerfile is.
# 

# Pass those envs
# TUTUM_EMAIL
# TUTUM_USER
# TUTUM_PASS
# DOCKER_REPO


#TUTUM_EMAIL="dev@nimbl3.com"
#TUTUM_USER="nimbl3"
#TUTUM_PASS="" PASS THIS FROM ENV
#DOCKER_REPO="tutum.co/nimbl3/kub-experiments"


function main() {
  if ! variablesSet ; then
    exit
  fi

  login
  if build ; then
    tag
    push
    clean
  fi
}


# private

function login() {
  echo "* login to tutum.co"
  docker login --email=$TUTUM_EMAIL \
               --username=$TUTUM_USER \
               --password=$TUTUM_PASS \
                tutum.co
}

function build() {
  echo "* build..."
  docker build -t app-image .
}

function tag() {
  echo -n "* tagging... "

  local NEW_TAG="$(date +%F)-$(git rev-parse --short HEAD)"
  echo $NEW_TAG
  docker tag -f app-image:latest $DOCKER_REPO:$NEW_TAG
  docker tag -f app-image:latest $DOCKER_REPO:latest

}

function push() {
  echo "* pushing docker images to $DOCKER_REPO"
  docker push $DOCKER_REPO
}

function clean() {
  echo "* removing all app images"
  docker rmi -f --no-prune \
             $(docker images | grep $DOCKER_REPO | awk '{print $3}' | uniq)
}

function variablesSet() {
    if [ -z "$TUTUM_EMAIL" ] || [ -z "$TUTUM_USER" ] || [ -z "$TUTUM_PASS" ] || [ -z "$DOCKER_REPO" ] ; then
        echo "make sure those envs are set: TUTUM_EMAIL TUTUM_USER TUTUM_PASS DOCKER_REPO"
        return 1
    else
        return 0
    fi
}

# go!
main

```


#### step 6 - Tutum auto redeployment
 see [Tutum configuration](https://github.com/nimbl3/our-team/wiki/How-To:-Setup-Tutum-auto-redeployment)