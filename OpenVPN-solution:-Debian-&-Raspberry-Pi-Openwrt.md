# Server

> root@:# apt-get install openvpn
> root@:# cp -r /usr/share/easy-rsa/ /etc/openvpn/
> root@:# mkdir /etc/openvpn/keys`
> root@:# vim /etc/openvpn/easy-rsa/vars
> root@:/etc/openvpn/easy-rsa# . ./vars
NOTE: If you run ./clean-all, I will be doing a rm -rf on /etc/openvpn/easy-rsa/keys
> root@:/etc/openvpn/easy-rsa# ./clean-all


Client