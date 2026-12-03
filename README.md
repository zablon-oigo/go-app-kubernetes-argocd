## GitOps-Driven Go Application Deployment on Kubernetes with Argo CD

# GitOps-Driven Go Application Deployment on Kubernetes with Argo CD

![Go](https://img.shields.io/badge/Go-1.23+-00ADD8?logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Latest-2496ED?logo=docker&logoColor=white)
![Docker Hub](https://img.shields.io/badge/Docker_Hub-Image_Registry-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Latest-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?logo=github-actions&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?logo=git&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-Configuration-CB171E?logo=yaml&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)

This project demonstrates an automated CI/CD and GitOps workflow for deploying a Go application to Kubernetes.

The application is containerized using Docker, and GitHub Actions automates the build and publishing process by creating Docker images and pushing them to Docker Hub.

Argo CD continuously monitors the Kubernetes configuration repository and automatically synchronizes changes with the Kubernetes cluster, ensuring that the deployed application matches the desired state defined in Git.

The project demonstrates how to combine CI/CD automation with GitOps principles to simplify application delivery and Kubernetes deployment management.


#### Architecture Diagram
<img width="1009" height="463" alt="go-k8 excalidraw" src="https://github.com/user-attachments/assets/42fde47d-f62a-44cf-a78b-e3b240587dd6" />


#### ArgoCD
Argo CD  detects changes and synchronize the application deployment with the Kubernetes cluster

<img width="1563" height="388" alt="demo" src="https://github.com/user-attachments/assets/85e356e1-7a25-4964-9698-b87b7859eabd" />
