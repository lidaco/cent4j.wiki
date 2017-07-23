### Open Vpn

[from fedora website](https://fedoraproject.org/wiki/Openvpn)

[from digitalocean website](https://www.digitalocean.com/community/tutorials/how-to-setup-and-configure-an-openvpn-server-on-centos-7)

[from digitalocean website](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-ubuntu-16-04)


#### install openvpn
    sudo yum install openvpn
    sudo cp /usr/share/doc/openvpn-*/sample/sample-config-files/server.conf /etc/openvpn/
    sudo vim /etc/openvpn/server.conf

    =>dh dh2048.pem
    =>push "redirect-gateway def1 bypass-dhcp"
    =>push "dhcp-option DNS 8.8.8.8"
    =>push "dhcp-option DNS 8.8.4.4"
    =>user nobody
    =>group nobody

    sudo openvpn --genkey --secret /etc/openvpn/ta.key

#### install easy-rsa
    sudo yum install  easy-rsa
    mkdir -p /home/user/openvpn-ca/keys
    cp /usr/share/easy-rsa/2.0/* /home/user/openvpn-ca/
    cd /home/user/openvpn-ca
    cp openssl-1.0.0.cnf openssl.cnf
    vim ./vars

    =>export KEY_COUNTRY="US"
    =>export KEY_PROVINCE="NY"
    =>export KEY_CITY="New York"
    =>export KEY_ORG="DigitalOcean"
    =>export KEY_EMAIL="sammy@example.com"
    =>export KEY_OU="Community"
    =>export KEY_NAME="server"
    =>export KEY_CN=openvpn.example.com

    source ./vars
    ./clean-all
    ./build-ca
    ./build-key-server server
    ./build-dh
    sudo ln -s /home/user/openvpn-ca/keys/ca.crt /etc/openvpn/
    sudo ln -s /home/user/openvpn-ca/keys/server.crt /etc/openvpn/
    sudo ln -s /home/user/openvpn-ca/keys/server.key /etc/openvpn/
    sudo ln -s /home/user/openvpn-ca/keys/dh2048.pem /etc/openvpn/
    ./build-key client

#### disable selinux
    sudo vim /etc/sysconfig/selinux

#### enable portforwarding
    sudo sysctl -w net.ipv4.ip_forward=1
    sudo sysctl -a | grep "net.ipv4.ip_forward"

#### config firewalld
    firewall-cmd --add-service=openvpn
    firewall-cmd --direct --passthrough ipv4 -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
    sudo firewall-cmd --direct --passthrough ipv4 -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE


[fix bug](https://unix.stackexchange.com/questions/149144/configuring-openvpn-to-use-firewalld-instead-of-iptables-on-centos-7)

#### start open vpn
    sudo systemctl status openvpn@server

#### Client Sample
/usr/share/doc/openvpn-*/sample/sample-config-files/client.conf

    client
    
    ;dev tap
    dev tun
    
    ;proto tcp
    proto udp
    
    remote 192.168.1.1 1194
    resolv-retry infinite
    nobind
    persist-key
    persist-tun
    
    ca [inline]
    cert [inline]
    key [inline]
    
    verb 1
    keepalive 10 900
    inactive 3600
    comp-lzo
    
    <ca>
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
    </ca>
    <cert>
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
    </cert>
    <key>
    -----BEGIN RSA PRIVATE KEY-----
    ...
    -----END RSA PRIVATE KEY-----
    </key>