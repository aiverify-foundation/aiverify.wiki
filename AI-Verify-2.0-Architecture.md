# High Level Architecture
![Software Architecture](https://github.com/user-attachments/assets/2f098d64-dfd1-4256-a4e8-27fa0f77e728)

## AI Verify Main Modules

### AI Verify Test Engine
The [AI Verify Test Engine](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-test-engine-worker) is a foundational Python module that underpins the entire AI Verify 2.0 application. It provides essential interfaces and managers for handling data, models, and plugins. This module facilitates the development and execution of AI model tests, serving as the base library for official stock plugins and enabling the creation of custom plugins.

### API Gateway
The [API Gateway](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-apigw) acts as a central hub for managing the platform’s data and backend services. It provides a unified interface that handles requests from the Portal and other components, ensuring secure and efficient communication. The gateway is responsible for routing requests and managing API endpoints. It plays a crucial role in integrating various modules and ensuring seamless data flow across the platform.

### Portal
The [Portal](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-portal) is the web-based user interface of AI Verify 2.0, offering users an intuitive platform to interact with the system. It communicates with the API Gateway to fetch and update data and also functions as a reverse proxy for the API Gateway. It enables users to configure tests, view results, generate reports and manage plugins through a user-friendly interface.

### Test Engine Worker
The [Test Engine Worker](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-test-engine-worker) is designed to operate as a worker node within the AI Verify 2.0 architecture. Its primary function is to read and execute tasks from a task queue, which is managed by Valkey Stream. This setup allows for efficient and scalable processing of AI model tests, ensuring timely and accurate evaluations. The worker node executes specified tests and communicates the results back to the system, allowing user to run tests from the portal.


