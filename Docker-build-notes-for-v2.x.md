# Images to build (exluding stock algorithms for now):
* aiverify-apigw
* aiverify-portal
* aiverify-test-engine-worker-venv
* aiverify-test-engine-worker-docker

Docker build notes:
* Require docker buildx plugin
* All docker should use aiverify root as the context directory.
* Get the project version from pyproject.toml or package.json
* Build only upon successful PR merge to main
* For each sub projects, build only upon changes to the project

Builds:
* Build for multiple platforms: arm64 and amd64
* Multiple tags: latest and version

# Images to build
## API Gateway
Example Command line build:
```sh
docker buildx build -t aiverify-apigw -f aiverify-apigw/Dockerfile .
```
Build only when there are changes in the following folders:
* aiverify-apigw
* aiverify-test-engine
* common
* stock-plugins
* aiverify-shared-library

## Portal
Example Command line build:
```sh
docker build -t aiverify-portal -f aiverify-portal/Dockerfile --target production --no-cache .
```
Build only when there are changes in the following folders:
* aiverify-portal
* aiverify-shared-library
* common

## Test Engine Workers
Need to build three images, example:
```sh
docker buildx build -t aiverify-test-engine-worker:latest-base -f aiverify-test-engine-worker/Dockerfile --target test-engine-base .
docker buildx build -t aiverify-test-engine-worker:latest-venv -f aiverify-test-engine-worker/Dockerfile --target venv-build .
docker buildx build -t aiverify-test-engine-worker:latest-docker -f aiverify-test-engine-worker/Dockerfile --target docker-build .
```
Note that for test engine workers, we use the following versioning format:
```
<project_name>:<version>-<variant>
```
Build only when there are changes in the following folders:
* aiverify-test-engine
* aiverify-test-engine-worker
* common