


Description | Commands
-- | --
Docker ps | List all active containers
Docker images | List all active images
Docker ps -a | List all container including inactive ones
Docker images -a | List all images including inactive ones
Docker inspect <Image id> | All info for the image
Docker run —name <container name> -p <host_PORT>:<contianer:port> <image_name> | Run the container in specific port
Docker inspect <container_Id> | Inspect info for a container
Docker logs <contianer_id> | See logs for a container
Docker exec <container_id> <CMd> | To go inside container
Docker exec -it <container_id> <CMD>.  Ex: docker exec -it 5db9df618cdc /bin/sh | To go inside container in interactive
Docker rm <container_name> | Remove the container
Docker stop <containerID> <contianerID> | Stop multiple container
Docker rmi <imageId:tagname orimagename: tagname> | Delete the images
Docker system prune | Delete each and everything
  | 

<h2> Basic docker build </h2> <br>



Description | Command
-- | --
Building own docker images: | 1. Create Docker File <br/> 2.run man clean install <br/> 3.build docker image  <br/>  docker build -t <reponame>/<imagename>:<tag version> <path for current directory if you are in same directory give . symbol> <br/>  Example:  docker build -t mymicroservices/serviceregistry:0.0.1 .
Adding env variables | docker run -d -p4004:4004 -e EUREKA_SERVER=http://host.docker.internal:8761/eureka -e CONFIG_SERVER_URL=host.docker.internal --name apigateway 5ff917a89ab9
Docker login | Docker login -u  <username> -p <password>
Tag docker image | docker tag  mymicroservices/apigateway:0.0.1 jananiselvaraj26/apigateway:latest
Push the image | docker push jananiselvaraj26/apigateway:latest

## Docker compose

Description | commands
-- | --
Docker compose:(detached mode) interactive mode | docker-compose -f docker-compose.yml up -d
Docker compose: | docker-compose -f docker-compose.yml up



value | description
-- | --
depends_on | Will wait only when container starts does not wait until server is up
Health check: | Test for health check and by sending curl command </br>  Example:  healthcheck:       test: ["CMD","curl","-f","http://configserver:9296/actuator/health"]       interval: 10s       timeout: 5s       retries: 5
depends_on:<br>      configserver:         condition: service_healthy | Will wait until configserver is started and curl command from health check returns health then apigateway will start

## [sample](https://github.com/jananiselvaraj26/learning/blob/main/docker-compose.yml)


## Jib maven plugin -creates docker images automatically and pushes to repo

Add pom.xml plugin

<plugin>
	<groupId>com.google.cloud.tools</groupId>
	<artifactId>jib-maven-plugin</artifactId>

	<configuration>
		<from>
			<image>openjdk:17</image>
		</from>
		<to>
			<image>registry.hub.docker.com/mymicroservices/${artifactId}</image>
			<tags>${project.version}</tags>
		</to>
	</configuration>
</plugin>


Add .m2/setting.xml 

<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
       <localRepository>${user.home}/.m2/repository</localRepository>

       <servers>
        <server>
           <id>registry.hub.docker.com</id>
           <username>dockerusername</username>
           <password>dockerpassword</password>
         </server>
        </servers>

</settings>

Command :

Mvn clean install jib:build

