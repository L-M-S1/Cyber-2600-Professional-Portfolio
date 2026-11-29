### [Milestone 2]

**Course:** Net2220 - Server Management  
**Semester:** Autumn 2026  
**Knowledge Area:** Connection Security  
**Crosscutting Concepts:** Availability, Responsible AI, Confidentiality, Adversarial Thinking   
**Skills Demonstrated:** Linux and Windows firewall configuration, AWS security group configuration and management, storage creation and management

#### Overview
This artifact documents my work with Milestone 2, managing storage created by AWS and managing firewalls to allow/deny access to a simple http website created through the command line.

#### What I Did
I was tasked with creating, and managing access to, a simple HTTP website utilizing both Linux and Windows command lines and AWS security groups. I was also tasked with the creation and initialization of a EBS storage volume that was implemented into both of my servers.

#### Evidence

This screenshot shows my removal of HTTP permittance through the Linux command line, as well as that I was denied a connection.

<img width="682" height="385" alt="Linux HTTP Fail" src="https://github.com/user-attachments/assets/81e536ed-54ae-4e44-8888-aa6f942bd607" />

<img width="682" height="62" alt="Linux Firewall Removal" src="https://github.com/user-attachments/assets/48478978-0c7c-4518-946c-a4fa7c18202e" />

This screenshot shows inbound rules for my Windows server, as well as a confirmation shot of my http website being operable.

<img width="682" height="381" alt="Inbound Rules Windows" src="https://github.com/user-attachments/assets/6798dd5c-cc68-4a0c-b1df-8915909f8b2a" /> 

<img width="682" height="383" alt="Windows Successful" src="https://github.com/user-attachments/assets/fabedeca-9920-4938-8cfc-9a458cf39996" />

#### AI Use & Verification
I utilized AI (ChatGPT Sol-6.1) to assist me in writing a health check for both of my servers, I verified the commands were read-only and could not affect my servers in any way apart from getting information. I ran both commands on my servers and they ran clean, showing exactly what I desired from the AI.

#### What I Learned
I learned how to manage website permissions through Windows and Linux firewalls, as well as proper configuration for AWS storage volumes in both servers.

#### Cybersecurity Connection
This demonstrates how a server administrator can configure web services through the command line and manage access to those services using host firewalls and AWS security groups.

#### Professional Connection
These skills are used primarily by server management teams, however, use cases can be found for anybody who is attempting to set up a server lab, or use AWS volumes in other avenues of their career.
