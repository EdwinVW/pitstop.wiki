This will describe how to run the Pitstop solution using Kubernetes.

> This description assumes you have basic knowledge of Kubernetes concepts. It will help to understand what's going on if you're familiar with things like: nodes, deployments, pods, services, replica-sets and namespaces. If this is not the case, check-out the [Kubernetes documentation](https://kubernetes.io/docs/concepts/ "Kubernetes documentation") to learn about these concepts before continuing with this description.

Execute the following steps to start the application:
- Make sure your have satisfied the [Prerequisites](Prerequisites) (also for Kubernetes) and you have built all the Docker images as described in [Building the Docker images](Building%20the%20Docker%20images). You can also pull the images from the Pitstop repo available in Docker Hub.
- Open up a Powershell window and go to the `Pitstop/src/k8s` folder. 
- Issue the following command: `./start-all.ps1` or `./start-all.sh`. This will start the solution. 

## Checking the status of the application
You can check whether or not the application was started successfully using the Kubernetes CLI. Execute the following command: `kubectl get pods -n pitstop`. This will show you an overview of all the pods that are started in the Pitstop namespace. You should see something like this:

![](img/k8s-running.png) 

It could take some time for pods to get up & running so you could see some other statuses in the list.

## Next steps:
- See [Logging](Logging "Logging") to learn how to get to the application logging.
- In the logging you might see some errors during start-up. See [Resiliency](Resiliency "Resiliency") to learn where these errors are coming from. 
- Follow the steps described in [Testing the application](Testing%20the%20application) to test the application functionality.