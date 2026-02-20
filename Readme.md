# CI/CD Pipeline with Docker + GitHub Actions + EC2

## Overview

This project demonstrates a fully automated CI/CD pipeline where application code is containerized using Docker and automatically deployed to an AWS EC2 instance using GitHub Actions.

## Architecture

Developer → GitHub → GitHub Actions → Docker Hub → AWS EC2 → Running Container

## Technologies Used

- AWS EC2
- Docker
- GitHub Actions
- Python Flask
- Linux

## Pipeline Flow

1. Developer pushes code to main branch
2. GitHub Actions builds Docker image
3. Image pushed to Docker Hub
4. EC2 pulls latest image
5. Container restarted automatically

## Features

✔ Automated build  
✔ Automated deployment  
✔ Zero manual intervention  
✔ Production-ready container setup  
✔ Secure credential handling using GitHub Secrets  

## Business Value

- Faster deployments
- Reduced human error
- Scalable infrastructure
- DevOps best practices implementation