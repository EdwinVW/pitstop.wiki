This describes the prerequisites for running the application locally on your machine.
 
Make sure you have the latest version of [Docker Desktop](https://www.docker.com/products/docker-desktop "Docker Desktop") installed and running smoothly on your machine. This sample only uses Linux based containers. Also make sure everything is configured correctly in order to pull Docker images from the public Docker hub.

To run everything on 1 machine, you need to make sure enough resources (CPU and memory) are available for Docker. Increase the number of CPUs to at least 4 and the amount of memory to at least 5 GB. You can do this on the *Advanced* tab of the Docker settings dialog:

If you are running Docker Desktop on WSL2 on Windows, you can configure the maximum available resources for Docker using a `.wslconfig` config file. See [this article](https://docs.microsoft.com/en-us/windows/wsl/wsl-config) for more information.

## Additional prerequisites for building and running outside Docker
If you want to build the solution or run the unit-tests on your machine (outside of Docker), you need the .NET SDK version that is specified in the `global.json` file in the `src` folder. If you also want to run the web-app outside of Docker, you need [Node.js](https://nodejs.org/) and [pnpm](https://pnpm.io/) for building its front-end (see the `README.md` in the `src/WebApp` folder). The Docker build of the web-app takes care of this by itself.

## Additional prerequisites for running on Kubernetes
If you want to use Kubernetes to run the Pitstop application, you need a Kubernetes cluster to run it on. Fortunately, Docker Desktop offers a way to run Kubernetes locally on your machine. To enable Kubernetes, check the *Enable Kubernetes* check-box on the *Kubernetes* tab of the Docker settings dialog.

## Additional prerequisites for using Istio as service-mesh
All the scripts for running the application using Istio are available in the repo, so you can run the application with an Istio service mesh. The installation of Istio itself is described in [Run the application with a Service Mesh](Run%20the%20application%20with%20a%20Service%20Mesh).
