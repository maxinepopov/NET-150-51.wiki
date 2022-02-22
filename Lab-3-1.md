How to dump arp cache in Linux?: 
View the arp: become root, and then arp -n
Clear arp cache: ip -s -s neigh flush all 
Arp -n
Compare last command results to first, should be less.
