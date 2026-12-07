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

<img width="940" height="226" alt="image" src="https://github.com/user-attachments/assets/0974c870-41fd-4983-b042-8691757d4c0f" />

<img width="940" height="161" alt="image" src="https://github.com/user-attachments/assets/036f8f0e-5d18-4ad0-b1fb-eb34185d8bb5" />

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/ef37706c-9332-4d42-bca9-eb55da3774cf" />

# Test the Gateway Using Port Forwarding

In PowerShell terminal 1, forward local port `3003` to the Gateway Service:

kubectl port-forward service/gateway-service 3003:3003 

<img width="1108" height="256" alt="image" src="https://github.com/user-attachments/assets/e44edaf1-b573-434d-9452-bf488e1d6860" />

<img width="869" height="188" alt="image" src="https://github.com/user-attachments/assets/c74c2424-fa3a-47f9-bc0c-4fdd4d434dbe" />

<img width="940" height="178" alt="image" src="https://github.com/user-attachments/assets/0f6f7625-0873-4abd-88d8-9deb74554dbb" />

<img width="940" height="160" alt="image" src="https://github.com/user-attachments/assets/eba35d89-6f67-46a2-99e5-5ccdc3b50e1a" />

<img width="689" height="145" alt="image" src="https://github.com/user-attachments/assets/53006222-d8ac-4a27-951c-9f5f8dcb0613" />

<img width="1054" height="294" alt="image" src="https://github.com/user-attachments/assets/571975a9-272d-4a3e-8d6c-539375076550" />

<img width="630" height="200" alt="image" src="https://github.com/user-attachments/assets/46b832c9-cf83-42bc-9b38-8478f1eb9bff" />

<img width="703" height="159" alt="image" src="https://github.com/user-attachments/assets/758b5bff-32b5-4598-8857-4d73e36c85a7" />

<img width="795" height="186" alt="image" src="https://github.com/user-attachments/assets/51c2034d-acf4-4e18-af7d-1299a3a8de8b" />

# Ingress Test

<img width="940" height="138" alt="image" src="https://github.com/user-attachments/assets/d57fa22a-04d2-4f00-a87f-6319a2cd690f" />

<img width="940" height="71" alt="image" src="https://github.com/user-attachments/assets/85a00de2-fc03-4985-bce2-6514aed9ad60" />

<img width="940" height="153" alt="image" src="https://github.com/user-attachments/assets/f2a6be4c-6d54-4075-ab31-ad7b17c8e1f4" />

<img width="1104" height="81" alt="image" src="https://github.com/user-attachments/assets/c6bb9289-439b-44a4-8593-b61c8ce5b72a" />

# Cleanup

<img width="655" height="125" alt="image" src="https://github.com/user-attachments/assets/5f71b946-d2d8-4b0b-a44d-9ebb33890717" />




