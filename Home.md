# Billminder

## Setup and configuration on Linux VM
## Postgres
#### Installation
```bash
sudo apt-get update
```
```bash
sudo apt install postgresql
```
#### Configuration to allow remote connections
```bash
sudo vim /etc/postgresql/16/main/postgresql.conf
```
Locate the line with "**listen_addresses**", uncomment and set as '*'
```bash
sudo vim /etc/postgresql/16/main/pg_hba.conf
```
At the end of the file add -> `host    all     all     0.0.0.0/0       md5`  

Important: **_Verify that the security group on AWS/Azure has the port 5432 open_**

#### Database user
```sql
CREATE ROLE billminder_user WITH 
LOGIN
PASSWORD '<password>'
CREATEDB;
```

## Nginx
```
sudo apt install nginx
```

TODO: Certbot installation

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