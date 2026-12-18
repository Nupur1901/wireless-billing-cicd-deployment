# Wireless Billing System — CI/CD & Containerised Deployment

A wireless billing system for a next-generation customer care and billing environment, built to make it easier to design, deliver and bill the products and services customers want. The project focuses on **CI/CD and containerised deployment** using **6 DevOps tools** across **7 AWS services**.

## Technologies

**DevOps:** Git · Maven · Jenkins · Docker · Docker Compose · Ansible · CI/CD

**Cloud:** AWS EC2 · ECS · ELB · Auto Scaling · S3 · CloudWatch · RDS

**Database:** MySQL

## Deployment flow

Source code (Git) -> Build (Maven) -> CI pipeline (Jenkins) -> Container image (Docker / Docker Compose) -> Configuration and deployment (Ansible) -> AWS deployment (EC2 / ECS behind ELB, Auto Scaling) -> MySQL on Amazon RDS. Monitoring: Amazon CloudWatch. Storage: Amazon S3.

## What I worked on

- Applied **CI/CD practices** using Git, Maven and Jenkins for build automation.
- **Containerised** the application using Docker and Docker Compose.
- Used **Ansible** for configuration and deployment tasks.
- Deployed on AWS using **EC2, ECS, ELB and Auto Scaling** for availability and scaling.
- Used **Amazon RDS (MySQL)** as the managed database and **S3** for storage.
- Monitored the deployment with **Amazon CloudWatch**.

## Key concepts practised

Continuous integration and continuous delivery; build automation with Maven; containerisation with Docker; configuration management with Ansible; load balancing and auto scaling on AWS; managed databases and cloud monitoring.

## Future improvements

Infrastructure as Code with Terraform; Kubernetes deployment; automated testing and code-quality gates in the pipeline; centralised logging and alerting.

## Author

Nupur Patil — aspiring Cloud & DevOps Engineer
