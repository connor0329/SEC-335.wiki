# Lab

## Run nmap against 10.0.5.20 (DNS Server) in such a way that both tcp/53 and udp/53 are checked

```bash
sudo nmnap 10.0.5.20 -p 53 -sU -sT
```

* `-p` 53 specifies port 53
* `-sU` tells nmap to do a UDP scan
* `-sT` tells nmap to do a TCP connect scan

<img width="472" height="185" alt="image" src="https://github.com/user-attachments/assets/0c92dbc2-29a2-453e-bd37-c38e53edc0fe" />

## Run nslookup against 10.0.5.21 using the dns server 10.0.5.20 with Wireshark Capture

```bash
nslookup 10.0.5.21 10.0.5.20
```

<img width="499" height="238" alt="image" src="https://github.com/user-attachments/assets/91e05f4f-f838-4c6a-910f-2fe539e5901f" />

Uses the UDP Protocol to perform the nslookup using a specified DNS Server

## Figure out how to coax nslookup to use tcp and repeat the lookup

```bash
nslookup -vc 10.0.5.21 10.0.5.20
```

* `-vc` flag stands for "virtual circuit" and forces nslookup to use TCP instead of UDP for the DNS query.

<img width="1158" height="519" alt="image" src="https://github.com/user-attachments/assets/3db4f3dc-d0fa-4d11-8624-ae06861c3970" />

This is a demonstration of how much more efficient UDP is than TCP as TCP requires way more packets


## Repeat the Zone transfer from [[DNS Enumeration]] and Capture on Wireshark

```bash
dig axfr @nsztm.digi.ninja zonetransfer.me
```

<img width="1170" height="496" alt="image" src="https://github.com/user-attachments/assets/f0dc2751-022a-40c3-88f7-f39a9c4c7d9b" />

<img width="773" height="539" alt="image" src="https://github.com/user-attachments/assets/7b6a52bf-db53-469a-8c78-4129d0972b1c" />

Yes Zone Transfers uses TCP 


