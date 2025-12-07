# CI/CD Pipeline with Docker and Jenkins

This repository contains code for setting up a Continuous Integration/Continuous Deployment (CI/CD) pipeline using Docker and Jenkins. The pipeline automates the process of building, testing, and deploying applications, ensuring efficiency and consistency in software development workflows.

## Overview

The CI/CD pipeline involves the following steps:

Code Push to GitHub:
The process starts when I push new code or updates to the GitHub repository.

Jenkins Build Trigger:
Jenkins is connected to my GitHub repo, so it automatically detects any new commits and starts the build process.

Docker Image Build:
Jenkins uses Docker to build an image of the application, including all required files and dependencies.

Push to DockerHub:
After the image is successfully created, Jenkins pushes the new Docker image to DockerHub.

Status Update:
Jenkins updates the build status on GitHub so I can easily see whether the build was successful.

Notifications:
GitHub sends notifications about the build results, keeping me informed about the pipeline status.


