System Utilities Lab
Leave this document intact and respond under each question. Everything in this lab happens in the Windows virtual machine you created.
Objective
In this lab you will work with some of the Windows Sysinternal tools dealing with processes, files and disks. These tools are used for a variety of purposes and are often included in scripts in automations created by administrators. Download and run the tools and answer the questions for each tool. The word “tool” and “utility” are interchangeable in the computer administration world.
The main download site for all SysInternals tools is:
https://docs.microsoft.com/en-us/sysinternals/downloads.
When complete, link to your tech journal entry here:
Administrator Tools:

PSInfo(2):

Download https://download.sysinternals.com/files/PSTools.zip



Unzip and go to the folder. 



Open a command prompt in the PSTools folder and run psinfo. 




Run psinfo simply by typing psinfo in the directory with the program.


Screenshot the output from your VM’s psinfo:


How might this information be useful for a system administrator who needs to deploy new software?
He can see what processor he was running on.

PSList(2):

In the same folder with all of the other PSTools, run this from a command prompt:

pslist > %userprofile%\desktop\processes.txt



This should have created a file on your VM desktop. Snip a screenshot of this file opened in notepad:


When might it be useful to save the output of this command in a text file?
You can freeze what is going on and show someone how something is affecting your computer
Disk Utility(2)

Have you ever found that your hard drive is running out of space and you can’t figure out which directory is using the most data?  du can come to your rescue, but you need to run it from the command prompt.

Download DU from the Sysinternals website:
https://docs.microsoft.com/en-us/sysinternals/downloads/du

Extract it. 

Paste the following line into the command prompt in the folder with du:
 
du –c “c:\Program Files\*”

What information does this give you? How might this be useful if it were to be included in an automated script on a server? 
Help you identify what files you have and can probably help to fine viruses

Path, CurrentFileCount, CurrentFileSize, FileCount, DirectoryCount, DirectorySize, DirectorySizeOnDisk

Clockres(2)

Download:
https://docs.microsoft.com/en-us/sysinternals/downloads/clockres

Extract and run this tool in the command window by going to the extraction directory and running clockres. Screenshot of output:


What is this program showing you?
Clock Times
Why might this be useful?
So you can know your min and max timer as well as current clock interval
RamMap(2)

Using the same site and methods of downloading and executing from the previous questions, download RamMap.



It should launch a graphical interface.

Screenshot of RamMap running: 

What does this program seem to be showing?
Active Processes that are using RAM
Autoruns(2)
 
There are a lot of programs that start when you load Windows.  Some are required, but others are loaded by the manufacturer that you didn’t even know existed.

Some malware, for example, will put itself into the startup folder so it can be reactivated on a reboot. Autorun is useful for capturing that information. If you know what should be running on a system you are responsible for, you will have a better chance of finding what should not be running. Oftentimes we end up Googling the programs that run at startup to see if they belong…”oh right, that’s for my Logitech mouse”....or “what a second, Fun.exe isn’t something that should be running.” (Fun.exe was an actual .exe for a virus). 
Preparation: 
Download Autoruns from Microsoft.
https://docs.microsoft.com/en-us/sysinternals/downloads/autoruns

Extract and run Autoruns (Autoruns64).
 
Try unchecking some items in the list. Are you able to? What types of messages do you get? 
Some I can, some I can’t. Failed to enable (Error)
Select one of the programs in the logons tab that is not from Microsoft to research. What information can you find out about this process after performing an online search? This is the sort of process one might go through when looking for unwelcome programs that run at startup.

VMware User Process
“VMware user process allows you to use certain features (such as copy, paste, drag, drop, and so on) with Vmware product supporting them. In Linux, Solaris, Windows, and FreeBSD guest operating systems, VMware Tools uses the VMware User process executable file that implements the fit-guest-to-window feature.”
*Remember to cite your sources for research questions.
https://docs.vmware.com/en/VMware-Tools/11.3.0/com.vmware.vsphere.vmwaretools.doc/GUID-FB7FA658-7622-4680-BD9F-7A6670C12794.html#:~:text=VMware%20user%20process%20allow%20you,guest%2Dto%2Dwindow%20feature.

Independent Research Question(8):

Download any of the tools on the Sysinternals pages https://docs.microsoft.com/en-us/sysinternals/downloads/ that has not yet been covered in this lab. Document this tool with at least one screenshot of the tool performing the operation it is intended to perform. Explain the output of this tool. Explain why this tool might be useful.


Handle - This allows you to find out which program has a particular file or directory open



You can find out which program has a particular file or directory open.

Added from Sys Utilities Lab