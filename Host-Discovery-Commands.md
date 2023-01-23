Nmap ping on a range 

nmap -sP -R 10.0.5.2-50 >> test.txt

Fping on a range of ips

sudo fping -s -g 10.0.5.2 10.0.5.50 >> test2.txt


Testing the state of one IP

nmap -sn 10.0.5.21 >> test3.txt