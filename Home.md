Welcome to the spring-authorization-server wiki!

This document explain how we can create our own authorization server with the help of Spring Boot, Spring Security.

# Configuration

## Important pom.xml Components
### parent
```xml
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>1.5.6.RELEASE</version>
</parent>
```
### dependencies
```xml
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-oauth2</artifactId>
</dependency>

<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-security</artifactId>
</dependency>

<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

### dependency management
```xml
<dependencyManagement>
	<dependencies>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-dependencies</artifactId>
			<version>Camden.RELEASE</version>
			<type>pom</type>
			<scope>import</scope>
		</dependency>
	</dependencies>
</dependencyManagement>
```

## Add @EnableAuthorizationServer annotation to SpringBootApplication

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.security.oauth2.config.annotation.web.configuration.EnableAuthorizationServer;

@SpringBootApplication
@EnableAuthorizationServer
public class SpringAuthorizationServer {

  public static void main(String[] args) {
		SpringApplication.run(SpringAuthorizationServer.class, args);
	}
}
```

## Add configuration details in application.properties
```properties
server.port=9000
server.context-path=/services
#following are unique for each client
security.oauth2.client.client-id=ganeshPol
security.oauth2.client.client-secret=gpol@007Secret220482
#types of grants :- initially for testig we are setting all 
security.oauth2.client.authorized-grant-types=authorization_code,refresh_token,password,client_credentials
# it can be anything but for initial testing purpose and for generic nature we defined read write 
#these are permissions
security.oauth2.client.scope=read,write
```

## Add In Memory Authentication

Please refer com.gp.ServiceConfig class of this repository


