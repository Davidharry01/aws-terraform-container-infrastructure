\# AWS Terraform Container Infrastructure



\## Project Overview



This project demonstrates the deployment of a containerized web application on AWS using Infrastructure as Code (IaC).



The infrastructure is being built with Terraform and includes a custom VPC, public and private subnets across multiple Availability Zones, route tables, security groups, an Application Load Balancer architecture, Amazon ECR, and Amazon ECS with AWS Fargate.



The application is containerized using Docker and stored in Amazon Elastic Container Registry (ECR).



\## Project Goals



\- Build AWS infrastructure using Terraform instead of manually creating resources in the AWS Console.

\- Deploy infrastructure across multiple Availability Zones.

\- Containerize a web application using Docker.

\- Store Docker images in Amazon ECR.

\- Deploy containers using Amazon ECS with AWS Fargate.

\- Route application traffic through an Application Load Balancer.

\- Implement monitoring using Amazon CloudWatch.

\- Implement a CI/CD workflow for automated application deployment.



\## Technologies Used



\- AWS

\- Terraform

\- Docker

\- Amazon ECR

\- Amazon ECS

\- AWS Fargate

\- Application Load Balancer

\- Amazon CloudWatch

\- Git

\- GitHub

\- PowerShell



\## Current Project Status



Completed:



\- Terraform project initialization

\- Custom VPC

\- Two public subnets across two Availability Zones

\- Two private subnets across two Availability Zones

\- Internet Gateway

\- Public and private route tables

\- Route table associations

\- Application Load Balancer security group

\- Application security group

\- Application Load Balancer target group

\- Amazon ECR repository

\- Docker application files

\- Docker image built and tested locally

\- Docker image pushed to Amazon ECR

\- Git repository initialized

\- Project source code pushed to GitHub



In Progress:



\- ECS cluster and Fargate deployment

\- Application Load Balancer deployment

\- CloudWatch logging and monitoring

\- CI/CD pipeline



\## Architecture



The application is designed using a multi-AZ AWS architecture.



\### Application Traffic Flow



Internet User  

↓  

Application Load Balancer  

↓  

HTTP Listener (Port 80)  

↓  

Target Group  

↓  

ECS Fargate Task  

↓  

Docker Container  

↓  

Nginx Web Application



\### Container Deployment Flow



Application Files  

↓  

Docker Image  

↓  

Amazon ECR  

↓  

Amazon ECS  

↓  

AWS Fargate  

↓  

Running Container



\### Network Architecture



\- VPC CIDR: `10.0.0.0/16`

\- Public Subnet 1: `10.0.1.0/24` - `us-east-1a`

\- Public Subnet 2: `10.0.2.0/24` - `us-east-1b`

\- Private Subnet 1: `10.0.3.0/24` - `us-east-1a`

\- Private Subnet 2: `10.0.4.0/24` - `us-east-1b`

\- Application Load Balancer designed for the public subnets

\- ECS Fargate tasks designed for the application tier

\- Application security group accepts HTTP traffic only from the ALB security group



\## Docker and Amazon ECR



The web application was containerized using Docker with an Nginx Alpine base image.



The Docker image was built locally and tested before being uploaded to Amazon ECR.



\### Docker Build



The image was built using:



```bash

docker build -t terraform-project-app .

```

\## ECR Authentication Troubleshooting



While pushing the Docker image to Amazon ECR, I encountered an authentication issue when using the standard AWS-recommended Docker login command:



```powershell

aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ECR-REGISTRY>

```



Docker returned:



```text

400 Bad Request

```



\### Troubleshooting Performed



To isolate the issue, I performed several troubleshooting steps:



\- Verified that the AWS CLI was installed and working.

\- Verified the authenticated AWS identity.

\- Confirmed that the correct AWS region and ECR registry were being used.

\- Confirmed that AWS was successfully generating an ECR authentication password.

\- Verified that Docker Desktop and the Docker daemon were running.

\- Verified the active Docker context.

\- Tested authentication using the default AWS CLI profile.

\- Tested Docker authentication with a clean Docker configuration.

\- Confirmed that the ECR authentication credentials themselves were valid.



The AWS ECR password was being generated successfully, but Docker authentication continued to return `400 Bad Request` when the password was passed through `--password-stdin` in my Windows PowerShell environment.



\### Workaround



I stored the ECR password in a PowerShell variable:



```powershell

$password = aws ecr get-login-password --region us-east-1

```



I then authenticated Docker using the generated password directly:



```powershell

docker login --username AWS --password "$password" <ECR-REGISTRY>

```



Docker successfully authenticated:



```text

Login Succeeded

```



> \*\*Security Note:\*\* `--password-stdin` is the preferred authentication method because passing credentials directly on the command line can expose them through command history or process information. The direct password method was used only as a troubleshooting workaround.



After successful authentication, I tagged the local Docker image with the ECR repository URI and pushed it to Amazon ECR:



```powershell

docker tag terraform-project-app:latest <ECR-REPOSITORY-URI>:latest

docker push <ECR-REPOSITORY-URI>:latest

```



The Docker image was successfully uploaded to Amazon ECR and is ready to be used by Amazon ECS.

## Amazon ECS Fargate Deployment

After pushing the Docker image to Amazon ECR, I deployed the application using Amazon ECS with AWS Fargate.

The ECS architecture includes:

- An ECS cluster to manage the containerized application.
- An ECS task definition that defines the Docker image, CPU, memory, networking, container port, and CloudWatch logging configuration.
- An ECS service configured to maintain two running Fargate tasks.
- Fargate tasks deployed across private subnets in multiple Availability Zones.
- An ECS task execution IAM role allowing Fargate to pull the Docker image from Amazon ECR and send container logs to Amazon CloudWatch.
- `awsvpc` networking, which provides each Fargate task with its own network interface and private IP address.

The Fargate tasks do not receive public IP addresses. Internet-facing traffic reaches the application through the Application Load Balancer rather than connecting directly to the containers.

## Application Load Balancer and Network Architecture

The application is deployed across a multi-AZ VPC architecture.

The Application Load Balancer (ALB) is deployed in two public subnets and accepts HTTP traffic on port 80. The ALB listener forwards incoming requests to an ECS target group configured with IP targets.

The ECS Fargate tasks run in private subnets and do not receive public IP addresses. The application security group allows inbound port 80 traffic only from the ALB security group.

For outbound connectivity, the private subnets use a NAT Gateway deployed in a public subnet. This allows the Fargate tasks to reach services such as Amazon ECR and Amazon CloudWatch without exposing the tasks directly to the internet.

Application traffic follows this path:

Browser → Internet Gateway → Application Load Balancer → Target Group → ECS Fargate Tasks → Docker/Nginx Container

Outbound traffic from the private tasks follows:

ECS Fargate Task → Private Route Table → NAT Gateway → Internet Gateway → AWS Services / Internet

## CI/CD with GitHub Actions

I implemented a CI/CD pipeline using GitHub Actions to automatically build and deploy application changes to Amazon ECS Fargate.

The workflow is triggered whenever a new commit is pushed to the `main` branch.

The pipeline performs the following steps:

1. Checks out the latest application code from the GitHub repository.
2. Authenticates to AWS using GitHub OIDC and an IAM deployment role, avoiding the need to store long-lived AWS access keys in GitHub.
3. Authenticates Docker to Amazon ECR.
4. Builds a new Docker image from the application source code and Dockerfile.
5. Tags the Docker image using the Git commit SHA.
6. Pushes the new Docker image to Amazon ECR.
7. Updates the ECS task definition with the new Docker image.
8. Deploys the new task definition revision to the ECS service.
9. ECS Fargate replaces the existing tasks with tasks running the updated application image.

The automated deployment flow is:

Application Change → Git Commit → Git Push → GitHub Actions → Docker Build → Amazon ECR → ECS Task Definition → ECS Fargate → Application Load Balancer

### CI/CD Validation

To validate the pipeline, I modified `app/index.html` locally and committed and pushed the change to the `main` branch.

No Docker build, ECR push, or ECS deployment commands were run manually.

GitHub Actions automatically built and pushed the new Docker image and deployed the updated application to Amazon ECS Fargate.

The application successfully updated through the Application Load Balancer and displayed:

> Successfully deployed automatically with GitHub Actions CI/CD!

This confirmed that the CI/CD pipeline was working end-to-end.

## Troubleshooting and Lessons Learned

### ECS Service Not Registering Targets with the ALB

During the initial ECS deployment, the Application Load Balancer returned:

`503 Service Temporarily Unavailable`

The ECS tasks were running successfully, but the target group showed zero registered targets.

I traced the issue to the Terraform configuration and found that the `load_balancer` block had accidentally been placed outside the `aws_ecs_service` resource.

After moving the block inside the ECS service resource, `terraform plan` showed an in-place update to the service. After applying the change, ECS registered the Fargate task IP addresses with the target group and the application became accessible through the ALB.

### GitHub Actions OIDC Authentication

During CI/CD configuration, GitHub Actions initially failed while assuming the AWS deployment role with:

`Not authorized to perform sts:AssumeRoleWithWebIdentity`

I investigated the GitHub OIDC subject claim and discovered that the repository used GitHub's immutable subject claim format.

I updated the AWS IAM role trust policy so that its `sub` condition matched the subject claim issued by GitHub.

After updating the trust relationship, GitHub Actions successfully assumed the AWS IAM deployment role using temporary OIDC credentials without requiring long-lived AWS access keys.

### Infrastructure Availability During Deployment

The CI/CD deployment also failed when the ECS target group was not associated with an active Application Load Balancer because cost-sensitive infrastructure had previously been disabled.

I used Terraform to recreate the required ALB, listener, NAT Gateway, and routing resources before rerunning the deployment.

After restoring the infrastructure and setting the ECS service desired count to two tasks, the complete CI/CD deployment succeeded.