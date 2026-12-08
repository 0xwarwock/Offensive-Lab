## Offensive Lab

## Objective
The mission of this project is to raise a moderately vulnerable Active Directory infrastructure with virtual machines and proceed to compromise it.

## Infrastructure
- Kali Linux used for the offensive part
- Windows Server (Domain Controller)
- Windows 10 Workstation (Endpoint)
- Windows 10 Workstation (Endpoint)
  
## Configuring the DC
1. Adding the Active Directory Domain Services configuration:
<img width="1871" height="921" alt="image" src="https://github.com/user-attachments/assets/79271401-6cec-461c-912e-72d9ae0f7878" />

2. Since I don't have a domain, I'm creating a new one:
   <img width="1769" height="1166" alt="image" src="https://github.com/user-attachments/assets/10bd510f-8497-4b25-9c70-81bbe919e23d" />

3. Adding the Active Directory Certificate Services Configuration
<img width="1620" height="821" alt="image" src="https://github.com/user-attachments/assets/f248d022-034c-46ba-bf06-57087a53699b" />

4. Added a Group Policy to disable the Defender.

5. Made the IP Static so I can add the two other VMs to the domain and work locally without using the internet.

6. Used the Static IP of the DC as a DNS on the Windows Workstations in order to connect them to the domain:
   <img width="1618" height="858" alt="image" src="https://github.com/user-attachments/assets/90f51b2f-8142-4478-a891-b83b0c406aef" />
