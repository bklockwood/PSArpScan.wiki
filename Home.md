I found Adam Carter's [ARP Scan](http://blog.acarter.co.uk/2013/11/arp-scan-alert-rogue-host-monitor-network-unknown-hosts/) script and I was inspired to write this. Here's a screenshot:

![PSArpScan](http://i.imgur.com/C4aiSxV.png)

My take on the idea is a little different than Adam's - my script sends no mail, doesn't auto-refresh, and doesn't attempt a known-hosts list. It still depends on nmap, because nmap can (usually) identify hardware manufacturers from MAC addresses.

Also, I have approached the project differently than Adam did. I like scripting small functions which can then be called from the main script. For me this increases readability and further extensibility.

I am thinking about a future version that returns an object, so you can format the display as you like, or select and operate on various fields within the data. It works well enough for me for now, but if you submit an issue, I may be inspired to do further work.
