# CommerceOps Infrastructure

## Overview

CommerceOps Infrastructure is a production-minded
DevOps portfolio project that automates the provisioning,
configuration, deployment, security and monitoring of an
e-commerce application on AWS.

## Objectives

- Provision reproducible AWS infrastructure using Terraform.
- Automate server configuration using Ansible.
- Deploy PrestaShop and MySQL using Docker Compose.
- Secure infrastructure and application communication.
- Implement persistent storage and backup procedures.
- Validate infrastructure through GitHub Actions.
- Monitor application and infrastructure health.

## Technology Stack

- AWS
- Terraform
- Ansible
- Docker
- Docker Compose
- PrestaShop
- MySQL
- GitHub Actions
- Amazon CloudWatch

## Architecture

Version 1 uses a single EC2 instance with a containerised
application and database.

Version 2 introduces Amazon RDS in private subnets
and HTTPS for the application endpoint.

## Project Status

Phase 1: Architecture and repository foundation.

## Author

Olayenikan Michael
