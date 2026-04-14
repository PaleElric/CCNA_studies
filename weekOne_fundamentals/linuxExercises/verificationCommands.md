\## Basic Linux Commands



\### ***ip addr*** (ip address) or ***ip addr show*** ***<--*** It lists all assigned IP addresses (IPv4 and IPv6), subnet masks, and scope for each interface. An alternative and older command is the "ifconfig" command



\### ***ip addr \[add | del] 192.168.1.10/24 dev etho 0 <--*** it assigns a static IP address to an interface or delete it if set before



\### ***ip link*** or ***ip link show <--*** It displays all network interfaces, their state (UP/DOWN) and MAC addresses, it can also be used to bring interfaces up/down or change MAC addresses.



*### **ip link show dev {interface} <--*** works the same as the ip link show but specifically shows the interface mentioned 

\### ***ip link set dev {interface} \[down | up] <--*** the command toggles the network interface to down/up depending on the option specified in the command

\### ***ip -c link <--*** it displays the "link" information with coloured ouput 

