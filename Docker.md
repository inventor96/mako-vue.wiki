Docker is used to provide a consistent development and deployment environment for Mako-Vue applications. The Docker setup includes separate services for PHP, MariaDB, and Node/Vite, allowing for a modular and efficient architecture.

## Docker Services
- **PHP Service**: Runs the Mako application using PHP and Apache httpd. It is configured to work with Xdebug in a development environment.
- **MariaDB Service**: Provides a MySQL-compatible database for persistent storage.
- **Caddy Service**: HTTPS reverse proxy for PHP, Vite, Mailpit, and Adminer.
- **Node/Vite Service**: Handles the frontend build process using Vite, enabling fast development and hot module replacement.
- **Mailpit Service**: A local SMTP server for testing email functionality during development.
- **Adminer Service**: A lightweight database management tool for interacting with the MariaDB database. An auto-login feature is included for convenience in development.

## Development vs. Production
The Docker setup distinguishes between development and production environments using `docker-compose.override.yml`. This allows for different configurations and services to be used based on the environment. For example, development may include additional tools like Xdebug and Mailpit, while production focuses on performance and security. In a development environment, you can simply run `docker compose up` to start all services with the appropriate configurations. In production, you would run `docker compose -f docker-compose.yml up` to exclude development-specific services and settings.

## File Ownership and Permissions
To ensure seamless interaction between the host and container file systems in a development environment, the Docker setup includes mechanisms to handle file ownership and permissions. The PHP service runs with the same user ID as the host user, preventing permission issues when accessing files.

## Local Networking
The Docker configuration utilizes host networking to allow the use of local domain names for accessing the application. (e.g. `https://myapp.test`) This enables developers to work with familiar URLs without needing to configure port forwarding or reverse proxies. The setup also allows multiple Mako-Vue projects to run concurrently on the same host without port conflicts. This is achieved by leveraging separate loopback addresses and unique local domain names for each project.

To best configure the local networking, you should run the `php app/reactor post-create-project` command after creating a new project or cloning an existing one. This command will guide you through setting up a unique domain name, Xdebug port, and HTTPS certificate for your project, ensuring that it does not conflict with other Mako-Vue projects running on the same host (and hopefully avoid conflict with any other local web projects on your host).

## Privileged Ports
Caddy binds to ports 80 and 443 on the host by default. Since these are privileged ports (< 1024), you will need to make sure your host/environment/Docker is setup to allow such binding.