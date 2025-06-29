# Manual Installation Guide

For a streamlined and efficient setup of the AI Verify application, it is highly recommended to use the provided [deployment](../AIV2-Deployments) scripts. These scripts automate the installation process, ensuring that all components are correctly configured and deployed with minimal effort. 

For users who prefer or require a manual installation, the following guidelines outline the necessary steps and system requirements. Please note that manual installation is more involved and requires ensuring all dependencies and configurations are correctly set up.

## System Requirements

- **Operating System:** Debian 22 or macOS
- **Minimum RAM:** 16 GB

## Prerequisites

Before proceeding with the installation, ensure that the following prerequisites are installed on your system:

- [Valkey](https://valkey.io/)
- Python 3.11
- Node 22 and above

## Installation Instructions

Install the following modules in order. For detailed installation instructions, please refer to the README files located in the following subproject directories:

- **API Gateway:** Follow the instructions in the [aiverify-apigw README](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-apigw).
- **Portal:** Refer to the [aiverify-portal README](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-portal) for setup details.
- **Test Engine Worker:** Consult the [aiverify-test-engine-worker README](https://github.com/aiverify-foundation/aiverify/tree/main/aiverify-test-engine-worker) for installation steps.
