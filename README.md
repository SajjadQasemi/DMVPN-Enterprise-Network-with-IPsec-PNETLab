# DMVPN-Enterprise-Network-with-IPsec-PNETLab
This project demonstrates a Dynamic Multipoint VPN (DMVPN) enterprise network implemented in PNETLab. The topology connects multiple branch sites to a central Hub through an ISP core, providing scalable, secure, and dynamic site-to-site connectivity.  The lab combines DMVPN Phase architecture, IPsec security, and dynamic routing
DMVPN Enterprise Network with IPsec – PNETLab
📌 Project Overview

This project demonstrates a Dynamic Multipoint VPN (DMVPN) enterprise network implemented in PNETLab. The topology connects multiple branch sites to a central Hub through an ISP core, providing scalable, secure, and dynamic site-to-site connectivity.

The lab combines DMVPN Phase architecture, IPsec security, and dynamic routing protocols to simulate a real-world large-scale enterprise WAN.

🧠 Network Architecture

DMVPN Hub-and-Spoke topology

Central Hub with multiple Spoke routers

ISP core used as the transport network

Overlay network built using GRE tunnels

IPsec used for encryption and authentication

This design allows dynamic spoke-to-spoke communication without permanent point-to-point tunnels.

🔐 DMVPN & Security Design
DMVPN Features

mGRE (Multipoint GRE) interfaces

NHRP for dynamic tunnel resolution

Dynamic tunnel creation between spokes

IPsec Parameters

ISAKMP/IKE with pre-shared authentication

AES encryption (128/256)

SHA hashing (SHA-1 / SHA-256)

ESP with integrity protection

🔁 Routing Protocols

Underlay Protocol: OSPF

Overlay Protocol: EIGRP (AS 100)

Dynamic routing ensures automatic route advertisement across all sites and supports scalable growth.

🧪 Verification & Testing

The following commands were used for validation:

show dmvpn

show ip nhrp

show crypto isakmp sa

show crypto ipsec sa

show ip route

End-to-end ping and traceroute

✔ Secure connectivity verified between all branch sites

🎯 Learning Objectives

Understand DMVPN architecture and operation

Configure mGRE, NHRP, and dynamic tunnels

Implement secure WAN using IPsec

Integrate dynamic routing over DMVPN

Practice enterprise-scale VPN design

🛠 Tools & Technologies

PNETLab

DMVPN (GRE, NHRP)

IPsec (IKE, ESP)

OSPF & EIGRP

Cisco IOS Routers

📂 Use Cases

Enterprise WAN simulations

Advanced VPN and security labs

Academic and training projects

Portfolio and scholarship submissions

👤 Author

Sajjad Qasemi
Network & IT Enthusiast
Enterprise VPN & WAN Labs – PNETLab

⭐ If you find this project useful, feel free to star the repository!![DMVPN project](https://github.com/user-attachments/assets/3677df7a-295b-46ea-b0ec-f459e059b427)
