Welcome to the Mako-Vue wiki!

Please see the Table of Contents on the right to navigate through the various topics covered.

This wiki provides information regarding the unique aspects and patterns of this boilerplate. It is not intended to be a general guide for any of the dependencies (e.g. Mako, Vue.js, Inertia.js, inertia-mako, etc.), so please refer to their respective documentation for more comprehensive information on those technologies.

## Getting Started
To start a new project with Mako-Vue and do development using Docker, choose one of the following setup paths.

### Using the `setup.sh` script (recommended)

This path is best when you want to avoid installing Composer and Node.js/NPM on your host.

Prerequisites:

- [Docker](https://www.docker.com/get-started) with Compose support (`docker compose`)
- Permission to run Docker commands on your host
- [`mkcert`](https://github.com/FiloSottile/mkcert) installed and initialized with `mkcert -install` (for HTTPS certificate generation)

Steps:

1. Run the setup script from the directory where you want the new project folder created:
   ```bash
   curl -sLo /tmp/setup.sh https://raw.githubusercontent.com/inventor96/mako-vue/refs/heads/main/setup.sh && bash /tmp/setup.sh your-project-name
   ```
2. Change into the new project directory:
   ```bash
   cd your-project-name
   ```
3. Start the local environment:
   ```bash
   docker compose up
   ```
4. Open the app in your browser using the configured local domain from `.env`.

Notes:

- The script uses ephemeral containers to run `composer create-project`, `composer install`, post-create-project setup, `npm install`, and `npm run build`.
- If mkcert is missing or not configured, setup will still complete and print the mkcert command to run later.

### Using `composer` on the host

Use this path if your host already has compatible PHP/Composer and Node.js/NPM installed.

Prerequisites:

- [Docker](https://www.docker.com/get-started) with Compose support (`docker compose`)
- [Composer](https://getcomposer.org/)
- [Node.js and NPM](https://nodejs.org/)
- [`mkcert`](https://github.com/FiloSottile/mkcert) installed and initialized with `mkcert -install`

Steps:

1. Create the project and enter the directory:
   ```bash
   composer create-project inventor96/mako-vue your-project-name
   cd your-project-name
   ```
2. Install frontend dependencies and build assets:
   ```bash
   npm install
   npm run build
   ```
3. Start the local environment:
   ```bash
   docker compose up
   ```
4. Open the app in your browser using the configured local domain from `.env`.

## Setting Up an Existing Project
If you're setting up an existing Mako-Vue project on a new machine, choose one of the following setup paths after cloning the repository.

### Using the `setup.sh` script (recommended)

This path is best when you want to avoid installing Composer and Node.js/NPM on your host.

Prerequisites:

- [Docker](https://www.docker.com/get-started) with Compose support (`docker compose`)
- Permission to run Docker commands on your host
- [`mkcert`](https://github.com/FiloSottile/mkcert) installed and initialized with `mkcert -install` (for HTTPS certificate generation)

Steps:

1. Clone the repository and enter the project root:
   ```bash
   git clone <your-repo-url>
   cd <your-project-directory>
   ```
2. Run setup from the repository root:
   ```bash
   ./setup.sh
   ```
3. Start the local environment:
   ```bash
   docker compose up
   ```
4. Open the app in your browser using the configured local domain from `.env`.

Notes:

- In existing-project mode, the script runs `composer install`, `php app/reactor post-create-project`, `npm install`, and `npm run build` using ephemeral containers.
- If mkcert is missing or not configured, setup will still complete and print the mkcert command to run later.

### Using `composer` on the host

Use this path if your host already has compatible PHP/Composer and Node.js/NPM installed.

Prerequisites:

- [Docker](https://www.docker.com/get-started) with Compose support (`docker compose`)
- [Composer](https://getcomposer.org/)
- [Node.js and NPM](https://nodejs.org/)
- [`mkcert`](https://github.com/FiloSottile/mkcert) installed and initialized with `mkcert -install`

Steps:

1. Clone the repository and enter the project root:
   ```bash
   git clone <your-repo-url>
   cd <your-project-directory>
   ```
2. Install backend dependencies and run project initialization:
   ```bash
   composer install
   php app/reactor post-create-project
   ```
3. Install frontend dependencies and build assets:
   ```bash
   npm install
   npm run build
   ```
4. Start the local environment:
   ```bash
   docker compose up
   ```
5. Open the app in your browser using the configured local domain from `.env`.