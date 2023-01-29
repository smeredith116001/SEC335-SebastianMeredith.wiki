Pinging a range of IPS

$ping = New-Object System.Net.Networkinformation.Ping
1..254 | % { $ping.send(“192.168.0.$_”) | select address, status }


Nmap ping on a range 

nmap -sP -R 10.0.5.2-50 >> test.txt

Fping on a range of ips

sudo fping -s -g 10.0.5.2 10.0.5.50 >> test2.txt


Testing the state of one IP

nmap -sn 10.0.5.21 >> test3.txt

Notes and troubles

I noticed that my ping command was acting weird and it was challenging to get that running I just had to make sure I was pinging in the proper range 

Make sure to be clear about which commands need capitals and which don't 

I struggled to get Wireshark to capture what I wanted first but I need to look closely at the actual packets and use filters often 