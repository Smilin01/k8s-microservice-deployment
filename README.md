# Kubernetes Microservice Deployment

This project demonstrates a simple Python Flask microservice deployed on Kubernetes. It includes the application code, a Dockerfile for containerization, Ansible playbooks for setting up the environment, and Kubernetes manifests for deployment.


![Architecture Diagram](architecture%20diagram.png)

## Project Structure

- **app/**: Contains the Python Flask application source code and Dockerfile.
  - `main.py`: The main application file.
  - `Dockerfile`: Instructions to build the Docker image.
  - `requirements.txt`: Python dependencies.
- **ansible/**: Contains Ansible playbooks for infrastructure setup.
  - `setup_docker.yml`: Playbook to install and configure Docker on worker nodes.
- **k8s/**: Contains Kubernetes manifests.
  - `deployment.yaml`: Defines the Deployment resource with 3 replicas.
  - `service.yaml`: Defines the Service resource to expose the application via a LoadBalancer.

## Prerequisites

- **Docker**: For building and pushing the container image.
- **Kubernetes Cluster**: A running Kubernetes cluster (e.g., Minikube, Kind, or a cloud provider).
- **kubectl**: Command-line tool for interacting with the Kubernetes cluster.
- **Ansible**: For running the setup playbooks (optional, depending on your environment).

## Setup and Deployment

### 1. Application Setup

Navigate to the `app` directory and install dependencies (optional, for local testing):

```bash
cd app
pip install -r requirements.txt
python main.py
```

### 2. Build and Push Docker Image

Build the Docker image and push it to a registry (replace `smilin01/python-microservice` with your image name):

```bash
cd app
docker build -t smilin01/python-microservice:latest .
docker push smilin01/python-microservice:latest
```

### 3. Infrastructure Setup (Optional)

If you need to set up Docker on your worker nodes, you can use the provided Ansible playbook:

```bash
cd ansible
ansible-playbook -i <inventory_file> setup_docker.yml
```

### 4. Deploy to Kubernetes

Apply the Kubernetes manifests to deploy the application:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### 5. Verify Deployment

Check the status of the deployment and service:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Access the application using the External IP provided by the LoadBalancer service.

## Usage

Once deployed, you can access the API at `http://<EXTERNAL-IP>/`. It will return a JSON response similar to:

```json
{
  "message": "Hello from Kubernetes!",
  "status": "Running",
  "container_id": "python-microservice-..."
}
```
