AI Verify deployment files are found under the [`deployment`](https://github.com/aiverify-foundation/aiverify/tree/main/deployment) project folder. AI Verify supports two set of deployments scripts for docker-compose and kubernetes.

| Deployment Folder       | Description                                                                                                                                                   |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **docker-compose**      | Contains Docker Compose scripts that utilize pre-built Docker images from the AI Verify GitHub registry. These scripts facilitate the deployment of the application using containerized services. |
| **docker-compose-dev**  | Includes Docker Compose scripts designed for development purposes. These scripts build Docker images locally, allowing developers to test and modify the application in a containerized environment without relying on pre-built images. |
| **kubernetes**          | Contains Kubernetes deployment scripts that use Docker images from the AI Verify GitHub registry. These scripts are intended for deploying the application on a Kubernetes cluster, leveraging the scalability and orchestration capabilities of Kubernetes. |
| **kubernetes-kubectl**  | Features a separate set of Kubernetes scripts, including YAML files, that are specifically designed to run the Test Engine Worker that uses `kubectl` to execute tasks, offering an alternative method for managing worker nodes within a Kubernetes environment. |
| **kubernetes-dev**      | Provides Kubernetes scripts for development environments. These scripts use locally built Docker images, enabling developers to deploy and test changes in a local Kubernetes cluster (e.g. minikube) without needing to push images to a remote registry. |

## AI Verify Docker Images
The following docker images are published under the AI Verify github repository.

| Docker Image Name              | Description                                                                 | Image Repository URL                                |
|--------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------|
| **aiverify-apigw**             | This image contains the API Gateway component, which provides a unified interface for managing the platform's data and backend services. | `ghcr.io/aiverify-foundation/aiverify-apigw`        |
| **aiverify-test-engine-worker**| This image includes the Test Engine Worker, responsible for executing tasks from the task queue. | `ghcr.io/aiverify-foundation/aiverify-test-engine-worker` |
| **aiverify-portal**            | This image hosts the Portal, the web-based user interface that allows users to interact with the AI Verify system, configure tests, and view results through a user-friendly platform. | `ghcr.io/aiverify-foundation/aiverify-portal`       |

