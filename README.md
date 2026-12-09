# MicroServicesDeployment

<img width="985" height="240" alt="image" src="https://github.com/user-attachments/assets/e0d98826-fe93-4fee-a74f-a9a75f4bba2e" />

<img width="982" height="229" alt="image" src="https://github.com/user-attachments/assets/44eda3cf-0a87-41e4-81b7-5ac00862d422" />

<img width="1121" height="638" alt="image" src="https://github.com/user-attachments/assets/4e9e9d77-5db5-4d8b-aa7b-970069b6eab6" />

Questions?
1. Why does the workflow run Maven before building the Docker image?

The Dockerfile only copies a ready-made JAR into the image, so that JAR has to be built first.
Maven compiles the code, runs the tests and packages the JAR. 
Running it first also means a failing build or test stops the workflow before a broken image is pushed to GHCR.

2. Why can the deployment repository run the application without source code?

The Compose file pulls prebuilt images from GHCR, and those images already contain the compiled application and its runtime.
The deployment repo only needs configuration: image names, ports, environment variables and volumes. Nothing has to be compiled or built on the machine running it.

3. Why does Order use catalog rather than localhost?

Inside a container, localhost points to that container itself, not to other containers or the host machine.
Compose puts both services on a shared network where each service name works as a DNS hostname. 
So Order reaches Catalog at http://catalog:8081, using the service name from the Compose file.


