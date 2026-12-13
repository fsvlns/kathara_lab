\# CNSA 2.0 Post-Quantum 802.1X Lab (Kathara)



Wired 802.1X network access control with FreeRADIUS, a MariaDB backend and post-quantum TLS 1.3, built in a Kathara lab.



\## Goal

Allow a client onto the network only after it authenticates through RADIUS (EAP-TTLS/PAP), protected by CNSA 2.0 post-quantum cryptography: ML-KEM-1024 (key exchange), ML-DSA-87 (certificates) and AES-256-GCM.



\## Topology

| Machine | Role |

|---|---|

| nacclient | 802.1X supplicant (wpa\_supplicant) |

| switch | Open vSwitch + hostapd, 802.1X authenticator |

| radius | FreeRADIUS 3 with SQL module |

| MariaDB (Docker) | User database (radcheck) |

| firewall | OpenWrt router, DHCP for VLANs |



\## How it works

1\. nacclient sends its identity and password through an EAP-TTLS tunnel (TLS 1.3).

2\. switch (hostapd) forwards the request to radius.

3\. radius checks the user in MariaDB and replies Access-Accept.

4\. The switch opens the port and the client gets an IP address by DHCP.



\## Expected result

`wpa\_cli -p /run/wpa\_supplicant -i eth0 status` shows:

wpa\_state=COMPLETED, EAP-TTLS, TLSv1.3, TLS\_AES\_256\_GCM\_SHA384, Phase2 PAP, suppPortStatus=Authorized.



\## Notes

Passwords, secrets and private keys are not included in this repository. Values marked `CHANGE\_ME` must be set before running the lab.

