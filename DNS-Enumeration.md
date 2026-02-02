# Lab


## Create a script to scan against 10.0.5.0/24, targeting the TCP port associated with DNS (53)

Revise your `portscanner.sh` script found in [[1. Port Scanning]]

<img width="668" height="358" alt="image" src="https://github.com/user-attachments/assets/62b62338-4e0b-40b2-85c6-a0c87e6f0284" />

* Changed the arguments to accept a range of IP's and one singular port
* For loop that parses through .1-254 in the last octet of the specified range 

<img width="311" height="65" alt="image" src="https://github.com/user-attachments/assets/ab52a2ac-165d-488c-9e50-60dd700c71d2" />
