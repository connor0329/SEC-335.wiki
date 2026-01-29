# Lab

This lab focuses on identifying live hosts on the target network 10.0.5.0/24 using different scanning methods. We start with basic ICMP ping requests captured in Wireshark to understand the underlying network traffic. Next, we create a bash script or one-liner to automate ping sweeps across a range of IP addresses (10.0.5.2-50), filtering the output to show only responsive hosts and saving results to a file. We then use fping, a specialized ping tool, to accomplish the same task more efficiently by leveraging its built-in range and reporting features. The lab progresses to nmap's host discovery functionality using the -sn switch, where we capture and analyze the traffic to compare the protocols and ports used versus simple ICMP pings. Finally, we script an nmap host discovery scan that outputs live hosts to a file, similar to our earlier ping and fping scripts

## Ping 10.0.5.21 and capture it on Wireshark

`ping 10.0.5.21`

<img width="587" height="249" alt="image" src="https://github.com/user-attachments/assets/75991705-b1b7-4cda-8d4b-2353635ba023" />


## Write either a bash script to ping ip's in the range of 10.0.5.2 - 10.0.5.50

Your script should output a list of "up ip addresses" into a file called sweep.txt

<img width="670" height="73" alt="image" src="https://github.com/user-attachments/assets/281d3c7a-f919-45f4-b974-4948a22ed797" />

* Pings every IP address within the 10.0.5.2-50 range just once 
* Looks for a successful ping denoted by a response containing "64 bytes from"
* Prints only the IP field of a successful response 
   * Cuts the ":" character attached 
* Appends each successful pings IP address to the "sweep.txt" file


## Using fping Write either a bash script to ping ip's in the range of 10.0.5.2 - 10.0.5.50

Your script should output a list of "up ip addresses" into a file called sweep2.txt

<img width="402" height="28" alt="image" src="https://github.com/user-attachments/assets/bee84948-332c-4dbd-b253-9c4bb1ce9c11" />

* Using the `-g`, generate, flag pings IPs within the specified IP range
* Using the `-a`, alive, flag it will return only the IP addresses that respond
* Redirected the extra error messages to `/dev/null`

## Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up

Capture traffic on eth0 using Wireshark

`nmap -sn 10.0.5.21`

<img width="932" height="80" alt="image" src="https://github.com/user-attachments/assets/b2dfa2e5-9356-4a8a-b60c-095881462ba0" />

* nmap uses both IMCP (ping) and TCP protocols to try and get a response 
* nmap tries to initiate a TCP connection on port 443 and 80 from  
   * Port 80 and 443 are the HTTP & HTTPs ports for web servers which a firewall would be more likely to allow traffic to 
* If you get a response like a [RST] packet this confirms the host is ALIVE


## Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50

<img width="550" height="33" alt="image" src="https://github.com/user-attachments/assets/97f71d38-e8d2-4fdb-9982-fcdbfbb5c02c" />

<img width="203" height="152" alt="image" src="https://github.com/user-attachments/assets/6e63140d-675a-4eb6-961c-790487333bb7" />

* Reveals a hidden up machine "10.0.5.31" thanks to the use of TCP connections 

