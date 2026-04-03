# Linux-lab-03-Group-Based-Access-Control-Lab-data-shared-directories-

## Overview

This lab simulates a small company environment with:

- Multiple **teams** (dev, hr, project)
- Multiple **users**, including:
  - Single-team users
  - A multi-team user
- A shared **/data** directory with:
  - Proper group ownership
  - Least-privilege permissions
  - Group inheritance via `setgid`

The goal is to build a **realistic, enterprise-style** group-based access control model and validate it end-to-end.


## Step 1 — Create Groups  
Create the three team groups used for access control.  
```bash 
sudo groupadd devteam  
sudo groupadd hrteam  
sudo groupadd projectteam  
```
<img width="1587" height="809" alt="adding multtple groups" src="https://github.com/user-attachments/assets/69d08705-f9a5-4ce2-b61b-8191a04105de" />

## Step 2 — Create Users  
Create the users who will belong to one or more groups.  
*(Screenshot shows only some users; additional users person3–person9 were created as part of the lab.)*
```bash  
sudo useradd person1  
sudo useradd person2  
sudo useradd person3
sudo useradd person4
sudo useradd person5
sudo useradd person6
sudo useradd person7
sudo useradd person8
sudo useradd person9  
```
---
<img width="1582" height="885" alt="creating users" src="https://github.com/user-attachments/assets/472db8f5-1a8b-4c1e-9b53-1cf7686c6e46" />

## Step 3 — Create /data and Team Directories   
Make a directory for each team under /data.  
```bash  
sudo mkdir /data/devteam  
sudo mkdir /data/hrteam  
sudo mkdir /data/projectteam 
 ```
---
<img width="1585" height="821" alt="created data and team directories" src="https://github.com/user-attachments/assets/90d9366d-fe84-424b-b7d5-3ab02f38352f" />


## Step 4 — Set Ownership  
Set each directory to be owned by root and the correct team group.  
```bash 
sudo chown root:devteam /data/devteam  
sudo chown root:hrteam /data/hrteam  
sudo chown root:projectteam /data/projectteam  
```  
---
<img width="1576" height="850" alt="chown of folders" src="https://github.com/user-attachments/assets/8b134427-d3a1-4a20-a4d2-66947004ec13" />


## Step 5 — Set Permissions  
Give full access to owner and group, none to others.  
```bash 
sudo chmod 770 /data/devteam  
sudo chmod 770 /data/hrteam  
sudo chmod 770 /data/projectteam 
```
---
<img width="1589" height="878" alt="chnaged permissions" src="https://github.com/user-attachments/assets/dc8775a4-cf4e-4b33-8bdf-c082398c099c" />


## Step 6 — Enable Group Inheritance  
Ensure new files inherit the directory’s group automatically.  
```bash 
sudo chmod g+s /data/devteam  
sudo chmod g+s /data/hrteam  
sudo chmod g+s /data/projectteam 
```
---
<img width="1602" height="861" alt="added inheritence" src="https://github.com/user-attachments/assets/51d5b747-dbbf-4191-88db-87fdace354f3" />


## Step 7 — Assign Users to Groups  
Give each user the correct team memberships.  
```bash  
for user in person1 person2 person3; do sudo usermod -aG devteam $user; done
for user in person1 person4 person5 person6; do sudo usermod -aG hrteam $user; done
for user in person1 person7 person8 person9; do sudo usermod -aG projectteam $user; done
```
---
<img width="1606" height="941" alt="assigned users to groups" src="https://github.com/user-attachments/assets/3d944a60-5b39-46cc-8aef-360b2332e2e0" />


## Step 8 — Test Multi-Team User  
Verify person1 can access all team directories.  
```bash  
su - person1
```
---
<img width="1600" height="816" alt="verifying person1 has access to all 3 groups" src="https://github.com/user-attachments/assets/da414f88-4c10-4dc6-b779-62d2abf984ea" />


## Step 9 — Test Single-Team Users  
Verify person2 and person6 can only access their own team directory.  
```bash   
su - person2  
su - person6  
```
---
<img width="1573" height="761" alt="person2 can only access their set folder" src="https://github.com/user-attachments/assets/f70f3b44-1f38-4e35-be79-2a87c922a50e" />

<img width="1574" height="692" alt="person6" src="https://github.com/user-attachments/assets/6d30e12d-7807-4c59-876c-426453bcf041" />

