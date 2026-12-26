# Kioptrix-Level-1
Kioptrix Machine Pentest

## Setup
- Virtualbox auf Kali Linux Host
- Kioptrix Level 1 (Maschine von Vulnhub)
- Host-only-Netz 'vboxnet0', 192.168.56.0/24, DHCP aktiviert
- Warum Host-only? Die vulnerable VM ist nicht aus dem Heimnetz erreichbar.

## 1. Host finden
┌──(root㉿kali)-[~]
└─# nmap -sn 192.168.56.0/24    
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-26 16:02 CET
Nmap scan report for 192.168.56.100
Host is up (0.000033s latency).
MAC Address: 08:00:27:A5:7F:79 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Nmap scan report for 192.168.56.101
Host is up (0.00014s latency).
MAC Address: 08:00:27:63:95:EE (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Nmap scan report for 192.168.56.1
Host is up.
Nmap done: 256 IP addresses (3 hosts up) scanned in 3.92 seconds

"192.168.56.1" ist mein Kali Host (laut "ip a").
"192.168.56.100" ist der DHCP-Server (Standardadresse die VirtualBox ihm in diesem Netz gibt)
"192.168.56.101" ist Kioptrix


## 2. Enumeration
┌──(root㉿kali)-[~]
└─# nmap -sS -p- 192.168.56.101
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-26 16:10 CET
Nmap scan report for 192.168.56.101
Host is up (0.00039s latency).
Not shown: 65529 closed tcp ports (reset)
PORT      STATE SERVICE
22/tcp    open  ssh
80/tcp    open  http
111/tcp   open  rpcbind
139/tcp   open  netbios-ssn
443/tcp   open  https
32768/tcp open  filenet-tms
MAC Address: 08:00:27:63:95:EE (PCS Systemtechnik/Oracle VirtualBox virtual NIC)

Nmap done: 1 IP address (1 host up) scanned in 3.38 seconds

**Versionen abfragen**
Siehe: /scans/nmap1.txt

zu erkennen sind die Dienste:
- Apache httpd 1.3.20
- mod_ssl/2.8.4
- OpenSSL/0.9.6


## 3. Vulnerability Search
searchsploit mod_ssl 2.8.4

Exploit gefunden: unix/remote/21671.c

Es handelt sich um einen Remote Buffer Overflow (bekannt als "OpenFuck"). 
Beim SSLv2-Handshake schickt der Client einen Client Key an den Server. Der Server reserviert im Speicher einen puffer mit fester Größe. Durch einen Fehler in OpenSSL prüft der Server fehlerhaft, ob der geschickte Wert in den Puffer passt.

Wenn man mehr Daten schickt als im Puffer passen, laufen sie über das Ende hinaus und überschreiben den benachbarten Speicher. Somit kann man den Server dazu bringen, eigenen Maschinencode mit den Rechten des Apache-Prozesses auszuführen. Das nennt sich RCE (Remote Code Execution) 




