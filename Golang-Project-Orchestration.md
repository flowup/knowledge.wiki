## Initialization

All projects in Golang will use Docker as a development and production environments. There is a public FlowUp docker image (our own) which we use to develop. This image will be downloaded only once for all project operations. In case you need to extend the image, please talk to us first.

The image can be found [here](https://hub.docker.com/r/flowup/godev/).

### Makefile

```makefile
export ORGANIZATION=flowup
export PROJECT_NAME=goo
export ESCAPED_PROJECT_NAME=goo
export PROJECT_CMD_NAME=goo

export PROJECT_GOPATH=github.com/${ORGANIZATION}/${PROJECT_NAME}
export PROJECT_PATH=/go/src/${PROJECT_GOPATH}
export CMD_GOPATH=${PROJECT_GOPATH}/cmd/${PROJECT_CMD_NAME}

init:
	docker-compose up init

build:
	docker-compose build

dev:
	docker-compose up dev

lib:
	docker-compose up -d empty && docker exec ${ESCAPED_PROJECT_NAME}_empty_1 glide get --non-interactive $(LIB) && docker-compose stop empty

attach:
	docker-compose up -d empty && docker exec -it ${ESCAPED_PROJECT_NAME}_empty_1 /bin/bash && docker-compose stop empty

stop:
	docker-compose stop

clean:
	docker-compose down
```

#### 🐞  Error: Missing separator. Stop.

Makefile only supports tabs, not spaces. When this error occurs, use your IDE to convert indent from spaces to tabs.

### Dockerfile

```dockerfile
FROM golang

# Need this for dependency management
RUN curl https://glide.sh/get | sh

# Test watcher
RUN go get github.com/smartystreets/goconvey

# goconvey port
EXPOSE 8080
```

### docker-compose.yml

```yml
version: '2'
services:
  init:
    build: .
    image: ${ORGANIZATION}/${PROJECT_NAME}
    volumes:
     - .:${PROJECT_PATH}:Z
    working_dir: ${PROJECT_PATH}
    command: bash -c "glide init --non-interactive"
  dev:
    build: .
    image: ${ORGANIZATION}/${PROJECT_NAME}
    volumes:
     - .:${PROJECT_PATH}:Z
    working_dir: ${PROJECT_PATH}
    command: bash -c "glide install && go install ${CMD_GOPATH} && ${PROJECT_CMD_NAME}"
    ports:
      - 3000:3000
      - 3001:3001
      - 8080:8080
    links:
     - dev_db
  test-dev:
    build: .
    image: ${ORGANIZATION}/${PROJECT_NAME}
    volumes:
     - .:${PROJECT_PATH}:Z
    working_dir: ${PROJECT_PATH}
    command: bash -c ""
  empty:
    build: .
    image: ${ORGANIZATION}/${PROJECT_NAME}
    volumes:
     - .:${PROJECT_PATH}:Z
    working_dir: ${PROJECT_PATH}
    command: tail -f /dev/null
  dev_db:
    image: postgres
    container_name: ${PROJECT_NAME}_dev_db
    environment:
     - POSTGRES_USER=goo
     - POSTGRES_PASSWORD=goo
    ports:
     - 5432:5432
```

### CI configuration for OS projects: .travis.yml

This file will automatically test against 3 major Golang releases. It will also support Glide vendoring and create coverage reports for Coveralls

```yml
language: go
go:
  - 1.6
  - 1.7.x
  - master
install:
  - go get -v github.com/Masterminds/glide
  - cd $GOPATH/src/github.com/Masterminds/glide && git checkout f0314e471b505236db53f6bf114ca44d0e1b2989 && go install && cd -
  - glide install
  - go get golang.org/x/tools/cmd/cover
  - go get github.com/mattn/goveralls
script:
  - go test -v -covermode=count -coverprofile=coverage.out
  - $HOME/gopath/bin/goveralls -coverprofile=coverage.out -service=travis-ci -repotoken $COVERALLS_TOKEN
```

## Orchestration

### Initializing the project

This step should only be done once, when the project is created.

```bash
$ make init
```

### Development mode

This step can be executed every time you want to start developing the project. It automatically starts tests and re-execution when a file is saved.

> This is future feature. The project is only executed for now.

```bash
$ make dev
```

### Installing libraries

Libraries can be installed via docker by using the `lib` command. The library link will be passed directly into `glide get`.

```bash
$ # e.g. install the Echo framework
$ make lib LIB=github.com/labstack/echo
```

### Building docker images

Docker images for development should be automatically built. However, if you change `Dockerfile`, you need to manually rebuild the images.

```bash
$ make build
```

### Stopping the project after the development

```bash
$ make stop
```

### Cleaning the images created by the project

```bash
$ make clean
```

### Deploying project to server
Build all services:
```bash
$ make prod
```
Save image for each service into folder `prod`, push these images and configs to remote server(rsync/scp), and then load images to docker on remote server:
```bash
$ docker save -o filename organization/project:latest
$ rsync -a --progress prod user@server:/home/pathtoproject/.
$ docker load -i filename
```
After loading images, you can restart docker-compose:
```bash
$ docker-compose down
$ docker-compose up
```