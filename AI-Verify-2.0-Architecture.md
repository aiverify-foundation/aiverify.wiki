# Overall Software Architecture
![Software Architecture](https://github.com/user-attachments/assets/967b4122-ae88-4cf3-ba76-56562ea7cdc9)

## Triggering Tests Through Portal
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



