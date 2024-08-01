Welcome to the MLOps Wiki!
This wiki provides an overview of the MLOps project, which aims to automate the machine learning lifecycle using GitHub Actions.
CI/CD Pipeline
The project uses a GitHub Actions pipeline (defined in .github/workflows/ci-pipeline.yml) to automate the following steps:
Checkout code: Clone the repository using actions/checkout@v4
 
Set up Python environment: Install Python 3.8 using actions/setup-python@v4

Install dependencies: Install required packages using pip

Run tests: Execute tests using pytest

Build Docker image: Build a Docker image for the project using docker build

Push to Docker Hub: Push the Docker image to Docker Hub using docker push

Technical Details
The pipeline is triggered on push events to the main branch and pull requests to the main branch
The pipeline runs on an ubuntu-latest environment
Docker is used to containerize the project, ensuring consistency and reproducibility
GitHub Actions secrets are used to store sensitive information, such as Docker Hub credentials