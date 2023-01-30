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
sudo nmap 10.0.17.54 -sV -p 135,139,445,3389

sudo nmap 10.0.17.54 -A -p 135,139,445,3389
