Port Scanner Part 1 

Again make sure to check deep inside the wireshark captures 

chmod the script before you use it or it wont work 

Script Written

#!/bin/bash
hostfile=$1

portfile=$2

echo "Please enter the file type you would like to save the output as. Ex. '.txt'"

read ext


if [[ $# -eq 0 ]]

then 
    
    echo "Please specify a host file and port file."
    
    exit 1

fi

echo "host,port"

for host in $(cat $hostfile); do

  for port in $(cat $portfile); do

    timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&

      echo "$host,$port" | tee -a goodsocket$ext

    done

 done

Credits to Professor I wanted to show this question with my answer for notes

Deliverable 3.  So, you notice we target the file /dev/tcp/thehostip/thetcpport.  Can you find this file in kali?  Break out our friend google and see if you can find out what is going on.  Briefly explain what you discover.


I found that you can use this file to echo some text into the host's post and see if it was successful, that way you are able to tell if the port is active and open on the network 


Part 2 

Reflections

For this lab I felt as though it was pretty straight forward with the NMAP commands, Using Remmina for the first time was also pretty seamless. Something to keep in mind for this is ensuring that I understand what each of the scans do, as well as the impacts of opening network discovery and file sharing, That opens a lot of ports for access and its important to understand that. Below are some screenshots from the Lab to show what the different NMAP commands do 

Useful Link 

https://www.techtarget.com/searchsecurity/feature/How-to-use-Nmap-to-scan-for-open-ports#:~:text=Scanning%20specific%20port%20ranges&text=There%20are%20several%20ways%20of,%3A%20%23%20nmap%20%2Dp%2D%20localhost

NMAP commands 

sudo nmap 10.0.17.54 -sV -p 135,139,445,3389

![image](https://user-images.githubusercontent.com/63372239/215373906-a071fa9f-1c00-4aa4-9626-de6f2439f6d8.png)


sudo nmap 10.0.17.54 -A -p 135,139,445,3389

![image](https://user-images.githubusercontent.com/63372239/215373837-dfe2c2fe-1dfc-496d-a19a-aff13400b32a.png)


