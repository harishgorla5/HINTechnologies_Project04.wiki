# Create EKS Cluster with Two Worker Nodes

* Open the Command Prompt or VS Code terminal, and execute the following command:

<pre>
eksctl create cluster --name batch070-eks --region ap-south-1 --nodegroup-name batch070 --node-type t3.small --managed --nodes 2
</pre>

* You can observe the cluster creation progress in the AWS Console → EKS section.

* ''Note: Cluster creation typically takes 10 to 15 minutes to complete.''

## Description of the Command 

Below is a breakdown of the command and its options:

1. '''eksctl create cluster''':  
   Base command used to create an Amazon EKS cluster using the `eksctl` CLI tool.

2. '''--name batch070-eks''':  
   Specifies the name of the EKS cluster.

3. '''--region ap-south-1''':  
   Defines the AWS region where the cluster will be created (e.g., Mumbai).

4. '''--nodegroup-name batch070''':  
   Sets the name of the node group (i.e., the group of worker nodes).

5. '''--node-type t3.small''':  
   Specifies the EC2 instance type for each worker node (here, `t3.small` is chosen for cost-effectiveness).

6. '''--managed''':  
   Indicates that the node group will be a managed group. AWS handles provisioning and lifecycle.

7. '''--nodes 2''':  
   Defines the number of worker nodes to be created (in this case, 2 nodes).

## Scaling the Node Group

To scale the node group to 3 nodes after creation, run the following command:

<pre>
eksctl scale nodegroup --cluster=batch070-eks --name=batch070 --nodes=3 --region=ap-south-1
</pre>

## Validate the EKS Setup 

* Once the cluster is created, validate the nodes using:

* Download kube-config from eks cluster to your machine 
<pre>
aws eks --region ap-south-1 update-kubeconfig --name batch072-eks 


kubectl get nodes
</pre>

![image](https://github.com/user-attachments/assets/d06755e2-893f-4d30-b491-793efa06a97c)


## Deleting the Cluster
* To delete the cluster and all associated resources, use:
<pre>
eksctl delete cluster --name batch070-eks --region ap-south-1
</pre>

