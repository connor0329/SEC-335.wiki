# Lab

This lab focuses on identifying live hosts on the target network 10.0.5.0/24 using different scanning methods. We start with basic ICMP ping requests captured in Wireshark to understand the underlying network traffic. Next, we create a bash script or one-liner to automate ping sweeps across a range of IP addresses (10.0.5.2-50), filtering the output to show only responsive hosts and saving results to a file. We then use fping, a specialized ping tool, to accomplish the same task more efficiently by leveraging its built-in range and reporting features. The lab progresses to nmap's host discovery functionality using the -sn switch, where we capture and analyze the traffic to compare the protocols and ports used versus simple ICMP pings. Finally, we script an nmap host discovery scan that outputs live hosts to a file, similar to our earlier ping and fping scripts

## Ping 10.0.5.21 and capture it on Wireshark

`ping 10.0.5.21`

### Deliverable 1.  Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.

<img width="587" height="249" alt="image" src="https://github.com/user-attachments/assets/75991705-b1b7-4cda-8d4b-2353635ba023" />


## Write either a bash script to ping ip's in the range of 10.0.5.2 - 10.0.5.50

Your script should output a list of "up ip addresses" into a file called sweep.txt

<img width="670" height="73" alt="image" src="https://github.com/user-attachments/assets/281d3c7a-f919-45f4-b974-4948a22ed797" />

* Pings every IP address within the 10.0.5.2-50 range just once 
* Looks for a successful ping denoted by a response containing "64 bytes from"
* Prints only the IP field of a successful response 
   * Cuts the ":" character attached 
* Appends each successful pings IP address to the "sweep.txt" file


## 