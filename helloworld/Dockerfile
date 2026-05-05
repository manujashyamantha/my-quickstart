# Step 1: Use an official WildFly image as the base
FROM quay.io/wildfly/wildfly:latest

# Step 2: Copy the WAR file from the Maven build into the deployment folder
COPY target/helloworld.war /opt/jboss/wildfly/standalone/deployments/

# Step 3: Expose the standard HTTP port
EXPOSE 8080

# The default command in the base image starts WildFly automatically
