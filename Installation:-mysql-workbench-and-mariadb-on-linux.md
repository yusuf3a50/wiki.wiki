### Installation instructions for mysql-workbench and mariadb on linux


```
sudo apt update
sudo apt install mariadb-server

sudo snap install mysql-workbench-community
```

check the service is running:
`sudo service mariadb status`

enter into the mariadb console:
`sudo mariadb`
create a new user:
`MariaDB [(none)]> create user 'user'@'localhost' identified by 'pass_word';
`MariaDB [(none)]> exit`

Run workbench with:
`mysql-workbench-community`


