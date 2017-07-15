Welcome to the cent4j wiki!

### Install php7.1 centos 7.3 from remi:
rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum install yum-utils
yum update
yum-config-manager --enable remi-php71
sudo yum install php php-cli php-common php-gd php-mbstring php-mcrypt php-xml php-fpm
systemctl restart php-fpm

