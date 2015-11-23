#6lowPAN introduction

IPv6 over Low power Wireless Personal Area Networks

It is a combination of the IPV6 and the low power wireless personal area networks.

##Original idea of the lowPAN:

The Internet Protocol could and should be applied even to the smallest devices, and that low-power devices with limited processing capabilities should be able to participate in the Internet of Things.

Standard: IEEE 802.15.4

##Advantages of IP:
* Extensive interoperability

– Other wireless embedded 802.15.4 network devices

– Devices on any other IP network link (WiFi, Ethernet, GPRS, Serial lines)
* Established security

* Established naming, addressing, translation, lookup, discovery

* Established proxy architectures for higher-level services

* Established application level data model and services

* Established network management tools

* Transport protocols

* Most “industrial” (wired and wireless) standards support an IP option

![Structure of 6lowPAN](http://www.ti.com/lsds/media/images/wireless_connectivity/20979_6LowPan_mesh.jpg)

##Features:
* ####3 New Headers:

1. Mesh addressing: Intermediate addresses

2. Hop-by-Hop: Mesh broadcasts

3. Destination processing: Fragmentation

* ####Address Formation: 

128-bit addresses by prefixing FE80::

* ####Header compression:

1. HC1+HC2 header for link-local IPv6 addresses
2. IPHC compression for all IPv6 addresses

##Reference:
* http://www.eecs.berkeley.edu/~culler/WEI/lectures/L6-6LoWPAN.ppt
* http://www.ti.com/lsds/ti/wireless_connectivity/6lowpan/overview.page
* http://www.cse.wustl.edu/~jain/cse570-13/ftp/m_19lpn.pdf