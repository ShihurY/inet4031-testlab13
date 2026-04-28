# Lab 13: Kubernetes and Desired State
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

This is a simple ticket system made of three parts: Apache (web server), Flask (application logic), and MariaDB (database). Users access a website to create and view support tickets. Apache serves the page, Flask handles requests, and MariaDB stores the data.

All components run in separate Docker containers and communicate through Docker Compose.

# Prerequisites

Before running this project, the VM must be ready for Docker:

* Docker installed and running
* Docker Compose installed
* Port 80 free
* .env file created

# Getting Started

To run the application, the first step is to obtain the project files by cloning the repository to your local machine.

After that, a configuration file needs to be created by copying the example file and filling in database credentials such as usernames and passwords.

Once configuration is complete, the environment must be ready by ensuring no other service is using the required web port.

After setup is complete, the full application stack can be started using Docker Compose, which builds and launches all containers at the same time.

When everything is running, the application can be accessed through a web browser using the local machine or virtual machine address.

# Configuration

The project uses a special configuration file to store sensitive information like database credentials.

This file is not included in the repository because it contains private information such as passwords and connection details.

Instead, users create their own version based on an example file provided in the project.

The configuration controls how the Flask application connects to the MariaDB database, including the database name, username, and password.

Without this file, the backend will not be able to connect to the database and the application will not function correctly.

# Verification

To check if everything is running correctly, you look at the containers using Docker Compose.

The output should show all three services: db, app, and web.

The db and app containers should be marked as Up and healthy, meaning they are running properly and passing their checks. The web container should just show Up, since it doesn’t have a health check configured.

If all three are running like that, the stack is working correctly.

# Feedback (Optional)

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that we missed that you'd love for us to touch on! This will help us improve the INET 4031 lab experience. We appreciate everything we can get!  -->

# Lab 13 Update

For Lab 13, this application was moved from Docker Compose to Kubernetes using k3s. Instead of running everything as containers managed by Docker Compose, the application is now defined using Kubernetes Deployments and Services.

Kubernetes manages the Flask app, Apache web server, and MariaDB database as separate pods. It also handles self-healing, meaning if a pod crashes or is deleted, Kubernetes automatically recreates it to maintain the desired state.

# Kubernetes Deployment

First, create the namespace and set up the secrets for the database:

*kubectl create namespace ticket-app*
*bash create-secret.sh*

Next, apply all Kubernetes configuration files from the k8s/ directory. This starts the Deployments and Services for the full application:

*kubectl apply -f k8s/*

Finally, verify that everything is running correctly by checking the pods in the namespace:

*kubectl get pods -n ticket-app*

This confirms that all services (Flask, Apache, and MariaDB) are running properly in the cluster.

# Access Dashboard

URL: http://192.168.56.5:30080
