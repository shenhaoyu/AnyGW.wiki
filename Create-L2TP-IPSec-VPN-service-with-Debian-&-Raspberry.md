The objective of this tutorial is to create L2TP/IPSec service with Debian server and Raspberry client (iPad and Android clients are also tested). Some performance optimization was necessary to achieve 720P video acceptable experience cross country. 

## Debian Server

Install necessary packages\
`apt-get install xl2tpd strongswan ufw`

* ### IPSec service config using strongswan
**/etc/ipsec.conf**
`conn anygw
        dpdaction=clear
        authby=secret
        auto=add
        keyingtries=3
        ikelifetime=8h
        keylife=1h
        ike=aes256-sha1,aes128-sha1,3des-sha1
        esp=aes256-sha1,aes128-sha1,3des-sha1
        type=transport
        left=<domain name>
        leftprotoport=17/1701
        right=%any
        rightprotoport=17/%any`

**/etc/ipsec.secrets**
`<local ip> %any : PSK "anygw"`



* ### L2TP+PPP service config using xl2tpd/pptpd
* ### Firewall config using ufw
**/etc/ufw/before.rules**
`# NAT table rule`
`*nat`
`:POSTROUTING ACCEPT [0:0]`
`# Allow forward traffic to eth0 `
`-A POSTROUTING -s 192.168.9.0/24 -o eth0 -j MASQUERADE`
`# Process the NAT table rules`
`COMMIT`

`# Mangle MTU for VPN Performance`
`*mangle`
`-A FORWARD -o eth0 -p tcp -m tcp --tcp-flags SYN,RST SYN -m tcpmss --mss 1361:1536 -j TCPMSS --set-mss 1360`
`COMMIT`

**/etc/ufw/sysctl.conf**
`net/ipv4/ip_forward=1`

**# service ufw restart**

## Raspberry Client
* ### Raspbian wifi setup
* ### Raspbian L2TP/IPSec client setup

## Traffic optimization


