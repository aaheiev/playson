# Playson 
> Technical Interview - Take Home

## Assignment
1. Create a Kubernetes deployment using the public Docker image kennethreitz/httpbin. 
2. Ensure the deployment is evenly distributed across the cluster. 
3. Follow Kubernetes, container, and security best practices. 
4. Keep the solution minimal and clean. 
5. Demonstrate that the container is up and running -- the method of verification is up to you. 
6. Please document your solution clearly. 
7. As a result, we want a public repo in any version control system.

> While the use of LLMs is not completely forbidden, we encourage you to rely primarily on your own skills. 
> The take-home assignment should represent your own thinking and not be designed with heavy use of AI tools.

> The phrase “evenly distributed across the cluster” means that whatever is being managed - for example, 
> pods, data, or requests - is spread out fairly and proportionally among all the available nodes (machines) in the cluster, 
> instead of being concentrated on just a few of them.
>
> for real HA, distribute across AZs; having pods on different nodes in one AZ only protects you from single-node failures, 
> not from AZ outages or zonal maintenance.

## Solution
### Setup
To run the solution and ensure it works as expected I use [Docker Desktop](https://www.docker.com/products/docker-desktop/) 
following version
![Docker Desktop Version](img/docker_version.png "Docker Desktop Version")

And Kubernetes Cluster with following configuration: 1 control-plane and 3 workers
![K8S Cluster Config](img/k8s_config.png "K8S Cluster Config")

Nodes are
![K8S Nodes](img/k8s_nodes.png "K8S Nodes")

### Application
To run application and check how it looks I use docker compose file
compose.yaml
```yaml
---
services:
  httpbin:
    platform: linux/amd64
    image:    kennethreitz/httpbin:latest
    restart:  unless-stopped
    ports:
      - 8080:80
```

Run following command 
```shell
docker compose up -d
```
and in your browser navigate to the url http://127.0.0.1:8080/

You should see following web application
![Application](img/app_local.png "Application")

### Kubernetes Deployment

To deploy the application to our local Kubernetes cluster I've created [deployment.yaml](k8s/httpbin/deployment.yaml)
file with block of configuration which instruct Kubernetes to evenly distributed application pod
across multiple nodes of the cluster
```yaml
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: httpbin
          matchLabelKeys:
            - pod-template-hash
```
if condition is unsatisfiable - Kubernetes anyways try to run the application.
> To prevent this - change **whenUnsatisfiable** from ScheduleAnyway to DoNotSchedule

> If a cluster has worker nodes in different availability zones - we can change **topologyKey** to
> a label, which represents availability zone.

Apply Kubernetes manifest
```shell
kubectl apply -f k8s/httpbin/deployment.yaml
```
start kubectl proxy 
```shell
kubectl port-forward deploy/httpbin 8080:80
```
and in your browser navigate to the url http://127.0.0.1:8080/
> be sure you stop docker compose using command
> ```shell
> docker compose down -v
> ```

You should see the same application as you saw before
![Application](img/app_local.png "Application")

To ensure pods are distributed across multiple nodes, run following command
```shell
kubectl get po -owide
```
You should see similar output
![Application pods](img/pods.png "Application pods")

Or via **k9s**
![Application pods](img/pods_k9s.png "Application pods")

### Cleanup
To uninstall application from the cluster run following command
```shell
kubectl delete -f k8s/httpbin/deployment.yaml
```

### What is not included to the solution

1. In real life we use Kubernetes service, HPA, PDB, Ingress and other Kubernetes resources in order to expose an application and increase it's availability
2. It is highly recommended to work on application security:
   - It is a bit old and there are many critical vulnerabilities
   - We should not write to FS in a container. We have to use volumes.
   - We should create non-root OS user/group and use it to run application
   - It's better to make container distro-less: prevent OS login to the container
3. I didn't mention about how to expose Kubernetes application to internet.
