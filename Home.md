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

### 3. Configure database user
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

After running certbot, change default (or any other name) site configuration to be like this:
```nginx
server {
    server_name billminder.com.br;

    root /var/www/html/billminder-app;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Optional: log files
    access_log /var/log/nginx/billminder_access.log;
    error_log  /var/log/nginx/billminder_error.log;

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/billminder.com.br/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/billminder.com.br/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

    location /api {
        proxy_pass         http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection keep-alive;
        proxy_set_header   Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
server {
    if ($host = billminder.com.br) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name billminder.com.br;
    return 404; # managed by Certbot


}
```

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