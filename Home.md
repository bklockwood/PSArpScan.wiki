I found Adam Carter's [ARP Scan](http://blog.acarter.co.uk/2013/11/arp-scan-alert-rogue-host-monitor-network-unknown-hosts/) script and I was inspired to write this. Here's a screenshot:

![PSArpScan](http://i.imgur.com/C4aiSxV.png)

My take on the idea is a little different than Adam's - my script sends no mail, doesn't auto-refresh, and doesn't attempt a known-hosts list. It still depends on nmap, because nmap can (usually) identify hardware manufacturers from MAC addresses.
