Project 04 – CI/CD Pipeline with Jenkins, Docker, Git, and Amazon EKS



**Description:**

This project demonstrates a complete DevOps pipeline that automates the process of building, containerizing, and deploying an application to a Kubernetes cluster hosted on Amazon EKS. It uses Jenkins for continuous integration and delivery (CI/CD), Docker for containerization, Git for source control, and Slack for deployment notifications.

The pipeline is triggered when developers push code to a Git repository. Jenkins automatically pulls the code, builds a Docker image using a base image, and pushes it to Docker Hub. Once the image is available, Jenkins deploys the application to Amazon EKS. After deployment, a Slack notification is sent to the team to confirm the status of the build and deployment process.





![Project04](https://github.com/user-attachments/assets/d2fb910d-e507-443a-a321-b3d9060338da)


