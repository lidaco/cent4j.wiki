Welcome to the cent4j wiki!

### After install
    yum update
    rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
    yum update
    yum install bash-completion-extras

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

### Install php7.1 centos 7.3 from remi:
    rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
    yum install yum-utils
    yum update
    yum-config-manager --enable remi-php71
    sudo yum install php php-cli php-common php-gd php-mbstring php-mcrypt php-xml php-fpm
    systemctl restart php-fpm

