## Quelques docs utiles:

[Comment autoriser les connexions distantes dans MySQL﻿ ou MariaDB ?](https://www.it-connect.fr/activer-les-connexions-a-distance-mysql/)

[Filtrage réseau et pare-feu avec Netfilter et NFtables](https://www.it-connect.fr/cours/filtrage-reseau-et-pare-feu-avec-netfilter-et-nftables/)

[Pare-feu : iptables ou netfilter ?](https://pled.fr/?p=19054)

https://www.youtube.com/watch?v=RCls9_0ZWhQ     

https://std.rocks/fr/gnulinux_nftables_setting.html

## Quelques commandes:

cat /etc/nftables.conf		# fichier de configuration

nft list tables				#liste les tables en cous

nft list ruleset				#liste les règles en cours

 nft flush ruleset			#supprime toutes les règles en cours

nft -f /etc/nftables.conf		#charge les tables à partir du fichier /etc/nftables.conf

systemctl enable nftables	#active nftables au démarrage   l'option --now évite de redémarrer  systemctl enable --now nftables

systemctl status nftables.service	#status

systemctl restart nftables.service	#restart

## Exemples de fichier /etc/nftables.conf

```
#!/usr/bin/nft -f

flush ruleset

# ----- IPv4 -----
table ip filter {
        chain INPUT {
                type filter hook input priority filter; policy accept;
                ip saddr 192.168.0.0/24 udp dport 137 counter packets 40 bytes 3528 accept comment "accept samba local network"
                ip saddr 192.168.0.0/24 udp dport 138 counter packets 16 bytes 3928 accept comment "accept samba local network"
                ip saddr 192.168.0.0/24 tcp dport 139 counter packets 0 bytes 0 accept comment "accept samba local network"
                ip saddr 192.168.0.0/24 tcp dport 445 counter packets 0 bytes 0 accept comment "accept samba local network"
                ip saddr 192.168.0.0/24 tcp dport 3306 counter packets 0 bytes 0 accept comment "accept mysql local network"
                udp dport 137 counter packets 0 bytes 0 drop comment "drop samba"
                udp dport 138 counter packets 0 bytes 0 drop comment "drop samba"
                tcp dport 139 counter packets 0 bytes 0 drop comment "drop samba"
                tcp dport 445 counter packets 0 bytes 0 drop comment "drop samba"
                tcp dport 3306 counter packets 0 bytes 0 drop comment "drop mysql"
        }
}

```







```
#!/usr/bin/nft -f

flush ruleset

# Add an ip table to allow only IPv4 traffic.
table ip filter {

  # We can do geolocation packet filtering in this table too.
  # Define empty set to store IPv4 country code specific address ranges.
  set geo-ip4 {
    type ipv4_addr
    flags interval
    # Elements for this set are defined in /etc/nftables/geo-nft/refill-sets.conf
  }

  chain input {
    type filter hook input priority 0; policy drop;

    # Accept incoming traffic from connections we originated.
    ct state established,related counter accept comment "Accept established and related traffic"

    # Accept localhost traffic.
    iif lo counter accept comment "Accept localhost traffic"

    # Drop invalid state packets.
    ct state invalid counter drop comment "Drop invalid state packets"

    # Accept SSH on port 22.
    tcp dport 22 counter accept comment "Accept SSH on port 22"

    # Accept LMS on port 9000.
     tcp dport 9000 counter accept comment "Accept LMS on port 9000"

    # Accept LMS on port 9090.
     tcp dport 9090 counter accept comment "Accept LMS on port 9090"

    # Accept LMS on port 3483.
     tcp dport 3483 counter accept comment "Accept LMS on port 3483"

    # Accept LMS on port 3483.
     udp dport 3483 counter accept comment "Accept LMS on port 3483"

    # Accept Printer on port 54921.
     tcp dport 54921 counter accept comment "Accept Printer on port 54921"

    # Accept Printer on port 631.
     tcp dport 631 counter accept comment "Accept Printer on port 631"
    
    # Accept Printer on port 54925.
      udp dport 54925 counter accept comment "Accept Printer on port 54925"

    # Accept SAMBA on port 137
     # udp dport 137 counter accept comment "Accept SAMBA on port 137"

    # Accept SAMBA on port 138
   #  udp dport 138 counter accept comment "Accept SAMBA on port 138"

    # Accept SAMBA on port 139
      tcp dport 139 counter accept comment "Accept SAMBA on port 139"

    # Accept SAMBA on port 445
      tcp dport 445 counter accept comment "Accept SAMBA on port 445"

    # Accept SAMBA on port 445
      udp dport 445 counter accept comment "Accept SAMBA on port 445"

    # Accept SAMBA on port 5353
    # udp dport 5353 counter accept comment "Accept SAMBA on port 5353"


    # Accept ICMP traffic.
    ip protocol icmp limit rate 5/second counter accept comment "Accept ICMP traffic"

    # Accept IGMP traffic.
    ip protocol igmp limit rate 5/second counter accept comment "Accept IGMP traffic"

    
    # Drop all other incoming traffic.
    counter drop comment "Drop all other incoming traffic"
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    counter drop comment "Drop forwarded packets since this isn't a router"
  }

  chain output {
    type filter hook output priority 0; policy accept;

    # Accept outgoing traffic to connections we originated.
    ct state established,related counter accept comment "Accept established and related traffic"

    # Accept localhost traffic.
    oif lo counter accept comment "Accept localhost traffic"

    # Drop invalid state packets.
    ct state invalid counter drop comment "Drop invalid state packets"

    # Allow new outgoing UDP and TCP packets to port 53 for DNS resolution during
    # testing. Enables URL's to resolve if you block traffic to your own country.
    meta l4proto { udp, tcp } @th,16,16 53 ct state new counter accept comment "Allow new DNS out"

    # Reject outgoing IPv4 packets to destination address ranges (elements) in the
    # geo-ip4 set. Outgoing packets are rejected rather than dropped to prevent
    # local apps and clients from having to wait for the connection to time out.
    ip daddr @geo-ip4 counter reject comment "Reject destination addresses in set geo-ip4"

    # Allow outgoing HTTP/HTTPS packets.
    meta l4proto { tcp, udp } @th,16,16 { 80, 443 } counter accept comment "Allow outgoing HTTP/HTTPS packets"

    # Accept all other outgoing traffic.
    counter accept comment "Accept all other outgoing traffic"
  }
}
```

