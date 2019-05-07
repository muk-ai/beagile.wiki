## postgresql
install
```
sudo yum localinstall https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo yum install postgresql11-server \
postgresql11-contrib \
postgresql11-devel \
postgresql11-libs
```

initdb
```
sudo su - postgres
/usr/pgsql-11/bin/initdb -E UTF-8 --no-locale -D /var/lib/pgsql/11/data
exit
```

start
```
sudo systemctl start postgresql-11.service
sudo systemctl enable postgresql-11.service
```