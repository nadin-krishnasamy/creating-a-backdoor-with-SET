# creating-a-backdoor-with-SET
creating a backdoor with SET - Ethical Hacking Techniques course

# AIM:
To Create a backdoor with Social Engineering Toolkit (SET)

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode


### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:
Social Engineering attacks are the various cons used by the hackers to trick people into providing sensitive data to the attackers. 
The command sudo setoolkit in the prompt gives menu with set prompt:
## OUTPUT
<img width="568" height="425" alt="image" src="https://github.com/user-attachments/assets/3cc4be67-af9c-4577-b5f9-57646bfa9ee9" />



The command sudo setoolkit in the prompt gives menu with set prompt. Select menu1 for Social Engineering Attacks:
## OUTPUT

<img width="572" height="240" alt="image" src="https://github.com/user-attachments/assets/a6cbbd27-35b2-422d-b1b8-f91caafb8b58" />


It displays the following menu and select 2 for Website Attack Vectors:
## OUTPUT

<img width="1038" height="437" alt="image" src="https://github.com/user-attachments/assets/659c0c73-b01f-4aa5-af77-fee273504195" />


The Credential Harvester Attack Method displays the following menu. In this menu1 for Web Templates is selected:
## OUTPUT
<img width="626" height="255" alt="image" src="https://github.com/user-attachments/assets/dd48663e-a581-427a-9dea-4470f8bf3048" />



It shows the following screen in which the ip address of the attacker need to be given which is the default value:
## OUTPUT

<img width="698" height="301" alt="image" src="https://github.com/user-attachments/assets/18800774-a9dc-42e2-92b7-86036a545584" />



It shows the following screen in which the option Google can be selected:
## OUTPUT


<img width="696" height="347" alt="image" src="https://github.com/user-attachments/assets/0fbd09f5-27be-4bea-bc8f-176dfb77ccab" />



SET starts my Kali Linux Webserver on port 80, with the fake Google account login page. The setup is done:
## OUTPUT

<img width="1025" height="201" alt="image" src="https://github.com/user-attachments/assets/427e9f0a-fe21-4a49-a1fb-23f9e8bc01b2" />



In windows IE, on giving the url http://192.168.1.2 (use appropriate IP address), the fake Google page is displayed. The victim can enter the username and password
## OUTPUT
<img width="1040" height="517" alt="image" src="https://github.com/user-attachments/assets/3a71c582-c135-447f-a39e-a0f485edaab8" />


SET logs the information regarding the Google credentials:
## OUTPUT

<img width="1042" height="412" alt="image" src="https://github.com/user-attachments/assets/050b484b-3459-4376-b2ff-d51331d54463" />




## RESULT:
The Social Engineering Toolkit (SET) is used to create backdoor is  examined successfully
