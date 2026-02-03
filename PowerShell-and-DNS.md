# Lab


## Write a one-liner that asks the DNS Server on 192.168.4.4 to resolve the IP Address 192.168.3.100

```bash
Resolve-DnsName -DnsOnly 192.168.3.100 -Server 192.168.4.4 -ErrorAction Ignore
```

<img width="736" height="91" alt="image" src="https://github.com/user-attachments/assets/c7a6a41f-f38d-42b4-ae46-6e76725dfce3" />

It turns out this is the instructor's PC in FOSTER 202

## Extend that one-liner to create a PowerShell script that takes a network prefix and the dns server to use

<img width="728" height="458" alt="image" src="https://github.com/user-attachments/assets/a3c5905a-ca9a-4161-baf5-9feaad63adb5" />

* Error checking to make sure the user gives 2 arguments
* Variables attached to the user given arguments
* For loop that goes through each IP .1-254 in the given range
* Runs the above one liner for each IP were on against the user given DNS Server
* Formats the output to only show IPs and they're associated NameHosts' (How this works below)
   * `@{Name='IP'; Expression={...}}` creates a calculated property called "IP"
   * `$_.Name` refers to the current object's Name field
   * `.Split('.')` splits the string by dots into an array
   * `[3,2,1,0]` selects array elements in reverse order (reverses the octets)
   * `-join '.'` joins them back together with dots
   * This is needed because in the original output the IPs are in reverse

<img width="475" height="512" alt="image" src="https://github.com/user-attachments/assets/05208adb-aa36-47e3-8e95-9e9958252ce0" />
