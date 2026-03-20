#MITM Lab - ARP Spoofing Attack

##Objective 
The goal of this lab was to perform a Man-in-the-middle attack on a local network using ARP Spoofing and analyze the captured traffic.


##Environment

-Kali Linux(VM)
-Target: My Mobile Phone
-Network: Local Network(192.168.1.x)
-Tools:
    -nmap
    -arpspoof
    -wireshark


##Process

1.I Scanned the network to identify active devices.

2.Then i identified the router,it was easy this time, the ip and vendor information.For the target device was different because it has a dinamic MAC Address so i had to rule out first non-android devices by its ttl ,and then i realized there was 3 phones in the local network,after this i used wireshark to try to know which one was my phone,it didnt took me so long because it was the only device that wasnt being used ,there was noise tho, so then i confirmed when i started using apps and web sites and i watched the movement in wireshark by filtering dns.

3.I had to enable the IP forwarding so my VM could send packages from the phone to the router

4.All was ready,now i used arpspoof to make sure my vm was being considered as the phone and as the router too so i can make the phone believe that i am the router and make the router think that i am the phone so my vm acted as a bridge for network traffic.

5.Finally i captured the traffic using wireshark , even though most of the web sites and apps use HTTPS ,at leats i could see some movemet like when the user searchs something in the internet or a web site,specially if it was HTTP of course, when the user gets into a protected app i only saw traffic labeled as "protected payload" ,and then i tried to stream a movie to VLC by URL and i saw all the traffic

##Results
-Successfully performed a MITM attack 
-Intercepted network traffic
-Observed encrypted traffic labeled as "protected payload"
-Observed plain text when accesing to  HTTP websites

##Main Learnings

-HTTPS and most of messages app encrypts traffic even during interception
-HTTP traffic is visible in plain text 
-ARP spoofing allows traffic interception within a local network


##Conclusion 
This lab demostrated how traffic can be intercepted in a local network and highloghted the importance of encryption in protecting data


##Disclaimer

All data in this projest has been anonymized.This lab was conducted in a controled environment for educational purposes only
