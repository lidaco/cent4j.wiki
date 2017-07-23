Welcome to the cent4j wiki!

### After install
    yum update
    rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
    yum update
    yum install bash-completion-extras

### Install Tools
    pip3 install youtube-dl
    pip3 install speedtest-cli
    pip2 install gplaycli

### Install nginx centos 7.3 official:
[from nginx website](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/)

    vim /etc/yum.repos.d/nginx.repo

    [nginx]
    name=nginx repo
    baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
    gpgcheck=0
    enabled=1

    yum update
    yum install nginx

### Install Anaconda
[from official website](https://www.continuum.io/downloads#linux)

    wget https://repo.continuum.io/archive/Anaconda3-4.4.0-Linux-ppc64le.sh
    bash Anaconda3-4.4.0-Linux-x86_64.sh 

### Install php7.1 centos 7.3 from remi:
    rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
    yum install yum-utils
    yum update
    yum-config-manager --enable remi-php71
    sudo yum install php php-cli php-common php-gd php-mbstring php-mcrypt php-xml php-fpm
    systemctl restart php-fpm

### Install Composer
[from official website](https://getcomposer.org/download/)

    php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
    php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
    php composer-setup.php
    php -r "unlink('composer-setup.php');"