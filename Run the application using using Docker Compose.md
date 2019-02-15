This will describe how to run the Pitstop solution using Docker-Compose.  

Execute the following steps to start the application:
- Make sure your have satisfied the [Prerequisites](Prerequisites) and you have built all the Docker images as described in [Building the Docker images](Building%20the%20Docker%20images). You can also pull the images from the Pitstop repo available in Docker Hub.
- Open up a Powershell window and go to the `Pitstop/src` folder. 
- Issue the following command: `docker-compose up`. This will start the solution with a single instance of the API services. 
 
> You can also use the *StartSolution.ps1* / *StartSolution.sh* scripts to start the solution.

## Scaling services
If you want to start the solution with multiple instances of the API services running, use the following command: `docker-compose up -d --scale customermanagementapi=2 --scale vehiclemanagementapi=2 --scale workshopmanagementapi=3`. This uses the *scale* argument to specify the number of instances of each services that must be started. The docker-compose networking stack will automatically load-balance the requests over the available instances. From the client perspective nothing needs to change. It can still communicate with a service by using the container-name specified in the `docker-compose.yml` file (e.g. `workshopmanagementapi`) as if there was only 1 instance. But when you look at the started containers, you will see multiple instances running with a name that is postfixed with a number (e.g. `workshopmanagementapi_1`, `workshopmanagementapi_2`).


## Next steps:
- See [Logging](Logging "Logging") to learn how to get to the application logging.
- In the logging you might see some errors during start-up. See [Resiliency](Resiliency "Resiliency") to learn where these errors are coming from. 
- Follow the steps described in [Testing the application](Testing%20the%20application) to test the application functionality.