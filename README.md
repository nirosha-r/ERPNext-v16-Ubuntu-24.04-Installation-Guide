# ERPNext v16 Installation Guide for Ubuntu 24.04 LTS
A comprehensive, step-by-step guide for deploying ERPNext Version 16 on Ubuntu 24.04 LTS. This repository provides verified instructions for setting up the Frappe framework, managing Python 3.12/3.14 compatibility, and configuring essential dependencies like MariaDB, Redis, and Node.js for a stable production-ready environment.

**Looking for older versions?** See the previous guide: [nirosha-r/erpnext-ubuntu-installation-guide](https://github.com/nirosha-r/erpnext-ubuntu-installation-guide) (Supports Ubuntu 22.04).

## 1. System Update and Preparation

Ensure the system is fully updated and equipped with the necessary build tools and libraries.

```bash
sudo apt update -y && sudo apt upgrade -y
sudo apt install git curl wget build-essential python3-dev python3-pip python3-venv libffi-dev libssl-dev wkhtmltopdf xvfb libfontconfig libmariadb-dev redis-server cron -y

```


## 2. Install and enable MariaDB and Redis, which are required for the Frappe backend and task queuing.

```bash
# Install MariaDB
sudo apt install mariadb-server mariadb-client libmysqlclient-dev -y
sudo systemctl enable --now mariadb

# Install Redis
sudo apt install redis-server -y
sudo systemctl enable redis-server

```

## 3. Node.js and Asset Management

Install Node.js (Version 24.x) and the Yarn package manager to handle front-end asset compilation.

```bash
curl -fsSL [https://deb.nodesource.com/setup_24.x](https://deb.nodesource.com/setup_24.x) | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install -g yarn
sudo corepack enable

```

## 4. Python Version Management (3.12 vs 3.14)

> [!IMPORTANT]
> Ubuntu 24.04 comes with Python 3.12 by default. For ERPNext Version 16, utilizing Python 3.14 can improve performance, but you may need to switch between versions if you encounter compatibility issues during bench initialization.

**Installation:**

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.14 python3.14-venv python3.14-dev -y

```

**Configuring Alternatives:**
This allows you to switch the active `python3` command if you encounter `Traceback` errors:

```bash
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.12 1
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.14 2

# To switch versions manually:
sudo update-alternatives --config python3

```

## 5. Bench User and CLI Setup

For security, create a dedicated system user to manage the environment.

```bash
# Create the user
sudo adduser erp-user
sudo usermod -aG sudo erp-user
su - erp-user

# Install Frappe Bench via pipx
sudo apt install -y pipx
pipx ensurepath
source ~/.bashrc
pipx install frappe-bench --force

```

## 6. Initialize Bench and Install ERPNext

Initialize the bench directory with Version 16 and create your first site.

```bash
# Initialize Bench (Specifying Python 3.14)
bench init frappe-bench --frappe-branch version-16 --python python3.14
cd frappe-bench

# Create a new site
bench new-site your-domain.com

# Get and install ERPNext
bench get-app erpnext --branch version-16
bench --site your-domain.com install-app erpnext

```

## 7. Final Network Configuration

Set the default site and configure the firewall to allow traffic on the application port.

```bash
# Set default site
bench set-config -g default_site your-domain.com

# Open firewall port
sudo ufw allow 8000/tcp

# Start the bench
bench start

```

## 8. How to Access ERPNext
Browser Access: Open http://your-server-ip:8000


> [!IMPORTANT]
> Permissions: Never run bench commands as root. Always use the dedicated erp-user.  
> Security: Ensure you change the default MariaDB and Administrator passwords immediately after setup.
> Asset Compatibility: If the browser fails to load CSS/JS correctly, run the following command within the bench directory:
```bash
npx update-browserslist-db@latest
```
Maintained by Nirosha-R
