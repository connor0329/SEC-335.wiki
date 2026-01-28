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

* Error checking at the top for two arguments 
* Assigns the given arguments to the variables `$hostfile, $portfile`
* **Outer Loop** For loop that parses through each IP in the given `$hostfile`
* **Inner Loop** Nested for loop that parses through each tcp port in the given `$portfile`, to try against the specific IP we're on in the Outer loop
* Attempts to establish a TCP connection based on the given "IP Address" and "Port number" we are on in the loop
   * Redirects the errors using `>/dev/null`
* If the connection **Succeeds**, Creates the IP address we are on in the loop as a **Key**
   * Appends the open port to the IPs key in the array 


   
