### Backup and Restoration

**Course:** Net2220 - Server Management 
**Semester:** Autumn 2026  
**Knowledge Area:** Data Security 
**Crosscutting Concepts:** Availability, integrity, responsible AI, integrity (through hash verification) 
**Skills Demonstrated:** Linux and Windows backup and restoration, VM implementation, S3 bucket versioning

#### Overview
This artifact demonstrates competent use in backing up server data and restoring it through the use of an AWS S3 bucket.

#### What I Did
This is a continuation of a long running project in which I created two servers, one using Linux and the other using Windows, created users and example files within the server filesystems. This milestone tested my skills with backing up the files, restoring them, and creating runbooks to outline exactly how to restore the server to someone with technical knowledge but no knowledge about my systems themselves.

#### Evidence

|What the screenshot shows| Screenshot|
|---|---|
|list of backed up directories and files within the S3 bucket| <img width="1229" height="260" alt="S3 backups" src="https://github.com/user-attachments/assets/5b5a8ffb-59f6-4779-b7e8-94cf7a813df9" />|
|Linux hashes for the original and backed up notice.txt file| <img width="1577" height="85" alt="Windows Hashes" src="https://github.com/user-attachments/assets/3a4ea6dc-407d-4915-855a-82a0d6aa7e69" />|
|Windows hashes for the original and backed up notice.txt file| <img width="991" height="370" alt="Screenshot 2026-12-04 101556" src="https://github.com/user-attachments/assets/c1ab90b4-2e53-4f0e-b506-a8a42c4bec05" />|
|AWS CPU and network utilization for the Linux server before operation|<img width="735" height="338" alt="Screenshot 2026-12-04 131330" src="https://github.com/user-attachments/assets/edf19df0-b241-4c3f-aef5-61411dcd2a23" />|
|AWS CPU and Network utilization for the Linux server during operation|<img width="737" height="349" alt="Screenshot 2026-12-04 132155" src="https://github.com/user-attachments/assets/258c57b8-23b6-4be0-85e3-017683b6783d" />|
|Linux Pass Test using AI assisted script| <img width="1722" height="433" alt="Screenshot 2026-12-04 144252" src="https://github.com/user-attachments/assets/d2f00abd-1dc9-4244-9fff-d7dd7bdc05a4" />
|Linux Fail Test using AI assisted script, nginx was purposefully turned off| <img width="1706" height="393" alt="Screenshot 2026-12-04 151410" src="https://github.com/user-attachments/assets/15fc20a8-1a01-40b5-8b95-f778ec5149ab" />|

#### AI Use & Verification
AI, ChatGPT sol-6.2, assisted me with creating a script to automatically run backups and checks to ensure server functions are working properly, I prompted it with what I desired and after running it changed what drives it was checking for, which allowed me to see not only the root filesystem but also another that was created in a previous milestone. 

#### What I Learned
I learned the process to backup files on both a Linux and Windows server onto an AWS S3 bucket, as well as how to restore those files should something go awry.

#### Cybersecurity Connection
This connects directly with file protection, having hashed backups to ensure integrity between current and backed up files.

#### Professional Connection
File protection and server backups are integral to any business, if a server goes down without remediation steps the business's processes could come to a complete hault.
