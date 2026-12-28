# CodeAlpha - CI/CD Pipeline Project

## 1. Introduction

This project is created as part of the CodeAlpha DevOps Internship.

The main aim of this project is to understand how a CI/CD pipeline works and how the build process can be automated.

I created a simple web application and used GitHub Actions to automate the checking of files and building of a Docker image.

## 2. Technologies Used

- HTML - To create the web page.
- Git - For version control.
- GitHub - To store the source code.
- GitHub Actions - To automate the workflow.
- Docker - To build the application image.
- Azure Pipelines - For the planned Azure pipeline configuration.

## 3. Project Structure

```text
CodeAlpha_CICD_Pipeline/
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── index.html
├── Dockerfile
├── azure-pipelines.yml
└── README.md
```

## 4. Working of the Pipeline

1. First, I created a simple website using HTML.
2. I uploaded the project files to GitHub.
3. I created a GitHub Actions workflow.
4. Whenever code is pushed to the main branch, the workflow runs automatically.
5. It checks whether the required files are available.
6. Docker builds an image of the web application.
7. GitHub Actions shows whether the build is successful or failed.

## 5. Testing Results

The GitHub Actions workflow was executed successfully.

- Repository Checkout: Successful
- Website File Checking: Successful
- Docker Image Build: Successful

## 6. Azure Deployment Status

The Azure Pipeline configuration has been prepared. However, deployment using Azure Container Registry and Azure App Service is still pending because Azure account access has not been completed.

## 7. Conclusion

Through this project, I learned the basic working of CI/CD pipelines. I also gained practical knowledge of GitHub, GitHub Actions, Docker and automated build processes.