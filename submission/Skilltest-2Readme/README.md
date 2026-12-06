# Kubernetes Microservices Deployment Using Minikube

# Project Overview
This project deploys four containerized Node.js microservices on Kubernetes using Minikube.
| Microservice | Container Port | Kubernetes Service |
|---|---:|---|
| User Service | 3000 | `user-service` |
| Product Service | 3001 | `product-service` |
| Order Service | 3002 | `order-service` |
| Gateway Service | 3003 | `gateway-service` |

The application uses Kubernetes Deployments to manage Pods and ClusterIP Services to provide stable internal networking and DNS-based service discovery.

# Architecture

- The Gateway Service receives client requests on port 3003.
- The Gateway application proxies requests to the User, Product, and Order services.
- Backend services are reached using Kubernetes DNS names:
  - http://user-service:3000
  - http://product-service:3001
  - http://order-service:3002
- All four Services use the ClusterIP type for internal cluster communication.
The Gateway application must implement the proxy routes and read the service URL environment variables. Kubernetes environment variables alone do not create proxy routes.

# Project Structure
The submission directory should have the following structure:
submission/
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── ingress/
│   └── ingress.yaml
├── screenshots/
    └── README.md

The ingress/ directory and ingress.yaml are included if the optional Ingress task is attempted. Keep the Node.js source code and Dockerfiles in the application project directory; they are not shown in the required submission structure above.

# Prerequisites
Install and configure:
- Docker Desktop
- Minikube
- kubectl
- Node.js and npm (for application development, if required)
Open PowerShell and verify the tools:

<img width="705" height="291" alt="image" src="https://github.com/user-attachments/assets/533b7612-b8ea-40f0-89c2-0da4aecbcad4" />

# Start and Validate Minikube

Start a local Kubernetes cluster using the Docker driver:

<img width="940" height="253" alt="image" src="https://github.com/user-attachments/assets/97dfd152-75e2-4dc7-9c2f-60fad2b92365" />

<img width="940" height="162" alt="image" src="https://github.com/user-attachments/assets/def3921d-8cd1-4dc9-92e6-d742aeb3a12c" />

<img width="940" height="145" alt="image" src="https://github.com/user-attachments/assets/3a42e41a-5f10-4dec-afe9-58651b28c824" />

<img width="940" height="134" alt="image" src="https://github.com/user-attachments/assets/b8d08919-ac98-4300-9911-a2a236c354b3" />

# Build Docker Images
Build each service image from its own application directory. The examples below assume each service directory contains a Dockerfile and a valid package.json.

cd <path-to-app>\user-service
minikube image build -t user-service:v1 .

cd <path-to-app>\product-service
minikube image build -t product-service:v1 .

cd <path-to-app>\order-service
minikube image build -t order-service:v1 .

cd <path-to-app>\gateway-service
minikube image build -t gateway-service:v1 .

<img width="940" height="232" alt="image" src="https://github.com/user-attachments/assets/3fab8dad-be13-40e9-91ed-f18eea8ceab8" />

<img width="940" height="320" alt="image" src="https://github.com/user-attachments/assets/3c20d8f6-c969-4317-be0d-01578f0fc554" />

<img width="728" height="117" alt="image" src="https://github.com/user-attachments/assets/db6a059f-74cf-4382-8f43-e275caba2007" />

Application requirements
- Each Node.js application must listen on 0.0.0.0, not only localhost.
- Each service must listen on its configured container port.
- The Gateway must use the configured backend URLs and implement the required proxy routes.
- Use the actual application API paths when testing. A / route or a particular API path may not exist in every supplied application.

# Kubernetes Deployments
The Deployment manifests are stored in the deployments/ directory:
- user-service.yaml
- product-service.yaml
- order-service.yaml
- gateway-service.yaml
Each Deployment should include:
- Correct container image and port
- Labels and matching selectors
- Replica count
- Environment variables
- CPU and memory requests and limits
- Liveness probe
- Readiness probe
The Gateway Deployment should receive these backend URL environment variables:

<img width="940" height="294" alt="image" src="https://github.com/user-attachments/assets/2041814e-1c95-4315-a9d3-387a8acc0830" />

# Kubernetes Services and Service Discovery
The Service manifests are stored in the services/ directory:
- user-service.yaml
- product-service.yaml
- order-service.yaml
- gateway-service.yaml

<img width="940" height="313" alt="image" src="https://github.com/user-attachments/assets/d1550221-06ac-4aa9-9055-01b50ebad8ba" />

