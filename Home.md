# Billminder

## Setup and configuration on Linux VM
### Postgres
#### Installation
- `sudo apt-get update`
- `sudo apt install postgresql`
#### Configuration to allow remote connections
- `sudo vim /etc/postgresql/16/main/postgresql.conf`
- - Locate the line with "**listen_addresses**", uncomment and set as '*'
- `sudo vim /etc/postgresql/16/main/pg_hba.conf`
- - At the end of the file add -> `host    all     all     0.0.0.0/0       md5`  

Important: **_Verify that the security group on AWS/Azure has the port 5432 open_**