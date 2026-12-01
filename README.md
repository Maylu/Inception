
# README

*This project was created as part of the 42 curriculum by gcamara.*


## Description

Inception is a project designed to teach us how to use Docker. Docker is a platform that allows software to be deployed in containers.

Before going any further, let's define some terms that we will frequently encounter.

- **Container**: A lightweight, isolated virtual environment that contains an application and everything it needs to run.
- **Image**: A blueprint used to build an application that will run inside a container.
- **Dockerfile**: A file containing instructions used to build a Docker image.
- **Docker network**: A system that allows Docker containers to communicate with each other, with the host machine, and with the outside world (Internet).

## Virtual Machines vs Docker

| Feature | Virtual Machine | Docker |
| --- | --- | --- |
| Architecture | Full virtualization with a dedicated OS | Lightweight containers based on a shared OS kernel |
| Performance | Requires a complete OS startup, making it slower | Almost instantaneous startup |
| Resources | High resource consumption | Low resource consumption |
| Isolation | Strong isolation of hardware and the OS | Software-level isolation, but shares the host kernel |
| Portability | Less flexible | Lightweight images, making them highly portable |
| Security | Stronger isolation at the hardware and OS levels | Weaker isolation because the kernel is shared with the host |

## Secrets vs Environment Variables

An **environment variable** is a named value that the operating system makes available to processes. It is a convenient way to pass configuration information to another process.

A **secret** is a sensitive value that grants access to a resource and must remain confidential. It is often injected through temporary files or managed using a secrets management system.

In Docker, both are useful: environment variables are used to pass configuration values to containers, while secrets are designed to store and protect sensitive information.

## Docker Network vs Host Network

A **Docker network** allows containers to connect and communicate with each other within an isolated network, without requiring an external service.

On the other hand, **host networking** allows a container to share the host machine's network stack and network namespace.

## Docker Volumes vs Bind Mounts

These are two ways of storing and sharing persistent data between containers and the host machine, but they differ in how the data is managed and accessed.

A **Docker volume** is managed by Docker and is particularly suitable for persistent data storage. Volumes are easier to manage within the Docker environment.

| Feature | Bind Mounts | Docker Volumes |
| --- | --- | --- |
| Location | Anywhere on the host filesystem | Managed by Docker in its own storage directory |
| Path | Requires an absolute path on the host | Docker manages the storage path |
| Management | Directly managed through the host filesystem | Managed through the Docker CLI or API |
| Portability | Depends on the host's directory structure | More portable between environments |
| Sharing between containers | Can be shared, but depends on the host filesystem | Can easily be shared between containers |
| Data management | The user controls the host directory | Docker manages and creates the directories |
| Best suited for | Development and direct access to host files | Persistent storage and production environments |


## Instructions

Build the images and start the containers:

```bash
make
```

Stop the project:

```bash
make stop
```

Remove the project:

Without removing volumes:

```bash
make clean
```

Including volumes:

```bash
make fclean
```


## Resources

### Docker

https://docs.docker.com/engine/install/debian/

https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/

https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/secrets/

https://www.stephane-robert.info/docs/conteneurs/orchestrateurs/docker-compose/

https://docs.docker.com/compose/how-tos/networking/

### NGINX

https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/

https://nginx.org/en/docs/beginners_guide.html

https://www.datacamp.com/tutorial/nginx-docker

https://www.nicelydev.com/nginx

### MARIADB

https://mariadb.com/docs/server/server-management/automated-mariadb-deployment-and-administration/docker-and-mariadb/installing-and-using-mariadb-via-docker

https://dev.to/piteradyson/mariadb-docker-setup-running-mariadb-in-docker-containers-complete-guide-17ba

### WORDPRESS

https://make.wordpress.org/cli/handbook/guides/installing/

https://developer.wordpress.org/cli/commands/user/create/

https://acemindtech.com/how-to-set-up-wordpress-on-docker-for-local-development/

https://wpformation.com/wp-cli-guide-wordpress/


## AI Usage

I used AI to help me understand complex concepts, guide me through the project's architecture, and assist me with testing.
