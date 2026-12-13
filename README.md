# *MicroServicesDeployment*


## Microservices

| Service | Port | Docker Image |
|---|---|---|
| Catalog | 8081 | ghcr.io/deira-v/cicd1-catalog-service:lab8 |
| Order | 8082 | ghcr.io/deira-v/cicd1-order-service:lab8 |

![image2](images/{56941B4D-E1BB-481E-B436-370A5AB851A2}.png)

```bash
docker compose -f compose-deploy.yaml pull
docker compose -f compose-deploy.yaml up -d
docker compose -f compose-deploy.yaml ps
```

### Why does the workflow run Maven before building the Docker image?

Maven compiles the Java source code, runs the tests and packages the Spring Boot application into an executable JAR file. 
The Dockerfile then copies this JAR into the Docker image. Without running Maven first, the required JAR file would not exist.

### Why can the deployment repository run the application without source code?

The Docker images published to GHCR already contain the packaged applications and the Java runtime needed to execute them. 
Docker Compose pulls and runs these prebuilt images, so the Java source code, Maven and Dockerfiles are not required in the deployment repository.

### Why does Order use catalog rather than localhost?

Inside a Docker container, localhost refers to that container itself. 
Docker Compose creates a shared network that allows containers to communicate using their service names. 
Therefore, Order uses http://catalog:8081 to communicate with the Catalog service.

![image](images/img.png)


## Source Repositories

- [Catalog Service](https://github.com/deira-v/cicd1-catalog-service)
- [Order Service](https://github.com/deira-v/cicd1-order-service)