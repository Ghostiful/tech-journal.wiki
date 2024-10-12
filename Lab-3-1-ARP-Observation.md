* In this lab, I used wireshark in a Linux VM to test and observe ARP requests and responses.
* Commands - arp -d didn't work, and neither did sudo arp -d, but sudo ip -s -s neigh flush worked fine. 
* It was hard to find the right ARP since wireshark was also capturing ARP broadcasts from the default gateway constantly. This was only an issue on the lab computers, not on my laptop.