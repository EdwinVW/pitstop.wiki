This will describe how to run the Pitstop solution using a Service Mesh. 

>This description assumes you have used Pitstop using Kubernetes (a.k.a. 'k8s') by following the description in [Run the application using Kubernetes](Run%20the%20application%20using%20Kubernetes). If this is not the case, please follow the instructions in this description and you have Pitstop running successfully on Kubernetes to make sure you have satisfied all the prerequisites for running the service-mesh. 

### Service mesh introduction
A service mesh is an infra-structure layer that will handle all communication between services in a distributed (or microservices) based system. This enables you to handle all kinds of cross-cutting concerns like: monitoring, security, traffic-routing, resiliency, etcetera. And the cool thing is that it does this on an infrastructure (network) level and it's transparent for you as a developer: you don't have to change anything in your application. 

When you add a service mesh to a Kubernetes cluster, it does its magic by injecting a so called *side-car* container into each pod you specify. This side-car container will handle all incoming and outgoing communication with the container that runs your code (lets call this the *app container*). We call this 'mesh' of interconnected pods the *data plane*. This is also referred to as *east-west* traffic.

A service mesh also contains a *control plane*. This is formed by the set of components that manage the service mesh. These are containers that run on Kubernetes next to your application. Below you find a schematic overview of what this looks like:

![](img/service-mesh-sidecars.png)

There are several service mesh implementations available, but for Pitsop I've evaluated *Istio*. I will describe how to install both Istio on your Kubernetes cluster and run Pitstop with this service mesh implementation.

### Istio
Istio is an open-source service mesh implementation that runs on Kubernetes (among others). See [https://istio.io](https://istio.io) for more information.

### Installing Istio
You can install Istio in 2 ways:

- Method 1: With the scripts supplied with Pistop. I keep these scripts up-to-date with the latest Istio release as good as possible. But this could lag a bit behind when a new version of Istio is released.
- Method 2: From scratch using the latest versions of Istio and Helm. This will ensure you're running the latest version of Istio. 

#### Method 1
1. Open a command-prompt and change the current folder to the `src/k8s/istio` folder within the Pitstop repo.
2. Create the Istio namespace: `kubectl create namespace istio-system`.
3. Create a secret for Kiali (more on that later): `kubectl apply -f .\kiali-secret.yaml`.
5. Install the istio CRDs: `kubectl apply -f istio-crds.yaml`.
6. Wait for the CRDs to install before continuing with the next step. With the command `kubectl get crds | Select-String ".istio.io" | measure-object -line` (or `kubectl get crds | grep 'istio.io\|certmanager.k8s.io' | wc -l` on Linux) you can check which CRDs are installed. If everything is installed, this should yield 53 lines. 
8. Install the Istio control-plane: `kubectl apply -f .\istio.yaml`.
9. Check whether or not all Isio control-plane pods are running or completed: `kubectl get pods -n istio-system`. Off course you can also check this by inspecting the resources in the istio-system namespace using the Kubernetes Dashboard.

#### Method 2 
Download Istio from the [istio web-site](https://istio.io) (click the download link). Also install Helm by downloading the latest release from the [Helm Github repo](https://github.com/helm/helm/releases/latest). Unzip both tools in a folder somewhere on your file-system and make sure both folders are added to the path environment-variable so the tools are available everywhere.

Now execute the following steps to install Istio on your Kubernetes cluster: 

1. Open a command-prompt and change the current folder to the `src/k8s/istio` folder within the Pitstop repo.
2. Create the Istio namespace: `kubectl create namespace istio-system`.
3. Create a secret for Kiali (more on that later): `kubectl apply -f .\kiali-secret.yaml`.
4. Create a yaml file for installing the Istio CRDs using Helm: `helm template D:\Tools\Istio\install\kubernetes\helm\istio-init --name istio-init --namespace istio-system > istio-crds.yaml`.
5. Install the istio CRDs: `kubectl apply -f istio-crds.yaml`.
6. Wait for the CRDs to install before continuing with the next step. With the command `kubectl get crds | Select-String ".istio.io" | measure-object -line` (or `kubectl get crds | grep 'istio.io\|certmanager.k8s.io' | wc -l` on Linux) you can check which CRDs are installed. If everything is installed, this should yield 53 lines. 
7. Create a yaml file for installing the Istio control-plane using Helm: `helm template D:\Tools\Istio\install\kubernetes\helm\istio --name istio --namespace istio-system --set grafana.enabled=true --set kiali.enabled=true --set tracing.enabled=true > istio.yaml`.
8. Install the Istio control-plane: `kubectl apply -f .\istio.yaml`.
9. Check whether or not all Isio control-plane pods are running or completed: `kubectl get pods -n istio-system`. Off course you can also check this by inspecting the resources in the istio-system namespace using the Kubernetes Dashboard.

### Starting the application
Execute the following steps to start the application:

1. Open up a command-prompt and change the current folder to the `src/k8s` folder within the Pitstop repo. 
2. Issue the following command: `start-all.ps1 -istio` or `start-all.sh -istio`. This will start the solution with Istio. 

The start-all script uses the Kubernetes CLI (kubectl) to apply the same Kubernetes config-files as when starting the app using Kubernetes. But by specifying `-istio` on the command-line, the following Istio specific config-files are used:

| Config file | Description |
|:-|:-|
| customermanagementapi-v1-istio.yaml | Creates the CustomerManagement v1 deployment |
| customermanagementapi-v2-istio.yaml | Creates the CustomerManagement v2 deployment |
| customermanagementapi-svc.yaml | Creates the CustomerManagement service |
| vehiclemanagementapi-istio.yaml | Creates the VehicleManagement deployment and service |
| workshopmanagementapi-istio.yaml | Creates the WorkshopManagement deployment and service |
| webapp-istio.yaml | Creates the WebApp deployment and service |

On the Kubernetes cluster, the following setup will be running:

![](img/k8s-cluster.png)
![](img/k8s-legend.png)

### Checking the status of the application
You can check whether or not the application was started successfully using the Kubernetes CLI. Execute the following command: `kubectl get pods -n pitstop`. This will show you an overview of all the pods that are started in the Pitstop namespace. You should see something like this:

![](img/k8s-running.png) 

It could take some time for pods to get up & running so you could see some other statuses in the list.

### Testing the application
Follow the steps below to test the application functionality:

- Follow the steps described in [Testing the application](Testing%20the%20application) to test the application functionality.
- See [Logging](Logging "Logging") to learn how to get to the application logging.
- In the logging you might see some errors during start-up. See [Resiliency](Resiliency "Resiliency") to learn where these errors are coming from. 

### Using the service-mesh capabilities
Now we are running the app with Istio as service mesh, we get a lot of additional capabilities. Some of them will be described below.

#### Observability
Istio offers several ways of looking at traffic using different monitoring capabilities (additionally to the default Kubernetes dashboard). The dashboards we will look at are: *Grafana* and *Kiali*.

In order to use the Istio monitoring tools, you need to forward some ports. I have created a script to do this for the Kubernetes Dashboard and the the Istio dashboards:

1. Open up a command-prompt and change the current folder to the `src/k8s` folder within the Pitstop repo. 
2. Issue the following command: `start-dashboards.ps1 -istio` or `start-dashboards.sh -istio`. This will make sure you can access all the dashboards (including the Kubernetes dashboard).

> You can examine the *start-dashboards* script to see how to expose ports for using the dashboards.  

##### Grafana
Grafana will give you deep insight into the traffic and workloads running on the service mesh. 

In order to access Grafana, open the following url in a browser: [http://localhost:3000/dashboard/db/istio-mesh-dashboard](http://localhost:3000/dashboard/db/istio-mesh-dashboard). 

See the [Istio Grafana documentation](https://istio.io/docs/tasks/telemetry/metrics/using-istio-dashboard/#viewing-the-istio-dashboard) on how to navigate the various dashboards.

##### Kiali
Kiali is another dashboard that will give you deep insight into the traffic and workloads running on the service mesh. A specific feature in Kiali that is pretty helpfull in understanding your application topology is the Graph view. This will create a visual graph of your application topology based on the metrics reported by the sidecars:

![](img/istio-kiali-graph.png)  

As you can see, the graph also indicates error in the topology. In the example image, the *WorkshopManagementAPI* service is not available and returns an HTTP status-code 500 (error).

In order to access Kiali, open the following url in a browser: [http://localhost:20001/kiali/console](http://localhost:20001/kiali/console). When you are prompted to login, use user-name: `kiali-admin` and password: `kiali-admin-password` (this is configured using the `kiali-secret.yaml` file that you applied during the installation of Istio).

See the [Istio Kiali documentation](https://istio.io/docs/tasks/telemetry/kiali/#generating-a-service-graph) on how to navigate the various dashboards.

#### Using Istio for intelligent traffic routing
You can use Istio for routing traffic through you app components. This enables all kinds of interesting scenarios often wanted in DevOps situations, some of which are:

- Canary releasing
- A/B testing
- Chaos engineering for testing resiliency

If you want to see how you can leverage Istio to enable these kinds of scenarios using the Pitstop application, watch the [dotnetFlix video](https://youtu.be/YJZGh53-on8) I recorded about this. In this video I will show you how to do this using scripts that are available in the Pitstop repo.

## Stopping the application
To stop all the Pitstop components, execute the script `stop-all.ps1` or `stop-all.sh`. This script will use kubectl to delete all the Pitstop components from the cluster. Give all the pods some time to terminate. You can check whether or not everything has been deleted by getting all components in the Pitstop namespace: `kubectl get pods -n pitstop`.
