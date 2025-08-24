# oddball-code-challenge-repo-1756042640558

# Coding Challenge: DevOps Engineer Position

Welcome to your coding challenge, [User's Name]! As part of the interview process for the DevOps Engineer position at Oddball, we would like you to demonstrate your skills in automation, CI/CD practices, and infrastructure as code.

## Problem Description

You are tasked with improving an existing CI/CD pipeline for a simple application hosted on AWS. The application consists of a frontend and backend service, both containerized using Docker. Your goal is to identify and fix issues in the provided starter code, enhance the pipeline using GitHub Actions, and create infrastructure as code with Terraform.

## Requirements

1. **Fix Bugs**: Review the provided starter code files and identify any bugs or issues that may affect the CI/CD pipeline.
2. **Enhance CI/CD Pipeline**: Create a GitHub Actions workflow that builds, tests, and deploys both frontend and backend services.
3. **Infrastructure as Code**: Write Terraform scripts to set up the necessary AWS resources (ECS, S3, RDS, Lambda) for the application.
4. **Documentation**: Provide comments and documentation within your code to explain your thought process and decisions.

## Technical Specifications

- You will be provided with the following starter code files:
  - `Dockerfile-frontend`
  - `Dockerfile-backend`
  - `docker-compose.yml`
  - `.github/workflows/ci-cd.yml`
  - `main.tf` (Terraform configuration)

### Starter Code Files

**1. Dockerfile-frontend**
```dockerfile
# Dockerfile for frontend
FROM node:14

WORKDIR /app

COPY ./frontend/package.json ./
RUN npm install

COPY ./frontend/ ./

EXPOSE 3000
CMD ["npm", "start"]
```

**2. Dockerfile-backend**
```dockerfile
# Dockerfile for backend
FROM python:3.8

WORKDIR /app

COPY ./backend/requirements.txt ./
RUN pip install -r requirements.txt

COPY ./backend/ ./

EXPOSE 5000
CMD ["python", "app.py"]
```

**3. docker-compose.yml**
```yaml
version: '3'

services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile-frontend
    ports:
      - "3000:3000"
  
  backend:
    build:
      context: .
      dockerfile: Dockerfile-backend
    ports:
      - "5000:5000"
```

**4. .github/workflows/ci-cd.yml**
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

      - name: Build Frontend
        run: |
          cd frontend
          docker build -t my-frontend .

      - name: Build Backend
        run: |
          cd backend
          docker build -t my-backend .
```

**5. main.tf**
```hcl
# Terraform configuration for AWS
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-unique-bucket-name"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_rds_instance" "my_db" {
  identifier = "my-db"
  engine     = "mysql"
  instance_class = "db.t2.micro"
  allocated_storage = 20
}
```

## Evaluation Criteria

- **Bug Fixing**: Ability to identify and resolve issues in the starter code.
- **CI/CD Implementation**: Quality and effectiveness of the GitHub Actions workflow.
- **Infrastructure as Code**: Correctness and completeness of the Terraform scripts.
- **Documentation**: Clarity and comprehensiveness of comments and explanations in the code.

## Submission Instructions

1. Fork the repository provided for the challenge.
2. Implement your changes in a new branch.
3. Ensure all tests pass and that the CI/CD pipeline successfully executes.
4. Submit a pull request with a brief explanation of your changes and improvements.
5. Ensure to complete the challenge within 90 minutes. 

Good luck, [User's Name]! We look forward to seeing your solutions.