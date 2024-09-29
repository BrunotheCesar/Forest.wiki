# Forest

_"Forest" features key misconfigured services on a server that, when combined, allow a threat actor to gain a foothold in the network, escalate privileges, exfiltrate data, and ultimately compromise the entire domain._

_It allows anonymous LDAP enumeration, exploitation of misconfigured Kerberos accounts, and contains an overly permissive security group that gives users DCSync rights. Let’s exploit these vulnerabilities to dump the NTDS.dit file._


***


**Box Data:**

![](https://raw.githubusercontent.com/BrunotheCesar/Forest/refs/heads/main/image%201.png)

![](https://raw.githubusercontent.com/BrunotheCesar/Forest/refs/heads/main/image.png)



***

- [x] #1 Initial Scan & Enumeration
- [x] #2 SMB Enumeration
- [x] #3 LDAP Enumeration
- [x] #4 Kerberos Enumeration
- [x] #5 Foothold
- [x] #6 Escalating Privileges
- [x] #7 Patching & recommendations


#activedirectory #ad #CTF #nmap #kerberos #kerbrute #ldap #msrpc #rce #smb #python #ruby

#hacking #penetrationtesting #redteam #blueteam #john #johntheripper #grimreaper #yalahar #bloodhound #neo4j #hellhound #impacket #winrm #foothold #reconnaissance #enumeration #scanning #exploitation #postexploitation #post #passwordcracking #bruteforce #privilegeescalation #dataexfiltration #domain #compromise


***


💡 **Initial Scan & Enumeration**

I Initiated the engagement pinging the IP address, followed by scanning and enumerating.

Nmap discovered open ports for SMB, Kerberos, LDAP, MSRPC, DNS, among others.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%202.png?raw=true)



***


💡 **SMB Enumeration**



Using Enum4linux SMB null session enumeration script proved to be an invaluable tool. It discovered domain users, password policies, and security groups.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%205.png?raw=true)
![](https://github.com/BrunotheCesar/Forest/blob/main/image%203.png?raw=true)




SMB’s preferred dialect was found to be 3.1.1

![](https://github.com/BrunotheCesar/Forest/blob/main/image%204.png?raw=true)

Upon researching server version, I found a match for CVE_2020_0796, aka SMBGhost, a critical remote code execution (RCE) vulnerability. However, this server appear not vulnerable to it.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%206.png?raw=true)




***


💡 **LDAP Enumeration**


LDAP is extra permissive with queries, lets abuse it to enumerate users, groups and computers. Python script windapsearch will do just that.

Corporate data was discovered in the directory, including security groups, accounts, and asset information. These findings indicate potential information disclosure vulnerabilities that would require patching, in a real world scenario.

Querying LDAP with a user flag (-U) returned 28 users, none of which are prone to attacks at this stage other than brute forcing. Security groups and other internal data was also found.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%207.png?raw=true)

windapsearch allows custom LDAP queries. Searching for all “objectClasses” within LDAP returned service account “svc-alfresco”.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%208.png?raw=true)

![](https://github.com/BrunotheCesar/Forest/blob/main/image%209.png?raw=true)

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2010.png?raw=true)



***

💡 **Kerberos Enumeration**



Kerberos on port 88 is another valuable enumeration target. I found the “administrator” account with Nmap scripting engine. I also used Kerbrute for user enumeration, using a username list.

Interestingly enough, nmap and Kerbrute user enum did not return service account “svc-alfresco”. Windapsearch for the win! 🏆

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2011.png?raw=true)

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2012.png?raw=true)





A quick brute forcing with Kerbrute looking for weak passwords on accounts discovered. We can make as much noise as we’d like. Might as well.

No success, however.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2013.png?raw=true)



We now possess a list of usernames in the domain and we understand they are configured with Kerberos. Now, are they properly configured? 

Let’s check if any of them is configured to not require Kerberos pre-authentication and roast the authentication server with a bogus request.

Python’s “GetUserSPNS” script will do just that. Upon passing our list of found accounts, we find the password of service account svc-alfredo. We then cracked it using John. 

“s3rvice” is svc-alfredo’s password.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2014.png?raw=true)

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2015.png?raw=true)


***



💡 **Foothold**


Equipped with account name and password, we use Ruby’s script “evil-winrm” to access htb domain remotely for the first time! The user flag can be found in the Desktop by navigating through the user directory.💻

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2016.png?raw=true)



***

💡 **Escalating Privileges**



“Bloodhound” identifies potential routes for privilege escalation and lateral movement within AD. Let’s check what is the roadmap to root.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2017.png?raw=true)



“Exchange windows permissions” group seem very permissive. After some research I was able to conclude that the next steps would be getting a user added to this group and exploit the WriteDACL capability, ultimately giving them DCSync rights. Once the user has domain control replication rights I will use python script secretsdump. If it all goes well this should dump all user’s password hashes.

I then proceeded to add svc-alfresco to “Exchange Windows Permissions”, and gave them DCSync rights. However, attempting to dump hashes was not successful.

I later learned that there is a clean up script that refreshes the user account, revoking their DCSync rights and resetting their password every 60 seconds.

Here’s a sneak peak of the script that was later found under the Administrator’s Documents folder:

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2018.png?raw=true)


That is understandable for a CTF engagement. Instead of rushing the process with svc-alfresco, I created a new user “Yalahar”.

Now I will add “yalahar” to “Exchange Windows Permissions”, and give them DCSync rights. As expected, the cleanup script did not apply to the new user. 

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2019.png?raw=true)
![](https://github.com/BrunotheCesar/Forest/blob/main/image%2020.png?raw=true)
![](https://github.com/BrunotheCesar/Forest/blob/main/image%2021.png?raw=true)
A bit of wordplay with carlin and yalahar. Note that earlier, that account was named “yalahar”. You are not losing your mind; I created two accounts in this engagement as it was done in a few days and hack the box would reset the box every few hours :P


Now let’s import PowerView script.

Why do we care?

"_PowerView is a PowerShell tool to gain network situational awareness on Windows domains. It contains a set of pure-PowerShell replacements for various windows "net *" commands, which utilize PowerShell AD hooks and underlying Win32 API functions to perform useful Windows domain functionality._
_It also implements various useful metafunctions, including some custom-written user-hunting functions which will identify where on the network specific users are logged into. It can also check which machines on the domain the current user has local administrator access on. Several functions for the enumeration and abuse of domain trusts also exist_."

Source: https://powersploit.readthedocs.io/en/latest/Recon/



When I accessed svc-alfresco Documents folder, I could see a couple of PowerView scripts. What’s the fun in used a user pre-populated script though? Also, how safe is that? Let’s import our own. We can delete it later in post exploitation. 
![](https://github.com/BrunotheCesar/Forest/blob/main/image%2022.png?raw=true)

Imported the module . ./PowerView.ps1

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2023.png?raw=true)


Let’s add the user to “Exchange Windows Permissions” and give them remote management rights. Then let’s pass their credentials to Powershell and give them DCSync (!!) rights. 

Returning to Bloodhound’s snapshot: we are abusing the WriteDACL of “Exchange Windows Permissions”, giving our user DCSync rights.

Svc-alfresco is abusing their ACL elevation by adding an object ACL. Svc-alfresco and “Exchange Windows Permissions” are the biggest villain here.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2017.png?raw=true)


Abusing writeDACL to give “carlin” user DCSync rights

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2024.png?raw=true)


We can see “carlin” account in the domain. Does it has DCSync rights?!

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2025.png?raw=true)


Now let’s use secretsdump to dump NTDIS.dit secrets to get the hashes from the accounts in the domain! 

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2026.png?raw=true)
It’s very satisfying seeing this hash after hitting the wall for some time :)



I then passed the hash to psexec and accessed the Administrator account!

While svc-alfresco gave us a Powershell shell, the administrator access defaulted to the classic Windows shell. Navigating to Desktop we can see “root.txt”.

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2027.png?raw=true)


![](https://github.com/BrunotheCesar/Forest/blob/main/Screenshot_2024-09-26_063407.png?raw=true)

🦜🦜🦜🦜🦜🦜🦜🦜🦜🦜🦜🦜🦜🦜

***


Lastly I gave svc-alfresco DCSync and rushed to dumped the hashes for proof of concept.

IT WORKED! Well, at least for 60 seconds.

The results were basically the same (other hashes could be seen below in the cropped image)

![](https://github.com/BrunotheCesar/Forest/blob/main/image%2028.png?raw=true)



***


THANK YOU for reading and sharing this moment with me! This engagement required patience and research but it all paid in the end!

***

💡 **Patching and recommendations**

In the realm of security testing, if “Forest” were a real client, the recommendations I would provide to patch their systems, would be:

• Disable SMB Null Sessions via GPO

• Disable LDAP anonymous/unauthenticated bind

• Modify account "svc-alfresco" settings to enable Kerberos pre-authentication. If SIEM is in place, configure a security alert to trigger upon Kerberos ticket request in an account with no pre-authentication set up. Security Event 4768 (Kerberos Authentication Ticket request) and Pre-Authentication type "0". This alert will look at potential AS-REP roasting. Then create internal documentation to raise a service ticket if this condition is met.

• Although in this scenario we RDP'd internally, blocking all Internet/incoming RDP as a rule is a good practice. Create temporary exceptions ad-hoc.

• Review security group "Exchange Windows Permissions" permissions and rights.



What’s next? 😉