tags: #openwrt #networking  #firewall #vlan

# Problem
Most common router hardware provided by ISPs doesn't offer e a secure way of how each device behave. It also track what users do on the internet through a default DNS that can't be changed on the router settings.

# What I did
- Added a secure device running **OpenWrt** to provide transparent setting on how the network should behaves.
- Separate main devices and IoT devices that have higher security risk with VLAN.
- Added **firewall rules** so IoT devices can only reach the one service they need.
- Replaced the ISP's DNS with my own **Pi-hole** server.

# Tools
OpenWrt · VLAN · Firewall rules · Pi-hole
# Result
The diagrams below show how the network changed.

**Before:** one flat network, with every device able to reach every other device.

```mermaid
flowchart TB

subgraph flat["Single network"]
	laptop[Laptop]
	phone[Phone]
	tv[Smart TV]
	iot[Smart bulbs,<br/>Sensors]
end

flat --> isp

isp["ISP router<br/>DNS locked to ISP"]--> internet((Internet))
```

**After:** IoT devices are isolated, and every DNS lookup goes through Pi-hole first.

```mermaid
flowchart TB
    subgraph main["Main network"]
        laptop[Laptop]
        phone[Phone]
        ha[Home Assistant]
    end
    subgraph iot["IoT VLAN (isolated)"]
        tv[Smart TV]
        sensor[Smart Bulb,<br/>Sensors]
    end
    laptop -.->|DNS| pihole
    phone -.->|DNS| pihole
    ha -.->|DNS| pihole
    tv -.->|DNS| pihole
    sensor -.->|Allow some port| ha
    
    pihole["Pi-hole<br/>DNS filter"]
    
    pihole -->|filtered DNS| owrt
    
    owrt["OpenWrt router<br/>firewall + VLANs"] --> isp[ISP modem]
    
    isp --> internet((Internet))
```
# Conclusion
By combining OpenWrt, VLAN segmentation, strict firewall rules and Pi-Hole, the home network is much better protected against higher risk IoT devices while giving me full visibility and control over DNS traffic.