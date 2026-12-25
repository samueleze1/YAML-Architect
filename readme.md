# Kubernetes YAML Architect

A hands-on Kubernetes project focused on creating, validating, deploying, and managing Kubernetes resources using YAML manifests.

This project demonstrates how to define an Nginx Pod, run a local Kubernetes cluster with Minikube and Docker, inspect Kubernetes resources, and verify application accessibility through port forwarding.

## Project Overview

Kubernetes YAML Architect started as a practical exercise in understanding Kubernetes manifest structure, YAML syntax, and resource configuration.

The project has been extended to include a working local Kubernetes environment using Minikube and Docker. An Nginx container runs inside a Kubernetes Pod, and its web server is accessed and tested locally through Kubernetes port forwarding.

The project demonstrates foundational Kubernetes skills, including:

- Kubernetes YAML manifest creation.
- Pod configuration and deployment.
- Local Kubernetes cluster management.
- Container runtime concepts.
- Kubernetes resource inspection.
- Manifest validation.
- Application connectivity testing.
- Basic troubleshooting.
- Git-based version control.

## Project Objectives

- Understand the structure of Kubernetes YAML manifests.
- Define Kubernetes resources using YAML.
- Configure an Nginx container inside a Pod.
- Understand YAML indentation, lists, and nested configuration.
- Run a local Kubernetes cluster using Minikube.
- Understand the relationship between Docker and containerd.
- Inspect cluster nodes and Kubernetes resources.
- Apply and validate Kubernetes manifests.
- Verify an application running inside a Kubernetes Pod.
- Use port forwarding to access an application locally.
- Track project changes using Git and GitHub.

## Architecture

The project runs on a local Windows development environment.

```text
Windows 11
    |
    v
Docker Desktop / Docker Engine
    |
    v
Minikube (Docker Driver)
    |
    v
Single-Node Kubernetes Cluster
    |
    v
Kubernetes Node: minikube
    |
    v
Pod: nginx-pod
    |
    v
Container: nginx:latest
    |
    v
Nginx Web Server (Container Port 80)
    |
    v
kubectl port-forward
    |
    v
http://localhost:8080
```

### Architecture Explanation

1. **Windows 11** provides the local development environment.
2. **Docker Desktop** provides the Docker Engine used by Minikube.
3. **Minikube** runs a local Kubernetes cluster using the Docker driver.
4. The cluster contains a single control-plane node.
5. Kubernetes manages the `nginx-pod` Pod on that node.
6. The Pod runs an Nginx container using the `nginx:latest` image.
7. **kubectl port-forward** provides temporary local access to the Nginx web server through `localhost:8080`.

The Minikube node uses containerd as its container runtime. Docker is used to run the Minikube node container, while containerd manages the workload containers inside the Kubernetes node.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Docker Desktop / Docker Engine | Container environment |
| containerd | Kubernetes container runtime |
| YAML | Kubernetes resource configuration |
| Nginx | Web server application |
| kubectl | Kubernetes command-line interface |
| Git | Version control |
| GitHub | Source code hosting |
| Git Bash | Command-line environment |
| Visual Studio Code | Code editing |

## Project Implementation

### Step 1 — Access the Project Directory

The project is maintained in an existing GitHub repository.

Navigate to the local project directory:

```bash
cd /c/Users/FM-C/YAML-Architect
```

Git is used to track changes and maintain the project's version history.

### Step 2 — Define the Kubernetes API Version

Every Kubernetes manifest identifies the API version used to define its resource.

```yaml
apiVersion: v1
```

The `v1` API version is used for core Kubernetes resources such as Pods.

### Step 3 — Define the Resource Kind

The `kind` field identifies the Kubernetes resource being created.

```yaml
kind: Pod
```

This tells Kubernetes that the manifest describes a Pod.

### Step 4 — Configure Pod Metadata

The metadata section provides identifying information about the resource.

```yaml
metadata:
  name: nginx-pod
```

The Pod is named `nginx-pod`.

### Step 5 — Define the Pod Specification

The `spec` section describes the desired configuration of the Pod.

```yaml
spec:
  containers:
```

The `containers` field is a YAML list because a Pod can contain one or more containers.

### Step 6 — Configure the Nginx Container

The container is named `nginx` and uses the official Nginx container image.

```yaml
containers:
  - name: nginx
    image: nginx:latest
    ports:
      - containerPort: 80
```

- `name` identifies the container.
- `image` specifies the container image Kubernetes should run.
- `containerPort` documents the port used by the Nginx container.

### Step 7 — Complete Kubernetes Pod Manifest

The completed `pod.yaml` manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

### Original Manifest Evidence

![Kubernetes Pod Manifest](screenshots/01-pod-manifest.png)

![Nginx container configuration](screenshots/02-container-list.png)

![Container list screenshot](screenshots/02b-container-list.png)

## Local Kubernetes Cluster Setup

### Step 8 — Start Minikube

Minikube is used to run a local Kubernetes cluster.

Docker Desktop must be running before starting the cluster.

```bash
minikube start -p minikube
```

The existing Minikube profile was restarted using the Docker driver.

### Step 9 — Verify Cluster Status

Check the status of the Kubernetes cluster:

```bash
minikube status
```

The cluster components should report:

- Host: Running
- Kubelet: Running
- API Server: Running
- Kubeconfig: Configured

This confirms that the local Kubernetes environment is operational.

![Minikube cluster started](screenshots/03-minikube-cluster-started.png)

### Step 10 — Verify the Kubernetes Node

Inspect the cluster node:

```bash
kubectl get nodes -o wide
```

The Minikube node should report a `Ready` status.

The `-o wide` option displays additional information, including the node IP address, operating system, and container runtime.

### Step 11 — Inspect Kubernetes Pods

List Pods across all namespaces:

```bash
kubectl get pods -A -o wide
```

This displays both the application Pod and Kubernetes system components.

The Nginx Pod should report `Running` with its container ready.

![Kubernetes node and Pods running](screenshots/04-kubernetes-node-and-pods-running.png)

## Deploying and Inspecting the Nginx Pod

### Step 12 — Apply the Kubernetes Manifest

Submit the Pod manifest to the Kubernetes API:

```bash
kubectl apply -f pod.yaml
```

Kubernetes compares the desired configuration in the manifest with the existing resource.

Possible responses include:

- `created` — the resource was created.
- `configured` — an existing resource was updated.
- `unchanged` — the existing resource already matches the manifest.

### Step 13 — Validate the Manifest

A client-side dry run checks the manifest without applying changes to the cluster.

```bash
kubectl apply --dry-run=client -f pod.yaml
```

The manifest was successfully validated.

The command returned:

```text
pod/nginx-pod unchanged (dry run)
```

This confirms that Kubernetes accepted the manifest during client-side validation.

### Step 14 — Verify Pod Status

Inspect the application Pod:

```bash
kubectl get pod nginx-pod -o wide
```

Expected output:

```text
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   ...        ...
```

The `1/1` readiness value indicates that the Pod's single container is ready.

### Step 15 — Inspect Pod Configuration

Inspect detailed information about the Pod:

```bash
kubectl describe pod nginx-pod
```

This command provides information about:

- Pod metadata and namespace.
- Node assignment.
- Container image and status.
- Container ports.
- Restart count.
- Scheduling and lifecycle events.

The container image can also be checked directly:

```bash
kubectl get pod nginx-pod -o jsonpath="{.spec.containers[0].image}"
```

Expected output:

```text
nginx:latest
```

## Testing the Nginx Application

### Step 16 — Forward a Local Port to the Pod

Kubernetes port forwarding provides temporary local access to the application without creating a Kubernetes Service.

Run:

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

This forwards local port `8080` to port `80` inside the Pod.

Keep this terminal running while testing the application.

### Step 17 — Verify the HTTP Response

Open a second Git Bash terminal and run:

```bash
curl -i http://localhost:8080
```

The successful response should include:

```text
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
```

The response body should contain the default Nginx welcome page:

```html
<h1>Welcome to nginx!</h1>
```

The HTTP `200 OK` response confirms that the Nginx web server is responding successfully through the Kubernetes Pod.

![Nginx HTTP 200 success](screenshots/05-nginx-http-200-success.png)

## Manifest Validation Evidence

The completed manifest was validated using Kubernetes client-side dry-run.

The validation confirmed that the existing Pod configuration matched the manifest without modifying the running cluster.

![Pod manifest validation](screenshots/06-pod-manifest-validation.png)

## Key Kubernetes Concepts

| Concept | Explanation |
|---|---|
| Cluster | A collection of nodes managed by Kubernetes. |
| Node | A machine that runs Kubernetes workloads. |
| Control Plane | Manages the cluster and coordinates its resources. |
| Pod | The smallest deployable unit in Kubernetes. |
| Container | Runs the application and its dependencies. |
| Manifest | A YAML or JSON file describing a Kubernetes resource. |
| apiVersion | Identifies the Kubernetes API version. |
| kind | Specifies the resource type. |
| metadata | Contains resource information such as its name. |
| spec | Describes the desired resource configuration. |
| kubectl | Command-line tool for communicating with Kubernetes. |
| Minikube | Tool for running Kubernetes locally. |
| containerPort | Documents a port used by a container. |

## Important Technical Distinctions

### Docker and containerd

Docker Desktop provides the Docker Engine used by Minikube's Docker driver to run the Minikube node container.

Inside the Minikube node, containerd manages the containers running as Kubernetes workloads.

### Pod and Container

A Pod is a Kubernetes resource that provides an environment for one or more containers.

In this project, `nginx-pod` contains one Nginx container.

### containerPort and Port Forwarding

The `containerPort: 80` declaration describes the port used by the Nginx container. It does not automatically publish that port on the Windows host.

The `kubectl port-forward` command provides temporary local access through `localhost:8080`.

### Pod and Deployment

This project uses a standalone Pod to demonstrate Kubernetes resource configuration and application execution.

A Deployment is generally preferred for managing application workloads because it provides declarative updates, replica management, and replacement of failed Pods.

Deployment-based management is a potential extension of this project.

## Troubleshooting

### Docker Engine Is Not Running

**Symptom:** Minikube cannot start or connect to Docker.

**Resolution:** Start Docker Desktop and verify that its engine is running before starting Minikube.

### Minikube Cluster Is Stopped

**Symptom:** kubectl cannot communicate with the Kubernetes API server.

**Resolution:**

```bash
minikube start -p minikube
minikube status
```

### Pod Is Not Running

**Symptom:** The Pod reports `Pending`, `ImagePullBackOff`, or another unexpected status.

**Investigation:**

```bash
kubectl get pods -o wide
kubectl describe pod nginx-pod
```

Review Pod events to identify scheduling, image-pull, or container-startup issues.

### Local Application Is Not Accessible

**Symptom:** The browser or terminal cannot connect to `localhost:8080`.

**Resolution:**

- Confirm that the Pod is running.
- Confirm that the port-forward command is active.
- Check that the correct local and container ports are being forwarded.
- Keep the port-forward terminal open during testing.

## Useful Kubernetes Commands

| Command | Purpose |
|---|---|
| `minikube start -p minikube` | Start the local cluster. |
| `minikube status` | Check cluster component status. |
| `kubectl get nodes -o wide` | Inspect Kubernetes nodes. |
| `kubectl get pods -A -o wide` | List Pods across namespaces. |
| `kubectl apply -f pod.yaml` | Apply the Pod manifest. |
| `kubectl apply --dry-run=client -f pod.yaml` | Validate the manifest without applying changes. |
| `kubectl get pod nginx-pod -o wide` | Check the application Pod. |
| `kubectl describe pod nginx-pod` | Inspect Pod details and events. |
| `kubectl port-forward pod/nginx-pod 8080:80` | Forward a local port to the Pod. |
| `kubectl delete -f pod.yaml` | Delete the Pod defined in the manifest. |
| `minikube stop` | Stop the local cluster. |

## Git Version Control

Git was used to manage the project and track changes throughout development.

The project is maintained in the existing GitHub repository:

[https://github.com/samueleze1/YAML-Architect](https://github.com/samueleze1/YAML-Architect)

To submit future updates:

```bash
git status
git add pod.yaml readme.md screenshots/
git commit -m "docs: expand Kubernetes project and verification evidence"
git push origin main
```

## Project Limitations and Future Improvements

This implementation focuses on foundational Kubernetes concepts using a standalone Pod in a local Minikube cluster.

The project does not yet implement:

- Deployment-based replica management.
- Kubernetes Services for application exposure.
- ConfigMaps and Secrets for configuration management.
- Persistent storage.
- Resource requests and limits.
- Production-grade health probes.
- Kubernetes monitoring and observability.

These are potential areas for future development as the project progresses toward more advanced Kubernetes administration and workload management.

## Evidence and Documentation

The `screenshots/` directory contains visual evidence of the project implementation, including:

- Initial Kubernetes Pod manifest.
- Nginx container configuration.
- Minikube cluster startup.
- Kubernetes node and Pod status.
- Successful Nginx HTTP response.
- Manifest validation.

## Conclusion

Kubernetes YAML Architect demonstrates practical foundational experience with Kubernetes resource configuration and local container orchestration.

The project progressed from manually constructing a Kubernetes Pod manifest to running a working Nginx workload inside a Minikube cluster.

It provided hands-on experience with YAML configuration, Kubernetes API resources, Pods, containers, Minikube, Docker, containerd, kubectl, port forwarding, application verification, troubleshooting, and Git-based version control.

This project represents foundational local Kubernetes experience and provides a practical starting point for learning more advanced Kubernetes concepts and deployment practices.