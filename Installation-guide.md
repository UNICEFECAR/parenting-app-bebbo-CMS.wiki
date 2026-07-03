### <a name="_30j0zll"></a>Objective
This document details the installation of the Bebbo CMS framework in a new environment. It is a semi-automated process, where components and features will be included in the package by default and content/data has to be added manually through the Drupal interfaces.


### <a name="_1fob9te"></a>Prerequisites

Before installing the Bebbo CMS application, ensure that you have the following software installed on your development machine:

- **DDEV with PHP 8.4 runtime**: The recommended local environment is [DDEV](https://docs.ddev.com/en/stable/). The project's committed `.ddev/config.yaml` already selects PHP 8.4, Apache-FPM and MariaDB 10.11 — no manual PHP configuration is needed.
  - **Windows**: Requires Windows 10/11 Pro, [WSL2](https://learn.microsoft.com/windows/wsl/install), [Docker Desktop](https://www.docker.com/products/docker-desktop/), [mkcert](https://github.com/FiloSottile/mkcert) and the [DDEV Windows prerequisites](https://docs.ddev.com/en/stable/users/install/ddev-installation/#windows). Install mkcert via Chocolatey (`choco install mkcert`) and trust certificates with `mkcert -install`.
  - **macOS**: Install [Homebrew](https://brew.sh/), [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or [Colima](https://docs.ddev.com/en/stable/users/install/docker-installation/#colima) on Apple Silicon), and mkcert (`brew install mkcert nss && mkcert -install`). Follow the [macOS DDEV guide](https://docs.ddev.com/en/stable/users/install/ddev-installation/#macos).
  - **Linux (Ubuntu/Debian)**: Install Docker Engine, Docker Compose, mkcert, and inotify tools per the [Linux setup guide](https://docs.ddev.com/en/stable/users/install/ddev-installation/#linux). For Ubuntu you can run `sudo apt install mkcert libnss3-tools` and then `mkcert -install`. Ensure your user is added to the `docker` group.
- **Composer**: [Composer Installation Guide](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx). Inside DDEV you can always use `ddev composer`, so a host install is optional.
- **Git**: Required to clone this repository.


### Configuration
After installing all the pre-requisites, follow the steps below to set up the Bebbo CMS:
For Windows users, before proceeding to the next step, run the following command:
```
git config --global core.longpaths true
```
1. Clone the repository from GitHub:
   ```
   git clone https://github.com/UNICEFECAR/parenting-app-bebbo-CMS
   cd parenting-app-bebbo-CMS
   ```
2. Start the existing DDEV environment (the `.ddev` directory is already committed):
   ```
   ddev start
   ```
   If you need to confirm URLs or container details, run `ddev describe`.
3. Install Composer dependencies inside the container:
   ```
   ddev composer install
   ```
4. Download the latest development database from the Acquia server and import it locally. If you do not have access to Acquia, you can download the latest development database dump from [here](https://drive.google.com/file/d/1SuBFYpNYARkHceyPoiLBWaa7zBAZfYsz/view).

   The development database is provided solely for local development and testing. It contains development content only and does **not** contain production personal data. It should never be used in production environments.
   ```
   ddev import-db --src=/path/to/bebbo.sql.gz
   ```
   For complete database setup, multisite configuration, and local environment instructions, see the [Runbook](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/RUNBOOK.md).
5. Import public files if required:
   ```
   ddev import-files --src=/path/to/files.tar.gz
   ```
6. Review or adjust database credentials and other overrides in `docroot/sites/default/settings.php` or a `settings.local.php` include if your environment requires it (DDEV auto-injects settings via `settings.ddev.php`).
7. If DDEV fails to start, inspect the container logs with:
   ```
   ddev logs
   ```

### Multisite note

Bebbo is a Drupal **multisite**: one codebase serves the default site plus six country sites (Bangladesh, Turkey, Ecuador, PK, Pacific Islands, Zimbabwe), each with its own database and local domain (for example `bangla.bebbo.app.ddev.site`). Per-site Drush commands use the committed aliases, e.g.:
```
ddev drush @ddev.bebbo status
ddev drush @ddev.bangladesh cr
```
The full site/alias map and per-site operational procedures are in [`docs/RUNBOOK.md`](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/RUNBOOK.md); environment details are in [`docs/ENVIRONMENTS.md`](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/ENVIRONMENTS.md).

### Run the Application
Launch the application in your browser to verify everything is set up correctly.
1. Start the container stack (`ddev start`) and open the site with `ddev launch`.
2. You can also list the site links with `ddev describe`. If running the installer from scratch, follow the standard Drupal steps (choose profile, enter DB credentials, etc.). When using the shared database dump this step is already completed—log in via `ddev drush uli`.
3. Complete any post-install configuration and confirm the Drupal homepage loads without errors. If you encounter startup issues, review logs via `ddev logs`.

### Local Configuration Management

All configuration synchronization is managed locally using Drush commands. Shared configuration lives in `config/sync/`; per-site overrides live in per-site folders (`config/bebbo/`, `config/bangla/`, …) managed by Config Split — see [`docs/CONFIGURATION.md`](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/CONFIGURATION.md).

#### Check Pending Configuration Changes
Shows differences between the active configuration (database) and the configuration files in the sync directory.
```
ddev drush config:status
```

#### Import Configuration (YAML → Database)

Use this when you need to apply configuration from `config/sync` into your local database:
```
ddev drush cim -y
ddev drush cr
```
#### Export Configuration (Database → YAML)

Use this when you make changes through the Drupal UI and need to update the configuration files:
```
ddev drush cex -y
ddev drush cr
```
