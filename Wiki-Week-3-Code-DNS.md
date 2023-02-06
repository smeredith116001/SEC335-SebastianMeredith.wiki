FIRST SECTION

[Class Activity Script 1](https://github.com/smeredith116001/SEC335-SebastianMeredith/wiki/Class-Activity-Script)



SECTION SECTION 

#!/bin/bash

hostfile=$1

portfile=$2

echo "Please enter the file type you would like to save the output as. Ex. '.txt'"

read ext

if [[$ext != .* ]]

then
    
    echo "Please add a "." followed by the desired file extension Ex. '.txt'"

    exit 1

fi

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


THRID SECTION NMAP COMMANDS


sudo nmap -R -Pn --open 10.0.5.0/24 -p 53 -oG - | awk '/Up$/{print $2}' | sudo tee -a dns-servers2.txt

sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "local" | awk {'print $5","$6'}.

cat zt.txt | grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | awk {'print $1","$5} | grep -v ";"


