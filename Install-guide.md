## Install Laravel dependencies
```
apt-get install -y software-properties-common && \
LC_ALL=C.UTF-8 add-apt-repository ppa:ondrej/php && apt-get update && apt-get install -y \
curl acl git unzip gcc make libpng-dev \
apache2 libapache2-mod-php7.2 php7.2 php7.2-xml php7.2-gd php7.2-opcache php7.2-mbstring \
php7.2-mysql php7.2-tidy php7.2-curl php7.2-sqlite3 php7.2-xdebug \
gnupg2 mysql-server && curl -sL https://deb.nodesource.com/setup_10.x | bash -  && \
apt-get install -y nodejs && \
curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer && \
a2enmod rewrite expires
```

## Install Syncthing
```
curl -s https://syncthing.net/release-key.txt | apt-key add - && \
echo "deb https://apt.syncthing.net/ syncthing stable" | tee /etc/apt/sources.list.d/syncthing.list && \
apt-get update && apt-get install -y syncthing
```

## Install Seencthing

```
composer create-project terzinnorbert/seencthing
cd seencthing
```

Modify .env file, like database connection

### Deploy

```
composer deploy
```

## Apache

Create seencthing.conf in /etc/apache2/sites-available
```
<VirtualHost *:80>
    ServerName seencthing.local
    ServerAlias www.seencthing.local

    DocumentRoot /installed/seencthing/path/public
    <Directory /installed/seencthing/path/public>
    # enable the .htaccess rewrites
    AllowOverride All
    Require all granted
    </Directory>

    ErrorLog /var/log/apache2/seencthing_error.log
    CustomLog /var/log/apache2/seencthing_access.log combined
</VirtualHost>
```
Modify the _/installed/seencthing/path_ path

### Enable config and restart
```
sudo a2ensite seencthing.conf
sudo service apache2 restart
```

## Supervisor

Add background processes to /etc/supervisor/supervisor.conf:
```
[program:syncthing_start]
directory=/installed/seencthing/path
user=www-data
command=php /installed/seencthing/path/artisan syncthing:start
stopasgroup=true
killasgroup=true
environment = STNORESTART="1", HOME="/installed/seencthing/path/storage/share", STNODEFAULTFOLDER="1"

[program:syncthing_event]
user=www-data
command=php /installed/seencthing/path/artisan syncthing:event
```
Modify the _user_ and _/installed/seencthing/path_ contents

### Update and start processes
```
sudo supervisorctl reread
sudo supervisorctl reload
```

## Crontab

Add scheduler to crontab
```
* * * * * php /installed/seencthing/path/artisan schedule:run >> /dev/null 2>&1
```
Modify the _/installed/seencthing/path_ path
