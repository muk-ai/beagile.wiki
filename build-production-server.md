## server setup

cloud: GCP  
os image: CentOS 7

### SELinux

/etc/selinux/config
```
SELINUX=disabled
```

### postgresql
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

### rbenv & ruby

rbenvは system wide install

```
sudo yum install git gcc gcc-c++ openssl-devel readline-devel bzip2
sudo git clone git://github.com/sstephenson/rbenv.git /usr/local/rbenv
sudo git clone git://github.com/sstephenson/ruby-build.git /usr/local/rbenv/plugins/ruby-build
```

rootで作業するので　sudoは省略
```
cat << 'EOS' > /etc/profile.d/rbenv.sh
export RBENV_ROOT="/usr/local/rbenv"
export PATH="${RBENV_ROOT}/bin:${PATH}"
eval "$(rbenv init --no-rehash -)"
EOS
sh /etc/profile.d/rbenv.sh # 最初の1回だけ
```


setup ruby
```
source /etc/profile.d/rbenv.sh
rbenv install 2.6.2
rbenv global 2.6.2
rbenv rehash
```

### nginx

```
yum install nginx
```

/etc/nginx/conf.d/beagile_api.conf
```
upstream beagile_api {
    server unix:/var/www/beagile_api/shared/tmp/sockets/puma.sock fail_timeout=0;
}

server {
    listen 80;
    server_name ${IPAddress}
    root /var/www/beagile_api/current/public;

    location ~ ^/assets/ {
      root /var/www/beagile_api/current/public;
    }

    try_files $uri/index.html $uri @beagile_api;

    location / {
        proxy_pass http://beagile_api;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 4G;
    keepalive_timeout 10;
}
```

```
sudo systemctl enable nginx
sudo systemctl start nginx
```

## create deploy user

```
useradd -s /bin/bash deploy
mkdir /var/www/
chown deploy:deploy /var/www/
```

`deploy` userでloginできるようにしておく
```
su - deploy
# ~/.ssh/authorized_keys 追記
# ~/.bashrcに `PATH=$PATH:/usr/pgsql-11/bin` を追加
```