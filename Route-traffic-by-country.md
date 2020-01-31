# Route traffic by country

First of all, the following method is not yet automatized, it will allow you to rout chinese traffic throught VPN using  OpenWrt router and ipset. I find this method is much more elegant. 

Download APNIC IP ranges
> root@OpenWrt:~# wget http://ftp.apnic.net/stats/apnic/delegated-apnic-latest 

Select Chinese IPs
> root@OpenWrt:~# cat delegated-apnic-latest | awk -F '|' '/CN/&&/ipv4/ {print $4 "/" 32-log($5)/log(2)}' | cat > chinaip 

Create a new IPs list
> root@OpenWrt:~# ipset create chinaip hash:net --hashsize 20000

Put all Chinese IPs in the list
> root@OpenWrt:~# cat chinaip | awk '{system("ipset add chinaip " $1)}' 

Mark the traffic in the ipset list
> root@OpenWrt:~# iptables -I PREROUTING -t mangle -m set --match-set chinaip dst -j MARK --set-mark 1

Route marked traffic with table 100 into VPN interface
> root@OpenWrt:~# ip rule add prio 100 fwmark 1 lookup 100 
> root@OpenWrt:~# ip route add table 100 default dev l2tp-anygwcn2


When you
