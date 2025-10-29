Welcome to the Mako-Vue wiki!

Please see the Table of Contents on the right to navigate through the various topics covered.

This wiki provides information regarding the unique aspects and patterns of this boilerplate. It is not intended to be a general guide for any of the dependencies (e.g. Mako, Vue.js, Inertia.js, inertia-mako, etc.), so please refer to their respective documentation for more comprehensive information on those technologies.

## Getting Started
To start a new project with Mako-Vue, and doing development using Docker, you can follow these steps:

1. Check prerequisites:
   - Ensure you have [Docker](https://www.docker.com/get-started) and [Docker Compose](https://docs.docker.com/compose/install/) installed on your machine.
   - If you plan to use privileged ports (e.g. 80) on your host with the Docker setup, make sure you have the necessary permissions, or run Docker with elevated privileges.
   - Make sure you have Composer and NPM installed to create the project. (See below if you don't have one or both on your host.)

1. Create the project:
   ```bash
   composer create-project inventor96/mako-vue your-project-name
   cd your-project-name
   ```

   This will create a new directory named `your-project-name` with the Mako-Vue boilerplate set up. Composer will automatically run the post-create-project scripts to generate some initial configuration values, and to prompt you to run the Docker network setup script.

1. Install Node.js dependencies:
   ```bash
   npm install
   ```

1. Run the development server:
   ```bash
   docker-compose up --build
   ```

1. Access the application in your browser at `http://<your-domain>`.

### Alternatives
#### No Composer on Host
If you don't have Composer installed on your host machine, you can still create a new project with the following steps:

1. Check prerequisites as described above, with the exception of Composer.

1. Download the Mako-Vue boilerplate as a ZIP file from the [latest release on GitHub](https://github.com/inventor96/mako-vue/releases).  
   **OR**  
   Clone the repository using Git and remove the boilerplate Git history:
   ```bash
   git clone https://github.com/inventor96/mako-vue.git your-project-name
   cd your-project-name
   rm -rf .git
   ```

1. Run the `./docker/config_network.sh` script to set up the Docker network and domain name.

1. Inside Docker, install the Composer dependencies, and run the post-create-project scripts:
   ```bash
   docker compose exec backend composer install
   docker compose exec backend composer run-script post-create-project-cmd
   ```

#### No NPM on Host
If you don't have NPM installed on your host machine, you can install the Node.js dependencies inside the Docker container:
```bash
docker compose exec frontend npm install
```