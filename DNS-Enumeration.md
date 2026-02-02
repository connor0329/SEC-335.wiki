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

<img width="346" height="85" alt="image" src="https://github.com/user-attachments/assets/d71bc22b-79a0-48fb-94bd-58ecd07e4589" />

* This won't work because 10.0.5.20 is a secured DNS server