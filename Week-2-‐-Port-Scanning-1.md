# Lab 

This lab explores TCP network scanning techniques at multiple levels. Starting with basic bash commands and the `/dev/tcp` pseudo-device, you'll manually craft TCP connections while observing the three-way handshake in Wireshark. You'll then build a custom bash port scanner that targets multiple hosts and ports, adding error handling and output formatting. Finally, you'll examine Nmap's scanning behavior - comparing default scans, single port scans, and privileged vs unprivileged execution - while analyzing the TCP flags and host discovery processes in packet captures. The goal is to understand how port scanning works under the hood, from raw TCP connections to automated scanning tools.


## Open a TCP connection to the IP 10.0.5.21 on port 80 that immediately closes

`bash -c "echo >/dev/tcp/10.0.5.21/80"`

Wireshark Capture

<img width="976" height="153" alt="image" src="https://github.com/user-attachments/assets/0c02e7ee-f269-4af4-bdf4-2a56b0f5ceeb" />

### What to look for

#### 3 Way Handshake

* Packet with `[SYN]` flag (host)
* Following packet with `[SYN,ACK]` (server)
* Following packet `[ACK]` flag (host)

#### Data Transfer (the push)

* Packets with `[PSH,ACK]` flags 
* May also see just `[ACK]` flags which are acknowledging the receipt

#### End of Connection

* Packet with `[FIN,ACK]` flags (one side saying "I'm done")
* Packet with `[ACK]` flag (acknowledging the FIN)
* Packet with `[FIN,ACK]` flags (other side saying "I'm done too")
* Final `[ACK]` packet (acknowledging the second FIN)

## Build a Custom Port Scanning Script 

<img width="460" height="272" alt="image" src="https://github.com/user-attachments/assets/97b2f19b-435f-4f72-9b00-3f320a21d947" />

Error Checking

* Error checking at the top for two arguments 

Defining Variables

* Assigns the given arguments to the variables `$hostfile, $portfile`

For Loop Used to retrieve the IP Address associated with their Open Ports

* **Outer Loop** For loop that parses through each IP in the given `$hostfile`
* **Inner Loop** Nested for loop that parses through each tcp port in the given `$portfile`, to try against the specific IP we're on in the Outer loop

Appending to "Results" Array using Key-Value 

* Attempts to establish a TCP connection based on the given "IP Address" and "Port number" we are on in the loop
   * Redirects the errors using `>/dev/null`
* If the connection **Succeeds**, Creates the IP address we are on in the loop as a **Key**
   * Appends the open port to the IPs **key** in the array as a `value`
   * An associative array (key-value) is declared at the top of the script to hold these "results"

Printing The IP Address with their Open Ports

* Declare the column structure for printing the results
* Loops through all **keys**(IP Addresses) in the "results" array 
* For each IP prints, the IP Address, a tab for spacing `/t`, then the open port numbers attached to that IP (key)


## Find the /dev/tcp/hostIP/TCPport file 

> [!NOTE]
This is a trick question `/dev/tcp` doesn't actually exists as a file or directory


`/dev/tcp` is a bash built-in feature, not a real file. It's sometimes called a "pseudo-device" because it acts like a device file, but it only exists inside bash itself.

* When bash sees a redirect to `/dev/tcp/HOST/PORT`, it intercepts it before the operating system even looks for the file
* Bash itself opens a TCP socket connection to that host and port
* This happens entirely within the bash process - no actual file is involved
* Shells (like sh, zsh without special config) don't have this feature, which is why you need bash -c in your script
   

## Run a nmap default scan against 10.0.5.31

`sudo nmap 10.0.5.31`

<img width="929" height="95" alt="image" src="https://github.com/user-attachments/assets/04a1e2b1-7060-453f-a058-0866d958d3cb" />

You will notice right away that the default nmap scan begins by an ICMP echo request, a SYN to 80 and 443 and an ICMP timestamp request.  It then SYN scans 1000 popular ports.

### Find two ports that are open from the 1000 SYN scans sent out

You are looking for responses from the server on the same target port that a SYN scan was sent out from

#### 1. Open Port (22)

<img width="939" height="48" alt="image" src="https://github.com/user-attachments/assets/1ecb9a34-e864-4400-b157-3cadaf1e86fd" />

#### 2. Open Port (3389)

<img width="975" height="82" alt="image" src="https://github.com/user-attachments/assets/b50c66ef-d432-49f3-adce-7cdba100f7cf" />


## Run a nmap scan against 10.0.5.31 on just port 3389 as a privileged (sudo) and unprivileged user (default)

### Sudo 

`sudo nmap 10.0.5.31 -p 3389`

<img width="967" height="116" alt="image" src="https://github.com/user-attachments/assets/3d5e3f7a-43d3-4550-b521-7fa6d16b9c3d" />

### Default User

`nmap 10.0.5.31 -p 3389`

<img width="973" height="48" alt="image" src="https://github.com/user-attachments/assets/f9588e63-7c7e-4da1-8c17-6f6e92f8ed1a" />

* The only difference I was able to notice is the source ports but nmap changes the source port be default
* The intended result for **sudo** is:
   * Sudo sends a SYN Scan (`[SYN]`, `[SYN,ACK]`, `[RST]`)
   * Sudo privileges allows nmap to craft raw packets 
   * 3 total packets
* The intended result for **default** is
   * Performs a TCP connect scan (Three way Handshake that closes with `[FIN]`)
   * 4-6 total packets
   * Default privileges does not allow nmap to craft raw packets

## Run an nmap scan against 10.0.5.31 using the `-Pn` flag on port 3389

`sudo nmap -Pn 10.0.5.31 -p 3389`

<img width="939" height="91" alt="image" src="https://github.com/user-attachments/assets/77635551-63d0-4f41-8691-628866652939" />

`-Pn` flag tells nmap to skip the host discovery 

* If you refer to [Default nmap scan](#run-a-nmap-default-scan-against-10.0.5.31) you'll see nmap by default sends a ICMP echo request, SYN to ports 80 and 443, and an ICMP timestamp request 
   * This is map checking "Is this host even alive"
* Running `nmap` with the `-Pn` flag skips all of those steps and goes right into scanning the specified port
