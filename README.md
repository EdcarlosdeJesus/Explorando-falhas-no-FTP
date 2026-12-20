# Exploiting FTP Vulnerabilities

### Tools :hammer_and_wrench:

- Kali Linux :desktop_computer:
- Metasploit :space_invader:


➡️ About Metasploit

![image](https://github.com/user-attachments/assets/15fdd8a8-0f32-4c6e-95af-83c374987382)


---
### Setting up the attacker and target machines.

➡️ We will begin by opening our research and attack tool.

![image](https://github.com/user-attachments/assets/e3f5eaec-5f6e-4bf6-902b-585e26da2ac1)

---

➡️ In Kali, we will start by using the command **```msfconsole```** to launch the console, as shown in the image below. <img src="https://github.com/user-attachments/assets/67778307-9344-415e-bdd4-7f1d0455e311" width="400"/>

---

➡️ Searching for **```vsftpd```** reveals a malicious exploit that targets a backdoor discovered in 2011.


![image](https://github.com/user-attachments/assets/42dedc7c-c198-494b-9f0c-1227479f32fd)

➡️ To learn more about this vulnerability, simply run the following command:

```info exploit/unix/ftp/vsftpd_234_backdoor```

![image](https://github.com/user-attachments/assets/bd0ea8eb-09eb-42ad-90a5-86056baea61f)

➡️ To use the exploit:

➡️ Command: ***```use exploit/unix/ftp/vsftpd_234_backdoor```***


****
➡️ The ***```show options```*** command displays details about the module; the port is already set, but we still need to provide the target IP address.

![image](https://github.com/user-attachments/assets/34467a44-e623-4ae6-a9f2-51e95557bba2)

****
➡️ On the target machine—in this case, our Metasploitable instance—we can use the *ip addr* command to identify the target IP address.

➡️ Configure the remote host using: ***```set rhosts```***. ![image](https://github.com/user-attachments/assets/cdf093c1-b79c-462c-85ad-a4af5654a4f3)

****
➡️ The ***show payloads*** command will display the available modules.

![image](https://github.com/user-attachments/assets/ff60068c-1d17-4218-ba9c-dd5ac855834f)

➡️ The *interact* payload for Unix systems allows for interaction with an established connection, enabling remote access to another computer by exploiting a backdoor.

➡️ The command *```set payload payload/cmd/unix/interact```* is used to define the payload that will be employed in conjunction with the exploit.

➡️ The *```cmd/unix/interact```* payload enables interaction with an established shell connection. This means that, after exploiting a vulnerability and obtaining a shell session on the target system, we can use this payload to execute commands directly within the shell of the compromised system.

![image](https://github.com/user-attachments/assets/c7c76c96-1226-4b70-aeb6-8a04ec83dca9)


****
➡️ With the target host confirmed, we will initiate the exploit using the *```exploit```* command.

<img src="https://github.com/user-attachments/assets/e6c1c942-fe43-48b5-a0e3-e3b7888748f9" width="400"/>

****
➡️ Once a connection has been established, we can use the *```ls```* command to see what is on the target machine. <img src="https://github.com/user-attachments/assets/35e6165b-e3f4-447e-8c83-c41c04c83ef7" width="400"/>

****

➡️ We can see that we have the IP address of the remote machine.

<img src="https://github.com/user-attachments/assets/0dd5ef34-5ed6-44d4-8527-02a973efa8eb" width="400"/>

****
- Similar to a CTF, at the beginning of this lab I created a file named *```flag.txt```*; this way, I would know that I had successfully compromised the target machine. The image below confirms the success of this lab.

![image](https://github.com/user-attachments/assets/0c396210-38d9-4c29-b776-2d0c3b507d62)

➡️ To open the file, simply use the command ```nano flag.txt```.
