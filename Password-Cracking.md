Reflection: 
This lab taught a lot of skills on how to crack passwords. I had some trouble initially on finding directories as well as parsing any of the password files to ensure I got the right password. It took a little while to get the right directory but once I had it going it was a lot easier to work with. I find that the hydra command is the best way to go and the program that I know how to use the best so far

In this lab, we explore how to look at a website and its directories to find out the passwords of specific users 


First Deliverable 

![image](https://user-images.githubusercontent.com/63372239/219986660-65887d93-a06d-4081-b7f1-e020ac40417d.png)


Using the cewl command 
You first have to define the depth of the website you want to crawl with the '-d' delimiter, you then must pass the URL of the website you want to crawl. Following this you just have to use the '-w' delimeter to write to a file. For the purpose of this lab, the command used was cewl -d  http://10.0.5.23/bios/frodo -w frodowordlist.txt`.

Second Deliverable

![image](https://user-images.githubusercontent.com/63372239/219987432-46a579ab-41d8-4627-9e17-e0bc0d0b9a37.png)

Third Deliverable 

![image](https://user-images.githubusercontent.com/63372239/219985737-a0447bd3-5f23-42ea-94b0-415eb027b829.png)

Fourth Deliverable 

![image](https://user-images.githubusercontent.com/63372239/219987502-ab8e01c3-99b1-47b4-acca-fed463ecf17c.png)



RSMANGLER 

The command I used 

Reference for commands 

https://github.com/digininja/RSMangler

rsmangler --file frodowordlist.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output frodo.mangled.txt



HYDRA 

Hydra -l frodo -P frodo.mangled.txt -s 80 -f 10.0.5.21 http-get /secret/. The '-l' parameter is declaring the username and '-P' is declaring the password list to use. Following this '-s' determines the port we are going to use and since we are trying to get http authentication we used port 80. The '-f' options means that Hydra will stop trying passwords once it finds the correct one. 