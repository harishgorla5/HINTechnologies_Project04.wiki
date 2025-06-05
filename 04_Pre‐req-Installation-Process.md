# EKS Installation Guide

## Prerequisites 

Before you begin, ensure the following tools are installed and properly configured:

* '''AWS CLI''': Used to interact with AWS services.
* '''eksctl''': A simple CLI tool for creating clusters on EKS.
* '''kubectl''': Command-line tool to interact with the Kubernetes cluster.

## AWS Configuration Steps

###  Step 1: Create an IAM User 

1. Log in to the AWS Management Console.
2. Navigate to '''IAM > Users''' and click on '''Add user'''.
3. Provide a username (e.g., `eks-admin`).
4. Select '''Programmatic access''' as the access type.
5. Attach the '''AdministratorAccess''' policy (for personal accounts).  
   ''For project-specific work, assign only required permissions.''
6. Complete the user creation and save the '''Access Key ID''' and '''Secret Access Key'''.

### Step 2: Install AWS CLI 

You can download and install the AWS CLI in one of the following ways:

* Download the installer from the <pre>https://aws.amazon.com/cli/ official AWS CLI page</pre>.
* For Windows users:
  1. Choose the MSI installer (64-bit or 32-bit depending on your OS).
  2. Run the installer and follow the on-screen instructions.

### Step 3: Open Command Prompt

    * Press '''Win + R''', type `cmd`, and press Enter.

### Step 4: Configure AWS CLI 

    In the Command Prompt, run the following command:
    <pre>
    aws configure
    </pre>

You will be prompted to enter:

1. '''AWS Access Key ID'''
2. '''AWS Secret Access Key'''
3. '''Default region name''' (e.g., `us-east-1`)
4. '''Default output format''' (e.g., `json`, `text`, or `table`)

      ![image](https://github.com/user-attachments/assets/aee0a71e-e8eb-46eb-bc37-cb83be95041a)


### Step 5: Verify Configuration
    Run the following command to verify the configuration:
    <pre>
    aws sts get-caller-identity
    </pre>
    * If configured correctly, it will return your AWS account and user details.


## AWS Configuration Steps for linux server [To this project perform in jenkins server]

1. Download AWS CLI v2 installer
   <pre>curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" </pre>
2. # Unzip the installer
   <pre>unzip awscliv2.zip</pre>
3. Install AWS CLI v2
   <pre>sudo ./aws/install</pre>
4. Create a soft link 
   <pre>sudo ln -s /usr/local/bin/aws /usr/bin/aws </pre>
5. Validate the jenkins version
   <pre>aws --version</pre>



## eksctl Configuration Steps

###  Step 1: First install eksctl on windows , download from the below and extract into **c:/eksctl**  drive
     
     <pre>
     Download link : https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_windows_amd64.zip
     </pre>

     ![image](https://github.com/user-attachments/assets/92f332ad-bb81-47dc-8b57-b7bbdcab003e)

###  Step 2: Add the same to the system environment variables 
    
      ![image](https://github.com/user-attachments/assets/d9d50705-6e9a-43ba-89be-92fe1fa00faa)

###  Step 3:Now check the eksctl version , in command prompt or in vscode
     
     <pre>
     eksctl version -client
     </pre>
    
     ![image](https://github.com/user-attachments/assets/8ee58e98-0f37-4e97-bdf5-22cb34efe168)



## kubectl Configuration Steps For Windows 

1. Follow the document
   <pre>
   https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/
   </pre>
2. I used the direct file 
   <pre>
   curl.exe -LO "https://dl.k8s.io/release/v1.32.0/bin/windows/amd64/kubectl.exe"
   </pre>
3. Check the version
   <pre>
   kubectl version --client
   </pre>
   ![image](https://github.com/user-attachments/assets/4ab151c1-ff79-4737-8f19-8a712155b7d7)

## Install and Set Up kubectl on Linux
1. Download the latest release with the command:
   <pre>curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"</pre>
2. Install kubectl
   <pre>sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl</pre>
3. Change the permissions
   <pre>
   chmod +x kubectl
   mkdir -p ~/.local/bin
   mv ./kubectl ~/.local/bin/kubectl
   </pre>
4. Test to ensure the version you installed is up-to-date:
   <pre>kubectl version --client</pre>


