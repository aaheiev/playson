# Playson 
> Technical Interview - Take Home

### Please see the details below:
Create a Kubernetes deployment using the public Docker image kennethreitz/httpbin. 
Ensure the deployment is evenly distributed across the cluster. 
Follow Kubernetes, container, and security best practices. 
Keep the solution minimal and clean. 
Demonstrate that the container is up and running -- the method of verification is up to you. 
Please document your solution clearly. 
As a result, we want a public repo in any version control system.

> While the use of LLMs is not completely forbidden, we encourage you to rely primarily on your own skills. The take-home assignment should represent your own thinking and not be designed with heavy use of AI tools.

The phrase “evenly distributed across the cluster” means that whatever is being managed - for example, 
pods, data, or requests - is spread out fairly and proportionally among all the available nodes (machines) in the cluster, 
instead of being concentrated on just a few of them.

for real HA, distribute across AZs; having pods on different nodes in one AZ only protects you from single-node failures, 
not from AZ outages or zonal maintenance.
