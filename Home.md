# Billminder

## Setup and configuration on Linux VM
## Postgres
### 1. Installation
```bash
sudo apt-get update
```
```bash
sudo apt install postgresql
```
### 2. Configure Postgres to allow remote connections
Execute:
```bash
sudo vim /etc/postgresql/16/main/postgresql.conf
```
Then locate the line with "**listen_addresses**", uncomment and set as '*'
```
listen_addresses = '*'                  # what IP address(es) to listen on;
```
And on pg_hba.conf:
```bash
sudo vim /etc/postgresql/16/main/pg_hba.conf
```
At the end of the file add -> `host    all     all     0.0.0.0/0       md5`  

### 3. Database user
Login with postgresql user:
```bash
sudo -u postgres psql
```
Then create the user:
```sql
CREATE ROLE billminder_user WITH 
LOGIN
PASSWORD '<password>'
CREATEDB;
```
Important: **_Verify that the security group on AWS/Azure has the port 5432 open_**

## Nginx
```
sudo apt install nginx
```

### Certbot installation
Instructions on https://certbot.eff.org/instructions?ws=nginx&os=snap

## Systemd service unit
```bash
sudo touch /etc/systemd/system/billminder-api.service
```
Add this configuration to the file created above:
```ini
[Unit]
Description=Billminder API
After=network.target

[Service]
WorkingDirectory=/var/www/billminder-api
ExecStart=/usr/bin/dotnet /var/www/billminder-api/publish/Paybills.API.dll
Restart=always
RestartSec=5
SyslogIdentifier=billminder-api
User=ubuntu
EnvironmentFile=/etc/billminder-api.env

[Install]
WantedBy=multi-user.target
```
Reload configuration
```
sudo systemctl daemon-reexec
```
View application logs
```
sudo journalctl -u billminder-api -f
```