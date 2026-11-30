# AWS CI/CD Demo (Docker + Jenkins)

A small Flask website that is built, packaged with Docker, pushed to Docker Hub
and deployed on an AWS EC2 server automatically by a Jenkins pipeline.

Full step-by-step guide: see `AWS_CICD_Docker_Jenkins_Project_Guide.pdf`.

Before using the Jenkinsfile, replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username
and add a Jenkins credential with ID `dockerhub-creds`.
