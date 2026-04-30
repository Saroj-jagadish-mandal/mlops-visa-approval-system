# US Visa Approval Prediction System

## Project Overview
This project provides an end-to-end Machine Learning Operations (MLOps) pipeline for predicting US Visa approvals. The goal is to build a robust classification model capable of determining the likelihood of a visa application being approved based on various applicant features such as education, job experience, required training, prevailing wage, and company details. 

The system leverages modern MLOps practices, including a modular code architecture, automated training pipelines, and CI/CD integration for seamless deployment.

## Features
- Modular code structure separating data ingestion, validation, transformation, model training, and evaluation components.
- Automated data processing pipeline handling categorical and numerical features.
- Containerized application using Docker for consistent cross-environment execution.
- Web-based user interface built with FastAPI to easily interact with the trained predictive model.
- Integrated CI/CD workflows using GitHub Actions for automated deployment to AWS (ECR and EC2).

## Tech Stack
- **Programming Language:** Python 3.8
- **Framework:** FastAPI
- **Machine Learning:** Scikit-Learn
- **Containerization:** Docker
- **Cloud Provider:** AWS (ECR, EC2)
- **CI/CD:** GitHub Actions
- **Database:** MongoDB

## Project Structure
The repository is organized into a clean and maintainable structure:
- `app.py`: Main entry point for the FastAPI web server.
- `us_visa/components/`: Core ML lifecycle modules (Ingestion, Validation, Transformation, Trainer, Evaluation).
- `us_visa/pipeline/`: Aggregated workflows for training and prediction.
- `us_visa/entity/`: Configuration and artifact entities.
- `templates/` & `static/`: HTML templates and static assets for the web UI.
- `Dockerfile`: Instructions for containerizing the application.
- `setup.py`: Packaging details for the application.

## Prerequisites
Before running this project, ensure you have the following installed and configured:
- Python 3.8
- Docker
- MongoDB Account (for data storage/logging)
- AWS Account (for deployment)

## Installation

1. Clone the repository and navigate to the project directory:
```bash
git clone <repository-url>
cd MLOPs-Production-Ready-Machine-Learning-Project
```

2. Create and activate a virtual environment (Conda is recommended):
```bash
conda create -n visa python=3.8 -y
conda activate visa
```

3. Install the required dependencies:
```bash
pip install -r requirements.txt
```

4. Set up necessary environment variables:
```bash
export MONGODB_URL="mongodb+srv://<username>:<password>@cluster.mongodb.net/..."
export AWS_ACCESS_KEY_ID="your_aws_access_key"
export AWS_SECRET_ACCESS_KEY="your_aws_secret_key"
```

## Usage

To start the FastAPI server locally, run the following command:
```bash
python app.py
```
Once the server is running, you can access the web application by navigating to `http://localhost:8080` in your web browser. 

To manually trigger the training pipeline, navigate to the `/train` endpoint: `http://localhost:8080/train`.

## Deployment

The project includes a comprehensive CI/CD pipeline using GitHub Actions to deploy the application to AWS. 

### Deployment Steps:
1. Authenticate with the AWS console and create an IAM user with `AmazonEC2ContainerRegistryFullAccess` and `AmazonEC2FullAccess` permissions.
2. Create an Elastic Container Registry (ECR) repository to store the built Docker image.
3. Launch an Ubuntu EC2 instance and install Docker on it.
4. Configure the EC2 instance as a self-hosted runner in your GitHub repository settings (Settings > Actions > Runners > New self-hosted runner).
5. Add the following secrets to your GitHub repository secrets:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `AWS_DEFAULT_REGION`
   - `ECR_REPO`

When code is pushed to the main branch, GitHub Actions will automatically build the Docker image, push it to your ECR, and pull/run the image on your configured EC2 instance.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.
