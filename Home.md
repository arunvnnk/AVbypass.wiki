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

Not all shellcodes run properly; (i tested with "windows/x64/shell_reverse_tcp" and "windows/x64/meterpreter/reverse_https"; reverse_tcp seems to crash). 
 
 [[images/buildoptions1.png]]

