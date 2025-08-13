# DataBase Performance Test 🐬⛁

---

This project was created for the performance test of Module 4, **Databases**. It is designed to handle data related to **invoices, clients, and transactions.**

It manages 3 entities **(tables)**:

- **Clients**
- **Invoices**
- **Transactions**

Each entity has its own .csv file, allowing the data to be loaded into the relational database created with **MySQL** using a **JavaScript script.** The script is customized for each file to ensure field compatibility and correct data typing.

---

## Instructions to Run the Project

### Required Dependencies

- **Node.js**
- **Nvm**
- **Npm**
- **Docker (if running a container to host on localhost)**
- **A database viewer, such as SQLite Browser, to easily visualize the data**
- **A database manager, such as Dbeaver**

### Installation Steps

- **Install NVM, Node.js, and npm**

```bash
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js & npm:
nvm install --lts

# Verify the Node.js version:
node -v # Should print "v22.18.0".
nvm current # Should print "v22.18.0".

# Verify npm version:
npm -v # Should print "10.9.3".

```

- **Install Docker**

```bash
# Install required dependencies
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

# Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add the Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package index and install Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker --version
docker-compose --version

# (Optional) Add your user to the docker group to run commands without sudo
sudo usermod -aG docker $USER
# Close and reopen your terminal for the change to take effect   
```

- **Install SQLite Browser (Database Viewer)**

```bash
sudo apt install sqlitebrowser -y   
```

```bash
# Update system and install required dependencies
sudo apt update && sudo apt install -y wget gpg

# Download and add DBeaver's official GPG key
wget -qO - https://dbeaver.io/debs/dbeaver.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/dbeaver.gpg

# Add the official DBeaver CE repository
echo "deb [signed-by=/usr/share/keyrings/dbeaver.gpg] https://dbeaver.io/debs/dbeaver-ce /" | sudo tee /etc/apt/sources.list.d/dbeaver.list

# Update package index
sudo apt update

# Install DBeaver Community Edition
sudo apt install -y dbeaver-ce

# Verify installation (optional)
dbeaver --version

# (Optional) Launch DBeaver
dbeaver &   
```

- **Once the above steps are completed, proceed with the 3 most important steps**

You must execute the script named test.sql in a database management tool such as DBeaver. This script creates the database, uses it, and creates the required tables.

Next, install the project dependencies by running the following command in the terminal:

```bash
npm i express mysql2 csv-parser cors multer
```

This command installs the necessary dependencies for the project to run properly.

Afterward, execute the server.js script located in the /backend/src folder. This script initializes the server and sets up the API endpoints:

```bash
node backend/src/server.js
```

Finally, to view the frontend of the application, it is recommended to use the Live Server extension (available in editors like VS Code) to serve and preview the frontend locally.
