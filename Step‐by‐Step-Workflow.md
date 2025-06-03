== 🧭 Step-by-Step Workflow ==

✅ Step 1: CI/CD Setup in Jenkins
* '''Action:''' DevOps Admin configures Jenkins.
* '''Goal:''' Automate pulling code, building Docker images, deploying to EKS, and sending Slack updates.
* '''Tools Involved:''' Jenkins plugins (Git, Docker, Kubernetes CLI, Slack notifier).



✅ Step 2: Download Docker Base Image
* '''Action:''' Jenkins pulls a base Docker image (like python, node, or nginx) from Docker Hub.
* '''Goal:''' Use this image as the foundation for your application container.



✅ Step 3: Get Code from Git
* '''Action:''' Jenkins clones the Git repo (RAW source code).
* '''Goal:''' Retrieve the latest code to build and package.


✅ Step 4: Build Docker Image
* '''Action:''' Jenkins uses a Dockerfile to build a new Docker image.
* '''Goal:''' Containerize the application.



✅ Step 5: Push Image to Docker Hub
* '''Action:''' Jenkins pushes the built Docker image to Docker Hub.
* '''Goal:''' Make the image accessible for deployment.



✅ Step 6: Deploy to Amazon EKS
* '''Action:''' Jenkins uses kubectl or eksctl to deploy the Docker image to an EKS cluster.
* '''Goal:''' Host the application on a Kubernetes-managed environment.



✅ Step 7: Slack Notification
* '''Action:''' Jenkins sends a Slack message to the team.
* '''Goal:''' Notify success or failure of deployment.
