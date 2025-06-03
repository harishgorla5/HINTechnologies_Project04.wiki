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

* Download the installer from the [https://aws.amazon.com/cli/ official AWS CLI page].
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

### Step 5: Verify Configuration

Run the following command to verify the configuration:

<pre>
aws sts get-caller-identity
</pre>

If configured correctly, it will return your AWS account and user details.


## eksctl Configuration Steps
## kubectl Configuration Steps