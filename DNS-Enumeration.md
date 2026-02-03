# Lab


## Create a script to scan against 10.0.5.0/24, targeting the TCP port associated with DNS (53)

Revise your `portscanner.sh` script found in [[1. Port Scanning]]

<img width="645" height="358" alt="image" src="https://github.com/user-attachments/assets/95c01370-4efe-4846-a378-374b5cfedc05" />

* Changed the arguments to accept a range of IP's and one singular port
* For loop that parses through .1-254 in the last octet of the specified range 
* Highlighted areas are the revised code

<img width="311" height="65" alt="image" src="https://github.com/user-attachments/assets/ab52a2ac-165d-488c-9e50-60dd700c71d2" />

## DNS Reverse Lookup

A DNS reverse lookup takes an IP address and returns the associated domain name (the opposite of a normal DNS lookup, which takes a domain name and returns an IP address)

### Attempt a Zone Transfer 

A DNS zone transfer is when a DNS server copies its entire database of domain records to another DNS server, typically used for backup/redundancy but can be exploited by attackers to map out an organization's entire network infrastructure.

```bash
dig axfr 10.0.5.20
```

* `dig` = Domain Information Groper - it's a DNS lookup tool (like nslookup or host, but more powerful)   
* `axfr` = This is the query type - it stands for "Asynchronous Full Transfer" (also called a zone transfer)   
* `10.0.5.20` = The DNS server you're querying

<img width="346" height="85" alt="image" src="https://github.com/user-attachments/assets/d71bc22b-79a0-48fb-94bd-58ecd07e4589" />

* This won't work because 10.0.5.20 is a secured DNS server


### Try a reverse lookup

We can force nslookup to use a specific dns server (10.0.5.20) to lookup a host (10.0.5.21)

`nslookup 10.0.5.21 10.0.5.20`

<img width="348" height="39" alt="image" src="https://github.com/user-attachments/assets/4a848dce-850f-4c41-b43e-17c278cc3437" />


###  Write a script that takes a network prefix and a specific dns server in which to perform a lookup

<img width="417" height="160" alt="image" src="https://github.com/user-attachments/assets/6a5930b8-e3c4-4305-9e7f-54c633c3ef05" />

* Error checking for two arguments
* Assigning those arguments variables
* For loop to parse through .1-254 in the specified IP range 
* Uses grep to only output the successful reverse lookups

<img width="413" height="227" alt="image" src="https://github.com/user-attachments/assets/f30e4cfd-44ec-4574-b619-872229a4489f" />


## Use nmap to find your DNS servers

Figure out how to:

* Skip host discovery - `-Pn`
* Use a grepable output to send results to dns-servers2.txt - `-oG` 
* Only scan for a single tcp port across 10.0.5.0/24 - `-p 53`
* Only report open ports - `--open`

```bash
sudo nmap -Pn 10.0.5.1-254 -p 53 --open -oG dns-servers.txt
```

## Reverse Lookup using nmap

```bash
sudo nmap -sL 10.0.5.1-254 --dns-server 10.0.5.20 | awk '$5 !~ /^[0-9]/'
```

- `$5` = the 5th field (word) in each line
- `!~` = does NOT match
- `/^[0-9]/` = a pattern that starts with a number (0-9)

<img width="585" height="257" alt="image" src="https://github.com/user-attachments/assets/93358fdd-cda8-4275-a906-6276c03da22d" />

## Zone Transfer

Refer to the following site:  [Zone Transfer Documentation](https://digi.ninja/projects/zonetransferme.php), the documentation is simply outstanding.

### Finding the DNS Server

```bash
dig @8.8.8.8 +short NS zonetransfer.me
```

* `@8.8.8.8` = The @ symbol tells dig which DNS server to query. In this case, 8.8.8.8 is Google's public DNS server.
* `+short` = This flag tells dig to give you a short, clean answer - just the results without all the extra information dig normally includes 
* `NS` = This is the record type you're looking up. NS stands for "Name Server" - it tells you which DNS servers are authoritative for a domain.
* `zonetransfer.me` = The domain you're looking up

<img width="325" height="68" alt="image" src="https://github.com/user-attachments/assets/21db566e-2d5a-435b-b7ac-1b9bdcd4a297" />


### Perform a Zone Transfer on both name servers 

```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
dig axfr @nsztm2.digi.ninja zonetransfer.me > zt.txt
```

#### Parse those files to have readable output

```bash
cat zt.txt | awk '$4 == "A" {print $1, $5}' | grep -v ";"
```

* Uses awk to print lines that's 4th field is exactly `A`
* The `A` record type maps hostnames to IPs

<img width="464" height="420" alt="image" src="https://github.com/user-attachments/assets/560f19da-b92e-47fc-8459-475f41c978d0" />
