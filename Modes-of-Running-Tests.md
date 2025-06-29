The AI Verify toolkit offers flexibility in how users can run tests on AI models, providing two distinct modes to accommodate different workflows and preferences:

# Modes of Running Tests

1. **Running Tests Through the Portal:** users interact with the AI Verify system via the web-based Portal.
2. **Running Tests Independently:**: allows tests to be run independently of the Portal.

By offering these two modes, the AI Verify toolkit caters to both users who need a comprehensive, web-based testing environment and those who require the flexibility and control of standalone execution. This dual approach ensures that the toolkit can be effectively utilized in a wide range of scenarios, from simple evaluations to complex, automated testing pipelines.

## Running Tests Through the Portal

```mermaid
sequenceDiagram
    participant User as User
    participant Portal as Portal
    participant APIGateway as API-GW
    participant Database as Portal DB
    participant FileStorage as File Storage
    participant TaskQueue as Task Queue
    participant Worker as Worker
    participant TestAlgorithm as Algorithm

    User->>Portal: Run Test (algorithm id + arguments + model id + test data id)
    Portal->>APIGateway: Run Test 
    APIGateway->>TaskQueue: Run Test
    TaskQueue->>Worker: Run Test
    Worker->>TestAlgorithm: Run Test (arguments + model + test data)
    TestAlgorithm->>TestAlgorithm: Execute test
    TestAlgorithm-->>Worker: Test Results + Artifacts
    Worker-->>APIGateway: Test Results + Artifacts
    APIGateway->>Database: Store Test Results
    APIGateway->>FileStorage: Store Test Artifacts
    APIGateway-->>Worker: Success
```

The AI Verify toolkit offers a user-friendly and intuitive way to run tests through its web-based Portal, designed for users who prefer a guided experience. Within the Portal, users can configure and initiate tests on AI models by selecting the desired parameters and options through a graphical interface. Once a test is configured, the Portal sends the job to a task queue via the API Gateway. The task queue is continuously monitored by multiple Test Engine Workers, which are responsible for executing the tests.

These workers listen for incoming tasks on the queue, and when a task is available, one of the workers will pick it up and execute the test. This setup ensures that tasks are processed efficiently and scalably, as the load can be distributed across multiple workers. Once the test is executed, the results are seamlessly integrated back into the Portal, where users can review and analyze them. This mode is ideal for those who want a streamlined and cohesive testing experience without needing to delve into the underlying technical details of the execution process. By leveraging the task queue and worker model, the system ensures reliable and efficient processing of AI model tests.

## Running Tests Independently

```mermaid
sequenceDiagram
    participant User as Pipeline / User
    participant TestAlgorithm as Algorithm Commandline
    participant APIGateway as API-GW
    participant Database as Portal DB
    participant FileStorage as File Storage

    User->>TestAlgorithm: Run Test (arguments + model + test data)
    TestAlgorithm->>TestAlgorithm: Execute test
    TestAlgorithm-->>User: Test Results + Artifacts
    User->>APIGateway: Test Results + Artifacts
    APIGateway->>Database: Store Test Results
    APIGateway->>FileStorage: Store Test Artifacts
    APIGateway-->>User: Success
```

For users who require greater flexibility or need to integrate AI model testing into custom workflows, the AI Verify toolkit offers the ability to run tests independently of the Portal. The algorithms are designed as standalone Python scripts, which can be executed directly from the command line or called as Python modules within other applications. This mode is particularly beneficial for developers and data scientists who wish to automate testing processes or incorporate them into larger systems. By running tests independently, users gain full control over the execution environment and can tailor the testing process to meet specific requirements. After executing the tests, users can upload the results back to the system through the Portal, enabling further analysis and reporting. This approach provides a flexible and powerful alternative for those who prefer working with code and require integration capabilities beyond the web interface.

### Stock Plugins and PyPi Packages
AI Verify 2.0 comes with a collection of stock plugins that are readily available for users to extend the functionality of the application. These plugins provide pre-defined algorithms, input blocks, widgets, and templates that are essential for conducting comprehensive tests on AI models. To facilitate easy access and integration, all stock plugin algorithms are published as PyPi packages under the user account "aiverify-foundation" on the Python Package Index (PyPi).

By publishing these algorithms on PyPi, AI Verify ensures that users can easily install and update the plugins using standard Python package management tools such as `pip`. This approach simplifies the process of integrating new functionalities into the AI Verify platform and allows users to benefit from the latest updates and improvements with minimal effort. Users can browse the available packages at [PyPi's aiverify-foundation page](https://pypi.org/user/aiverify-foundation/) to explore the range of algorithms and libraries available for enhancing their AI model testing processes.
