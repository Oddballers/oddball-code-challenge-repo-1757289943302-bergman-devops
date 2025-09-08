# oddball-code-challenge-repo-1757289943302-bergman-devops

# Coding Challenge

## Problem Description

Hello Josh! As a junior DevOps Engineer, you will be tasked with implementing CI/CD pipelines using GitHub Actions and Terraform. Your goal is to automate the deployment of a simple web application to an AWS environment. This challenge will test your ability to work with CI/CD tools, cloud infrastructure, and automation scripts. 

You will be provided with starter code files that contain some bugs that you’ll need to identify and fix. The web application consists of a simple Dockerized Node.js application that serves a static HTML page. Your task is to set up a CI/CD pipeline that builds the Docker image, pushes it to AWS ECR, and deploys it to an ECS cluster. 

## Requirements

1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds a Docker image from the provided code.
   - Pushes the Docker image to AWS Elastic Container Registry (ECR).
   - Deploys the application to AWS Elastic Container Service (ECS).

2. **Terraform Configuration**: Use Terraform to set up the necessary AWS infrastructure, including:
   - An ECR repository.
   - An ECS cluster.
   - A task definition for the Docker container.
   - A service to run the task.

3. **Ansible Playbook**: Write an Ansible playbook to configure the AWS environment if necessary.

You will need to document your process and provide a brief explanation of how you approached the problem.

## Technical Specifications

- **Language**: JavaScript for the Node.js application, Terraform for infrastructure provisioning, and YAML for GitHub Actions workflows.
- **Tools**: GitHub Actions, AWS (ECR, ECS), Docker, and Terraform.
- **Expected Output**: A working CI/CD pipeline that successfully deploys the application to AWS.

### Starter Code Files

1. **app.js** (Node.js application):
   ```javascript
   const express = require('express');
   const app = express();
   const PORT = process.env.PORT || 3000;

   app.get('/', (req, res) => {
       res.send('<h1>Hello, World!</h1>');
   });

   app.listen(PORT, () => {
       console.log(`Server is running on port ${PORT}`);
   });
   ```

2. **Dockerfile**:
   ```dockerfile
   FROM node:14

   WORKDIR /app
   COPY . /app

   RUN npm install
   CMD ["node", "app.js"]
   ```

3. **.github/workflows/deploy.yml**:
   ```yaml
   name: CI/CD Pipeline

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - name: Check out code
           uses: actions/checkout@v2

         - name: Build Docker image
           run: docker build -t my-app .

         - name: Log in to Amazon ECR
           run: aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.us-west-2.amazonaws.com

         - name: Tag and push image to ECR
           run: |
             docker tag my-app:latest <your-account-id>.dkr.ecr.us-west-2.amazonaws.com/my-app:latest
             docker push <your-account-id>.dkr.ecr.us-west-2.amazonaws.com/my-app:latest

     deploy:
       runs-on: ubuntu-latest
       needs: build
       steps:
         - name: Deploy to ECS
           run: |
             # Add your ECS deployment commands here
             echo "Deploying to ECS..."
   ```

4. **main.tf** (Terraform configuration):
   ```hcl
   provider "aws" {
       region = "us-west-2"
   }

   resource "aws_ecr_repository" "my_repo" {
       name = "my-app"
   }

   resource "aws_ecs_cluster" "my_cluster" {
       name = "my-cluster"
   }

   resource "aws_ecs_task_definition" "my_task" {
       family                   = "my-task"
       container_definitions    = jsonencode([{
           name      = "my-app"
           image     = "${aws_ecr_repository.my_repo.repository_url}:latest"
           memory    = 512
           cpu       = 256
           essential = true
           portMappings = [{
               containerPort = 3000
               hostPort      = 3000
           }]
       }])
   }

   resource "aws_ecs_service" "my_service" {
       name            = "my-service"
       cluster         = aws_ecs_cluster.my_cluster.id
       task_definition = aws_ecs_task_definition.my_task.arn
       desired_count   = 1
   }
   ```

## Evaluation Criteria

- **Functionality**: The CI/CD pipeline works as expected and successfully deploys the application to AWS.
- **Code Quality**: The code is clean, well-organized, and follows best practices.
- **Documentation**: Clear documentation explaining your approach, any challenges faced, and how you resolved them.
- **Bug Fixes**: Identification and resolution of bugs in the provided starter code files.

## Submission Instructions

1. Fork this repository and implement the changes in your fork.
2. Ensure all bugs are fixed, and the CI/CD pipeline is working.
3. Document your process in a `README.md` file.
4. Create a pull request to submit your solution.

Good luck, Josh! We look forward to seeing your solution.