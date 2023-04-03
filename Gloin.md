To find gloin I ran a nmap scan on the network using the DNS and found a number of users including gloin via the screenshot below 

![image](https://user-images.githubusercontent.com/63372239/229383843-858bdb5a-d695-4b5f-bbb7-756d02ba284f.png)

For the open ports section I just ran a scan on all common ports with Nmap and using the IP I found in the earlier command 

![image](https://user-images.githubusercontent.com/63372239/229383926-f5cb72fd-c75f-4237-bfd7-ce159d2b8d0e.png)

For a vulnerability opening, I found that going to the page via the IP brings up a page and doing a simple SQL injection gets me a login 

![image](https://user-images.githubusercontent.com/63372239/229386608-c099fc85-68bb-4798-b43b-466b9780f964.png)


I then wanted to explore this foothold and attempt to gain an admin level access. So i continued to try inputs and landed with an admin page on the website via https://10.0.5.31/entrance_exam/admin it brought me to this page 

![image](https://user-images.githubusercontent.com/63372239/229386716-18a89131-78d7-47f6-909b-b2ed5bc4ac66.png)

I then used the same SQL injection I used to get in with the previous user only I used admin for the login in name and was able to esclate 

![image](https://user-images.githubusercontent.com/63372239/229386777-7ccbf074-8092-4720-b4de-36b8d093f87c.png)

Then I used a command similar to what we learned in the SQL review to find out the number of columns I needed to use in order to trick the machine into giving me the username and password 

![image](https://user-images.githubusercontent.com/63372239/229387049-dd66fbef-fdcb-49fd-9720-ddc0125ff9bc.png)


I then just decoded the hash via a program

![image](https://user-images.githubusercontent.com/63372239/229387037-2c20571e-7720-4922-9f8c-0772627cfafe.png)


Then I simply SSH'ed into the box (Note because its a windows machine the user to enter is Administrator not root)

And then I cat the root flag as well as moving users to cat a user flag 

![image](https://user-images.githubusercontent.com/63372239/229387202-00ddee4b-ba79-408e-a78c-7143932eee0e.png)
 
User Flag 

![image](https://user-images.githubusercontent.com/63372239/229387351-adecd56d-489d-4460-8abf-4cc110e94687.png)



Sysmain Prevention

The best way I can see to prevent anything like this from happening is to prevent any SQL inputs into the text section of the login. I was able to find the box pretty quickly and that could also be hardened but regardless that I was able to do a simple SQL injection to gain root access shows that their needs to be a limit on what characters can be inputted to the database

Reflection

This lab was very enjoyable as I felt it tested the new SQL skills I learned in a way that wasn't too complicated but still gave enough of a challenge to make apply the skills I just learned. I found that this lab also demonstrated how vulnerable systems are when inputs like these are allowed and gives a lot of perspective as to why SQL injection is such a high level cyber threat 

