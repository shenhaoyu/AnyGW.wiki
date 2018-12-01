# ufw
ufw allow ssh
ufw allow l2tp
ufw enable
root@cn2:/etc/ppp# vim /etc/ufw/before.rules 
root@cn2:~# vim /etc/default/ufw
DEFAULT_FORWARD_POLICY="ACCEPT"

# sysctl
vim /etc/sysctl.conf
sysctl - p

# xl2tpd
root@cn2:/etc/xl2tpd# cp xl2tpd.conf xl2tpd.conf.original
root@cn2:/etc/xl2tpd# cp /usr/share/doc/xl2tpd/examples/xl2tpd.conf ./
vim xl2tpd.conf
root@cn2:/etc/ppp# cp /usr/share/doc/xl2tpd/examples/ppp-options.xl2tpd ./
vim ppp-options.xl2tpd
vim chap-secrets
