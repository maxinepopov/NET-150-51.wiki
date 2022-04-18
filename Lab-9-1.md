Lab 9-1 included creating static routes which essentially tells routers how to reach other networks. CLI config was used in packet tracer for terminals. Ex: R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2 
R1(config)#ip route 192.168.10.0 255.255.255.0 10.10.10.2 
These were configured and repeated for three routers. 
After properly configuring the routers, the PCs were able to ping each other. 

Challenge of using static routes for a larger internetwork with 25 different network segments? 
The challenge would be having to configure all of them to be able to ping/connect with each other, since they’re going to have different gateways. It could take a while to fully configure and very time consuming, especially if there needs to be maintenance or updates. 