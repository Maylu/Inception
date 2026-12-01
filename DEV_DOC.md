
# Developer Documentation

This project aims to set up a service stack that allows a WordPress website to run using Docker Compose.

## Understanding the services provided by the stack

The stack consists of three services, each running in its own Docker container.

### NGINX

Free and open-source software that can act as:

- **Web server**: Designed to serve static files such as HTML, CSS, JavaScript and images.
- **Reverse proxy**: Receives client requests and forwards them to backend servers, hiding their internal details from clients.
- **Load balancer**: Distributes incoming traffic across multiple servers to prevent overloading a single server.
- **Content cache**: Temporarily stores frequently requested content to reduce response times and avoid unnecessary requests to backend servers.

### MariaDB

An open-source relational database management system derived from MySQL. It is used to store and manage the data required by WordPress.

### WordPress

A free and open-source Content Management System (CMS) that allows users to create and manage websites, blogs and online stores.

## Setting up the environment from scratch

### Prerequisites

- A virtual machine (4 GB RAM, 2 CPU cores, 20 GB of disk space, 2–4 GB of swap space).
- Docker with Docker Compose.
- make.
- git.

Once everything is installed, check that Docker is properly installed by checking its version.

### Configuration

- Set up the environment variables (in the `.env` file) and the passwords (using secrets).
- Configure the local DNS resolution by editing the `/etc/hosts` file so that the domain name (`gcamara.42.fr`) points to the local machine.

## Secrets

We use two types of configuration files: environment variables (`.env`) and secrets.

The `.env` file contains environment variables used to provide configuration information. These values are generally not highly sensitive, although sensitive information should never be stored there.

Secrets contain sensitive credentials, such as passwords. They are stored in separate text files and must never be committed to Git.

Create the secrets directory and the password files:

```bash
mkdir -p secrets
echo "PASSWORD_1" > secrets/password_1.txt
echo "PASSWORD_2" > secrets/password_2.txt
```

Restrict access to these files:

```bash
chmod 600 secrets/*
```

This ensures that only the file owner can read and modify the secrets.

When configured in Docker Compose, these secrets can be mounted into containers as read-only files, usually under `/run/secrets/`.

## Building and starting the project with Makefile and Docker Compose

To start the project:

```bash
make
```

This command runs Docker Compose, builds the required images if necessary, creates the containers and starts the services. It also creates the volumes defined in the Compose configuration if they do not already exist.

Here is a list of the other available `make` commands:

Build the images:

```bash
make build
```

Start the containers:

```bash
make up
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

**Note:** The exact behavior of these commands depends on how they are defined in the Makefile. In particular, removing volumes permanently deletes the persistent data stored in them.

## Managing containers and volumes

Here are some useful commands for managing containers and their volumes:

- Check the status of all containers:

```bash
docker ps -a
```

- Rebuild a specific service:

```bash
docker compose build NAME
```

- Execute a command inside a running container:

```bash
docker exec -it NAME bash
```

If Bash is not installed in the container, you can use `sh` instead.

- View container logs:

```bash
docker logs NAME
```

- List Docker volumes:

```bash
docker volume ls
```

## Where data is stored and how it persists

### Data storage locations

The data is stored on the host machine in the following directories:

- MariaDB data: `/home/gcamara/data/mariadb`
- WordPress files: `/home/gcamara/data/wordpress`

These directories are associated with the following Docker volumes:

- **Database files (tables)**: `srcs_mariadb` (`/home/gcamara/data/mariadb`)
- **WordPress files**: `srcs_wordpress` (`/home/gcamara/data/wordpress`)

These volumes are configured in the `docker-compose.yml` file using the `local` driver.

They allow data to persist even when containers are stopped, removed or recreated.

To permanently delete this data, the volumes must also be removed. This is usually done using:

```bash
docker compose down -v
```

Alternatively, you can use the `make fclean` command if it is configured to remove the volumes.

**Important:** `docker compose down` alone does not remove named volumes by default. It only removes the containers and networks created by Compose.

### Initialization

### NGINX

For NGINX, I create a Dockerfile in which I install NGINX and copy the configuration files required to set up the web server. The NGINX configuration listens on port **443 (HTTPS)**, enables SSL/TLS using a certificate and private key, and handles incoming HTTPS requests. It also configures **FastCGI** to forward PHP requests to the WordPress service through PHP-FPM on port **9000**. This allows NGINX to act as a gateway between clients and the WordPress backend.

I also create an entrypoint script that runs when the container starts. This script uses **OpenSSL** to generate a self-signed SSL certificate and its private key if they do not already exist. The certificate is then used by NGINX to establish encrypted HTTPS connections between the client and the server.

#### MariaDB

In the MariaDB Dockerfile, I install MariaDB and retrieve its default configuration file.

I then modify the configuration and create an `init_mariadb.sh` initialization script.

Both files are copied into the image:

- `50-server.cnf` contains the MariaDB server configuration for port **3306**.
- `init_mariadb.sh` initializes the database when the container starts.

The initialization script creates the WordPress database if it does not already exist, as well as the required database users and their permissions.

#### WordPress

I install the packages required to run WordPress and copy the `www.conf` configuration file, along with the `wp_init.sh` initialization script.

The `www.conf` file configures PHP-FPM, which is responsible for executing PHP scripts and expose port **9000**.

The `wp_init.sh` script handles the WordPress initialization process.

If the `wp-config.php` file does not exist, the script creates it and configures the connection between WordPress and the MariaDB database.

Once WP-CLI is available, the script can also create the administrator account and a regular user account if they do not already exist.

### Checking data persistence

To verify that the data is persistent:

1. Create a post on the WordPress website.
2. Remove the containers **without** deleting the volumes.
3. Restart the machine.
4. Run `make` again to rebuild and restart the project if necessary.
5. Check that the previously created post and other changes are still available.

If the data is still present, the volumes are working correctly and the data persists independently of the containers.

### Docker Network

All communication between the containers takes place through the `inception` bridge network.

This allows the services to communicate with each other using their Docker Compose service names, without exposing their internal ports to the host machine.

Only port **443 (HTTPS)** is published and accessible from the host machine.

NGINX acts as the entry point to the stack and forwards requests to the appropriate backend service.

MariaDB and WordPress are not directly exposed to the host through published ports.
