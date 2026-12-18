
## Detailed Implementation

### 1. GitHub Source Code Management
- Created a GitHub repository to maintain project source code.
- Used master and develop branches.
- Pushed application files and Docker configuration to GitHub.
- Used Git for version control.

### 2. Jenkins CI/CD Configuration
- Configured Jenkins as the CI/CD automation server.
- Created separate Jenkins jobs:
  - build – Builds the application.
  - build-develop – Builds the develop branch.
  - test – Handles testing workflow.
  - prod – Handles production deployment.
- Configured Jenkins agents for test and production environments.

### 3. Docker Containerization
- Created a Dockerfile for the web application.
- Used Apache to serve the application.
- Built the Docker image: hshar/webapp:latest.
- Used Docker containers to run the application.

### 4. Testing and Production Deployment
- Configured a separate test environment using a Jenkins agent.
- Configured a production environment using another Jenkins agent.
- Deployed the application in a Docker container.
- Used the container name abode-production.
- Exposed the application on port 8082.
- Verified the deployed application using http://localhost:8082.

### 5. Project Outcome
Successfully demonstrated a practical DevOps workflow involving GitHub source control, Jenkins automation, Docker containerization and application deployment.

