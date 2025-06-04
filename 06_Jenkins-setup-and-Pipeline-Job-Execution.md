## Jenkins Setup 
1. Follow the steps below to complete the Jenkins setup.
2. Log in to the Jenkins server
   * Use PuTTY, VS Code, or any terminal/GUI to connect to your Jenkins host.  
3. Download the Jenkins Installation Script
   * Run the following command:
   <pre>wget https://raw.githubusercontent.com/harishgorla5/Project04/refs/heads/project4/jenkins-install.sh</pre>
4. Set Script Permissions
   * Make the script executable:
   <pre>chmod 777 jenkins-install.sh</pre>
5. Execute the Installation Script
   * Run the script to install Jenkins:
   <pre>sh jenkins-install.sh</pre>
6. Login to the jenkins console 
   * Open your browser and navigate to:
   <pre>http://hostname:8080</pre>

## Jenkins Slack Setup Integration

1. Log in to Jenkins
   * Open your Jenkins dashboard and follow the steps below.
2. Install the Slack Plugin
   * Navigate to Manage Jenkins → Manage Plugins and install the Slack Notification plugin.
    ![image](https://github.com/user-attachments/assets/0fe50c88-79de-4703-8f5f-c87fe44832eb)

    ![image](https://github.com/user-attachments/assets/e3c05c6a-4fdb-4eaf-966c-d62ea42a291d)
3. Configure Slack Settings
   * Set up your Slack workspace and integration details:
   <pre>**Workspace Name** : hintechnologiesco</pre>
   ![image](https://github.com/user-attachments/assets/4a31ed35-a20b-4e9e-897c-9fadbca24b0a)

4. Add Slack Credentials in Jenkins
   * Use the following Slack token (as a secret text credential in Jenkins):
   <pre>1DEqrmnSgJmtk8DLy6ZQ8PQh</pre>
   ![image](https://github.com/user-attachments/assets/25ddf16e-90e7-41e1-9fdf-03f4237d123c)

## Jenkins Docker Setup Integration

1. Log in to Docker Hub
   * Navigate to your Docker Hub account settings and generate a Personal Access Token under the Security section.
   ![image](https://github.com/user-attachments/assets/f45b732b-b17a-491a-b9a8-f480b8e9d20e)

2. Add Docker Credentials in Jenkins
   * Go to Jenkins → Manage Jenkins → Credentials and add a new Docker Hub credential.
     <pre>project4</pre>
   ![image](https://github.com/user-attachments/assets/cfd83f9d-db39-431a-88a1-ad0224e30758)


## Jenkins AWS Setup Integration
1. Add AWS Credentials in Jenkins
   * Go to Jenkins → Manage Jenkins → Credentials and add a new credential with the following details:
    <pre>aws-creds</pre>
   * Here *Access key* is Username and *Secret Access* is Password
   ![image](https://github.com/user-attachments/assets/e030c032-3e2d-41a8-a741-2dd4a23bd20a)

## Declarative Pipeline

1. Download or Copy the Pipeline File
   * Use the following URL to access the Jenkins declarative pipeline file:
   <pre>https://raw.githubusercontent.com/harishgorla5/Project04/refs/heads/project4/git-declarative-pipeline</pre>
2. Install the Stage View Plugin
   * Install the Stage View plugin in Jenkins to visualize and validate pipeline stages.
3. Build the Pipeline
    * Once configured, trigger the build and observe the pipeline execution stages.
   ![image](https://github.com/user-attachments/assets/0523074a-ba2e-4a50-93e7-1530042c60f3)

## Application Validation
1. Check the Pods from Command Prompt
   * Run the following command to view the list of running pods:
   <pre>kubectl get pods</pre>
   ![image](https://github.com/user-attachments/assets/e478d991-7af0-48b2-9261-dd3af37e132f)
2. Check the Services
   * To list all Kubernetes services, run:
   <pre>kubectl get svc</pre>
   ![image](https://github.com/user-attachments/assets/30de8775-e929-4ce3-a03f-27401cd17a08)
3. Access the Application via ELB
   * Use the ELB DNS name to open the deployed application in a browser:
   <pre>elb-name</pre>
   ![image](https://github.com/user-attachments/assets/1e6ad824-6478-48e9-b4e7-aa3e3e23a119)
4. Validate Job Status on Slack Channel
   * Check the Slack channel for job notifications and status updates:
   ![image](https://github.com/user-attachments/assets/4315fff3-d0a8-4fdd-9509-ecd4622fb4d0)