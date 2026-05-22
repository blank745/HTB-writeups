# Initial Recon 

Nmap doesn't give a lot of info.      
![nmap](1_1.jpg)

Same for directory enumeration. But if we run subdomain enum we will see that there's a "panel" subdomain.    
![ffuf](1_2.jpg)

Nothing interesting on the main site.    
![site](1_3.jpg)

Lets see what's up with "panel" subdomain.    
![pterodactyl panel authentication](1_4.jpg)

Sadly, we can't get to admin via SQLi or brute. It's googling time.    
Upon searching for "Pterodactyl panel vulnerability", we instantly found info about [CVE-2025-49132](https://nvd.nist.gov/vuln/detail/CVE-2025-49132)    
![results](1_5.jpg)

Essentialy, this is a LFI vulnerability, and using it we can get login and pass for database user, or get RCE (more about that in "Accessing the host").

And [exploit](https://www.exploit-db.com/exploits/52341) for it on "www.exploit-db.com".
It gives us creds for DB user and database name, but we can't access it from the outside, we will need these credentials later.
![credentials for db user](1_6.jpg)    


# Accessing the host

Here I've met a small "roadblock", I just couldn't figure out what to do with this CVE. Yes, I've got db user, but his credentials were useless outside of the box. After researching for a little more, I found [this other PoC](https://github.com/63square/CVE-2025-49132/tree/master) that used PearCMD to create config file and then read it, leading to code execution. At the time of me solving this box, there was no PoCs that instantly worked. And the reason for this was that PearCMD wasn't located in "/usr/local/lib/php", but instead it was in "/usr/share/php/PEAR". This information could be found in "phpinfo.php" file on the main site.   
![phpinfo](2_1.jpg)

Using [this script](https://github.com/YoyoChaud/CVE-2025-49132) and adding new PearCMD directory finally allowed me to access the host as "wwwrun" user.
![connecting to the host](2_2.jpg)

This user can read user flag    
![can read](2_3.jpg)
![flag](2_4.jpg)


# Privilege Escalation

Earlier, we got credentials for DB user and database name, so let's see if there is something of note.
![tables pt1](3_1.jpg)
![tables pt2](3_2.jpg)

There's a lot, but first we will check the "users" table
![users](3_3.jpg)

We can see two users: headmonitor and phileasfogg3. We've already seen them in "/home" directory. Let's try to crack their passwords using hashcat (mode 3200, bcrypt).
![mode](3_4.jpg)

Couldn't crack the pass for headmonitor, but we got phil's pass.
![pass](3_5.jpg)

And now we can connect via ssh.    
![ssh](3_6.jpg)

Nothing interesting in "sudo -l".    
![sudo -l](3_7.jpg)

In the "/var/mail" directory we see a letter about "udisks daemon" displaying unusual activity.
![udisks](3_8.jpg)


# Elevating to root

After asking google about "udisksd privilege escal vulnerability", we get 3 CVEs:
- CVE-2025-8067: not really usable in our case;
- [CVE-2025-6018 and CVE-2025-6019](https://cdn2.qualys.com/2025/06/17/suse15-pam-udisks-lpe.txt): chain attack that i will not go too deep into, because there's a lot.

![CVEs](4_1.jpg)

CVE-2025-6018 is about changing ~/.pam_environment file so we can pretend that we're not connected via ssh but are, in fact, a physical user who is sitting in front of the computer.
CVE-2025-6019 allows us to resize an XFS filesystem using a specifically-crafted XFS image with SUID-root shell, it gets mounted in "/tmp" directory and we can easily access that SUID shell to get root.

![CVE-2025-6018](4_2.jpg)
![CVE-2025-6019 pt1](4_3.jpg)
![CVE-2025-6019 pt2](4_4.jpg)

After mounting our image, we can access our SUID bash.
![root](4_5.jpg)

