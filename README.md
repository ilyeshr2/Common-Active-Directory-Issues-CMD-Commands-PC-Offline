<h1>Overview: Lab 6 Common Active Directory Issues, CMD Commands, PC Offline</h1>

This section of my home lab we will explore **common Active Directory issues**, troubleshooting them with **CMD commands**, and resolving situations where a **PC is offline** in a domain environment. 

<h2>Objectives</h2>

The project provides practical solutions for addressing common problems that administrators face when working with Active Directory, such as authentication failures, group policy application issues, and troubleshooting offline PCs.


<h2>Documentation</h2>


Let's begin with some CMD commands. On the local user account **Bob**, open **Command Prompt** and type `ping 10.1.10.2`. This is the IP address of our **Windows Server 2022** machine. This command will confirm that **Desktop2** can communicate with the server. Now, let's repeat the process on the **Server** by pinging **Desktop2** to verify the connection from the server side.


1. <p align="center">
   <img src="media-lab6/1.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

we can clearly see that the ping from Bob (our local user: 10.1.10.4) to the win server 2022 (10.1.10.2) is succesful while the ping from the winserv2022 to Bob Failed
Thats because the Win11 Firewall is blocking the ICMP (ping) requests
so what we will do is allow ICMP requests
Open CMD as a admin and past this command  '**netsh advfirewall firewall add rule name="Allow Ping IPv4" protocol=icmpv4:8,any dir=in action=allow**'

2. <p align="center">
   <img src="media-lab6/2.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

now we can ping **10.1.10.4** from winserv22

instead of config a rule in the fire wall we can disable it by openning up Windows Defender Firewall → Turn off Windows Defender Firewall on or off.

3. <p align="center">
   <img src="media-lab6/3.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Use the Helpdesk administrative login to access Windows Defender Firewall, then turn off all of the options. Afterward, select OK to apply the changes.

4. <p align="center">
   <img src="media-lab6/4.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Next, on the local user Bob, run Command Prompt as an administrator using the Helpdesk administrative login. Then, type gpresult /r > c:\results.txt. This command will generate a group policy report for the PC and save it as a text file in the C: drive.


5. <p align="center">
   <img src="media-lab6/5.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

6. <p align="center">
   <img src="media-lab6/6.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>



Next, let's explore some common issues that Helpdesk teams may encounter when assisting users, such as when a user account becomes locked out. To test this, we will sign out of Bob and purposely lock his account by putting the incorrect password.

7. <p align="center">
   <img src="media-lab6/7.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>
8. <p align="center">
   <img src="media-lab6/8.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>



In this scenario when a user is locked out and is calling the helpdesk or admins for help, typically they would access the Active Directory Users and Computers → search for the user then unlock it from there. Lets try this out on our Helpdesk account. Open up Active Directory Users and Computers → right-click on the domain Harrache.com and search up Bob, make sure that the entire directory is selected. Once Bob is found, double click on his name and select “Account” then select “Unlock Account”. then press “Apply” then “OK”. Now Bob can log into his account successfully.



9. <p align="center">
   <img src="media-lab6/9.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

10. <p align="center">
   <img src="media-lab6/10.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Since Bob has forgotten his password, we can provide him with a temporary password that will allow him to log in and change it to his own password upon his next login. To do this, right-click on Bob and select Reset Password. Ensure that the User must change password at next logon option is enabled.


11. <p align="center">
   <img src="media-lab6/11.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

12. <p align="center">
   <img src="media-lab6/12.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>



Now, let’s create a scenario where Bob’s account is expired due to inactivity or because an administrator has set an expiration date for the account. To do this:

1- Select Bob in Active Directory Users and Computers.

2- Click on the Account tab.

3- Under Account expires, select End of and choose a date that has already passed.

13. <p align="center">
   <img src="media-lab6/13.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

14. <p align="center">
   <img src="media-lab6/14.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


To resolve this, the Helpdesk account would need to go to Active Directory Users and Computers → search for Bob using the Find function in the domain → select Entire Directory → open Bob’s account → go to the Account tab, then select Never under Account expires.

15. <p align="center">
   <img src="media-lab6/15.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


To make sure Bob’s account is valid, open Command Prompt on the Helpdesk account and type net user Bob /domain. This will verify that the account is active and should allow Bob to log in.

16. <p align="center">
   <img src="media-lab6/16.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Let’s create an issue where the computer has fallen off the domain. On the Helpdesk account in Active Directory Users and Computers → select Computers → right-click on the computer and select Disable Account.


17. <p align="center">
   <img src="media-lab6/17.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Lets use our Helpdesk account to login into desktop2. we can login still because of the cashed data since we logged in previously with Helpdesk in Desktop01.
so we will check if ther is a communication between AD and Desktop01
run the following command in powershell: Test-ComputerSecureChannel

18. <p align="center">
   <img src="media-lab6/18.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Fals mean that the secure channal is broken and the desktop01 is disabled
so now its either we delete the cash in the windows or we create a new user 

i created a new user named Rek
lets try to log with this new user

19. <p align="center">
   <img src="media-lab6/19.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


When a computer is fallen off from a domain, we can sometimes fix it by going to Active Directory Users and Computers and selecting that computer (Desktop1) and enabling it. We can log in back into our accounts now.


20. <p align="center">
   <img src="media-lab6/20.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>




Congratulations! We have successfully addressed several common Active Directory issues, utilized CMD commands effectively, and resolved PC offline scenarios.
 [Next Lab 7 : Security Groups, Mapped Drives, Personal Drives]()

