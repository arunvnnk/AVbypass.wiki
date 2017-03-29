This is something that i wrote to get a meterpreter shell on a windows machine after obtaining a valid set of admin credentials. It was during an internal pentest.

The anti-virus solution on the windows machine was blocking all remote invocations of powershell and hence the in-memory techniques used in crackmapexec modules were not giving me the desired results. I decided to try my luck with the old school approach of smuggling a disguised backdoor into the machine and running that to receive a shell.
Veil-Framework's exes were also getting detected.

This method is based on subtee's [csharp script](https://gist.github.com/subTee/408d980d88515a539672)

The idea was to modify that script such that the exe that is generated should run on a double-click or it can be invoked remotely without the use of csc.exe or InstallUtil.exe.

## To Generate Payload

### Option 1 
(and most reliable)  
- Create an empty new project on Visual Studio (Community Edition would do)
- Add template.cs from the source code to project.
- Modify the byte variable to add the shellcode generated from msfvenom.

Not all shellcodes run properly; (i tested with "windows/x64/shell_reverse_tcp" and "windows/x64/meterpreter/reverse_https" and they work; reverse_tcp seems to crash;). 
 
**To Build**  
Goto project properties->Application and select the .Net Framework version. If the framework version is the latest, then it might not work on all windows machines. So select the lowest possible framework.
 [[images/buildoptions1.png]]
Goto project properties->Build and enable the option "allow unsafe code". When this was not enabled, the exe was crashing. (probably because of the memory copy operations; have to investigate further on the reasons)
[[images/buildoptions2.png]]
On the project folder, by default at C:\Users\username\Documents\Visual Studio 2017\Projects\ProjectName\ProjectName\Properties, there is an app.manifest file. Modify that as per the screenshot.
[[images/buildoptions3.png]]
This option proved to be very useful. Even with admin privileges I was not able to use the `getsystem` command on meterpreter to get system privileges direcly. The bypass uac local exploit was getting detected by the AV.After changing the manifest file, the exe ran with from the command shell with maximum privileges(something like wmiexec.py can be used to deliver and run the exe).

**Delivery options**

[wmiexec from impacket](https://github.com/CoreSecurity/impacket/blob/impacket_0_9_13/examples/wmiexec.py)  
Great tool that can be used to upload the exe from the attacker's machine and also run it. Setup a corresponding msf listener on your machine.

or

MSF psexec module by using `set EXE::CUSTOM` option. (set it to the location of the exe). One should also remember to do set target 2. So that psexec tries for the old upload and execute option rather than the powershell option. (remember powershell invocations were being completely blocked by the AV). This method was not very reliable as the shell was getting closed often.

### Option 2  
I have not tested this method in detail. One can use the gmcs command (based on the mono engine) on kali to compile the c# code to an exe. I could not figure out a way to specify the privileges 

Use the command `gmcs -unsafe -out:avbmet.exe sourcemet.cs` 
