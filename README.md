###### Devices: 2 Phones witch 2 switchs and 1 router

# 📞 VoIP Network Lab - Cisco Packet Tracer

## 📌 Overview
This project demonstrates the configuration of a basic VoIP (Voice over IP) network using Cisco Packet Tracer.

The topology includes:
- 1 Router
- 1 Switch
- 2 IP Phones

The goal is to enable communication between IP phones using Cisco Call Manager Express (CME).

---

## 🖧 Topology

Router → Switch → IP Phones

---

## ⚙️ Router Configuration

### Interface Configuration
```bash
interface FastEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
DHCP Configuration (Voice Network)
ip dhcp pool voice
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
option 150 ip 192.168.1.1
exit
Telephony Service (CME)
telephony-service
max-dn 5
max-ephones 5
ip source-address 192.168.1.1 port 2000
auto assign 1 to 5
auto assign 4 to 6
end
📞 Extension Configuration
ephone-dn 1
number 1001

ephone-dn 2
number 1002
🔌 Switch Configuration
Basic Layer 2 connectivity (no special configuration required).

✅ Results
IP Phones received IP addresses via DHCP

Extensions 1001 and 1002 were successfully registered

Communication between phones was successfully established

🧠 Key Concepts Learned
VoIP fundamentals

DHCP Option 150 (TFTP server for IP phones)

Cisco CME (Call Manager Express)

Auto assignment of extensions

Network topology design
