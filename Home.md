Welcome to the Mako-Vue wiki!

Please see the Table of Contents on the right to navigate through the various topics covered.

This wiki provides information regarding the unique aspects and patterns of this boilerplate. It is not intended to be a general guide for any of the dependencies (e.g. Mako, Vue.js, Inertia.js, inertia-mako, etc.), so please refer to their respective documentation for more comprehensive information on those technologies.

## Getting Started
To start a new project with Mako-Vue, and doing development using Docker, you can follow these steps:

1. Check prerequisites:
   - Ensure you have [Docker](https://www.docker.com/get-started) and [Docker Compose](https://docs.docker.com/compose/install/) installed on your machine.
   - If you plan to use privileged ports (e.g. 80) on your host with the Docker setup, make sure you have the necessary permissions, or run Docker with elevated privileges.
   - Make sure you have Git installed to clone the repository.

1. Clone the repository:
   ```bash
   git clone https://github.com/inventor96/mako-vue.git
   cd mako-vue
   ```

1. Set up your Docker environment variables:  
   **Preferred:** Run the network setup script:
   ```bash
   ./docker/config_network.sh
   ```
   **Alternative:** Copy the `.env.example` file to `.env` and update the values as needed.

1. Run the development server:
   ```bash
   docker-compose up --build
   ```
   **Note:** You only need to run the `--build` flag the first time, or when you make changes to the Docker configuration.

1. Install the dependencies:
   ```bash
   composer install
   npm install
   ```

   If you want to use Docker for running these commands (eliminating the need for local installations), you can do so with:
   ```bash
   docker compose exec backend composer install
   docker compose exec frontend npm install
   ```

1. Access the application in your browser at `http://<your-domain>`.
