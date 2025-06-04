## Jenkins Setup 
1. Use the blow steps to complete jenkins setup 
2. Login to the jenkins server over the putty or vs-code or GUI 
<pre>wget https://raw.githubusercontent.com/harishgorla5/Project04/refs/heads/project4/jenkins-install.sh</pre>
3. Give the permissions 
<pre>chmod 777 jenkins-install.sh</pre>
4. Execute script
<pre>sh jenkins-install.sh</pre>
5. Login to the jenkins console 
<pre>http://hostname:8080</pre>

## Jenkins Slack Setup Integration

1. Login to jenkins and follow the below steps 
2. Install slack plugin 
![image](https://github.com/user-attachments/assets/0fe50c88-79de-4703-8f5f-c87fe44832eb)


![image](https://github.com/user-attachments/assets/e3c05c6a-4fdb-4eaf-966c-d62ea42a291d)

2. Do slack setup 
<pre>**Workspace Name** : hintechnologiesco</pre>

![image](https://github.com/user-attachments/assets/4a31ed35-a20b-4e9e-897c-9fadbca24b0a)

3. Add credentials : 
Below is the secret 
<pre>1DEqrmnSgJmtk8DLy6ZQ8PQh</pre>
![image](https://github.com/user-attachments/assets/25ddf16e-90e7-41e1-9fdf-03f4237d123c)

## Declarative Pipeline

1. Add docker secret to jenkins 

![image](https://github.com/user-attachments/assets/cfd83f9d-db39-431a-88a1-ad0224e30758)

2. Login to docker hub go to account settings and personal access tokens 

![image](https://github.com/user-attachments/assets/f45b732b-b17a-491a-b9a8-f480b8e9d20e)




