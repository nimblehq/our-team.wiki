Here are instructions for two ways of Dockerizing an existing RoR application.

### Using Dockerfile

For this example, we assume that we are using sqlite3 for the database.

#### Setup 

1. Create the `Dockerfile` in the root of the project

```shell
FROM ruby:2.2

MAINTAINER dev@nimbl3.com

RUN apt-get update && apt-get -y install \
  curl \
  libxml2-dev libxslt1-dev \
  imagemagick \
  nano \
  rsync \
  wget \
  nodejs

# Install ruby gems.
RUN gem install --no-ri --no-rdoc bundler

# Configure the main working directory. This is the base
# directory used in any further RUN, COPY, and ENTRYPOINT
# commands.
ENV APP_HOME /app
RUN mkdir -p /$APP_HOME
WORKDIR /$APP_HOME

# Copy the Gemfile as well as the Gemfile.lock and install
# the RubyGems. This is a separate step so the dependencies
# will be cached unless changes to one of those two files
# are made.
COPY Gemfile Gemfile.lock ./
RUN gem install bundler && bundle install --jobs 20 --retry 5

# Copy the main application.
COPY . ./

# Expose port 3000 to the Docker host, so we can access it
# from the outside.
EXPOSE 3000

# Configure an entry point, so we don't need to specify
# "bundle exec" for each of our commands.
ENTRYPOINT ["bundle", "exec"]

# The main command to run when the container starts. Also
# tell the Rails dev server to bind to all interfaces by
# default.
CMD ["rake", "db:setup"]
CMD ["rails", "server", "-b", "0.0.0.0"]
```

2. Build the Docker image: `docker build -t <IMAGE_NAME> .`

3. Run the app within the Docker container: `docker run -i -t -P -v $(pwd):/app --name <CONTAINER_NAME> <IMAGE_NAME>`.

4. To access the app, first run `docker ps` to get the port on which the container can be accessed:

```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                     NAMES
3657b0b294cc        nimbl3_docker   "bundle exec rails se"   9 seconds ago       Up 9 seconds        0.0.0.0:32783->3000/tcp   nimbl3_app 
```

Then, get the docker VM IP: `docker-machine ip <VM_NAME>` e.g. `192.168.99.100`

Finally, enter the following url into the browser of your choice: `http://192.168.99.100:32783`

### Using Docker Compose

For this example, we assume that we are using postgresql for the database.

1. Create the `docker-compose.yml` file with the following:

```
web:
  build: .
  command: rails server -p 3000 -b '0.0.0.0'
  volumes:
    - .:/app
  ports:
    - "3000:3000"
  environment:
    - RAILS_ENV=development
  links:
    - db
db:
  image: postgres:9.4
  ports:
    - "5432"
```

2. Update `database.yml` to use the linked container:

```
host:     <%= ENV['DB_PORT_5432_TCP_ADDR'] %>
port:     <%= ENV['DB_5432_TCP_PORT'] %>
```

3. Build the Docker containers (web and db): `docker-compose build`

4. Run the app within the Docker containers: `docker-compose up`

5. Setup the database: `docker-compose run app rake db:setup`

6. To access the app, get the docker VM IP: `docker-machine ip <VM_NAME>` e.g. `192.168.99.100`. Then Finally, enter the following url into the browser of your choice: `http://192.168.99.100:3000`

### Gotchas

* Make sure that exited containers are deleted

When a docker container exists, the container is not deleted automatically. You can see all of the containers with ‘docker ps -a’ command. To clean up the exited containers, the command to use is as follows.

```
docker rm -v $(docker ps -a -q -f status=exited)
```

This will remove the exited containers. The -v flag is there to remove any containers that will no longer be needed. 

* Remove unwanted ‘dangling’ images. 

Docker keeps all of the images that you have used in the disk, even if those are not actively running. This is done so that it has the necessary images in the local ‘cache’.

```
docker rmi $(docker images -f "dangling=true" -q)
```
  