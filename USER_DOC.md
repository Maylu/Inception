
# User Documentation

This project aims to set up a service stack that allows a WordPress website to run using Docker Compose.

## Understanding the services provided by the stack

The stack consists of three services, each running in its own Docker container.

### NGINX

Free and open-source software that can act as:

- **Web server**: Designed to serve static files such as HTML, CSS, JavaScript and images.
- **Reverse proxy**: Receives client requests and forwards them to backend servers, hiding their internal details from clients.
- **Load balancer**: Distributes incoming traffic across multiple servers to prevent overloading a single server.
- **Content cache**: Temporarily stores responses to speed up page loading and reduce the number of requests sent to backend servers.

### MariaDB

An open-source relational database management system derived from MySQL. It is used to store and manage the data required by WordPress.

### WordPress

A free and open-source Content Management System (CMS) that allows users to create and manage websites, blogs and online stores.

## Accessing the website and the administration panel

- **Website**: https://gcamara.42.fr:443
- **Administration panel**: https://gcamara.42.fr:443/wp-admin

## Locating and managing credentials

The credentials are stored in two different locations:

- `srcs/.env`: Contains basic account and configuration information.
- `secrets/`: Contains passwords and other sensitive information.

These credentials must be configured before starting the containers.

For security reasons, make sure to use strong passwords and never share or publish these files on Git.

## Checking that the services are running correctly

To display all Docker containers, whether they are running or stopped:

```bash
docker ps -a
```

Alternatively, you can check the status of the services using Docker Compose:

```bash
docker compose -f srcs/docker-compose.yml ps
```

## Starting and stopping the project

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

**Warning:** Removing the volumes permanently deletes the persistent data stored in them, including the MariaDB database and WordPress files.
