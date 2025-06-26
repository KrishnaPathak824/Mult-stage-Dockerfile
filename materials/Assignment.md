# Assignment 8

---

## Lab Setup

- Used fedora virtual machine with NAT networking.

---

## Question no 1 : Multi-stage Dockerfiles for the full-stack application:

## Frontend multi-stage Dockerfile

## Steps:

1. Pulled a light base image of `node:18-alpine`.

![alt text](image.png)

2. Created the multistage docker container for the frontend.

- Created the base stage where the `package-json` and `yarn-lock` was copied and then the yarn install with `--frozen-lockfile` where the necessary dependencies don't change.

![alt text](image-44.png)

- Built the base stage.

![alt text](image-2.png)

- Similarly the build stage was created where the node_modules are copied from the base stage and the contents of the application was copied to the working directory of the image.

![alt text](image-45.png)

- The container with build stage was also built successfully.

**Some issues on the frontend code was found out which was fixed.**

![alt text](image-3.png)

![alt text](image-5.png)

3. The `nginx:alpine` image was pulled from dockerhub and the production stage was created where the frontend build folder is moved to the root `/usr/share/nginx/html` and `nginx.conf` is replaced with the `default.conf`.

![alt text](image-6.png)

![alt text](image-46.png)

4. The nginx configuration was built and the root where the frontend build file is placed after the build stage.

![alt text](image-8.png)

5. The multistage Dockerfile with base,build and production stages are created and the docker image was built which ran smoothly.

![alt text](image-10.png)

6. The container of frontend was created in detach mode with port forwarding to the external port of host 80 and internal port 80 of VM.

![alt text](image-11.png)

---

**Error**:

- The container was exiting immediately and the error was figured out using interactive mode of the container.

![alt text](image-14.png)

- The nginx.conf file had missing `;`.

![alt text](image-16.png)

---

# Backend Multistage Dockerfile

7. The both backend Dockerfile was created where the yarn install is performed before copying the code from the VM to the working directory of the docker image and a script was created which was used to migrate and start the server.

- The Dockerfile for backend1 was created and the image was built successfully.

![alt text](image-38.png)

![alt text](image-39.png)

- The Dockerfile for backend2 was created and the image was built successfully.

![alt text](image-20.png)

- The script file was created for both backends which is used to migrate the backend and start the server.

![alt text](image-40.png)

- The script file was made executable.

![alt text](image-23.png)

---

## Database Dockerfile

Created a dockerfile for the database from the base inage `postgres:17-alpine`.

When the Docker container is started, the entrypoint is determines the init.sql file in /docker-entrypoint-initdb.d/ and executes it.

![alt text](image-25.png)

The init.sql script was used to create fellowship database with user fellowship and granting privileges to the user.

![alt text](image-24.png)

The database image was built sucessfully.

![alt text](image-26.png)

The database container was run with network blog-network which was the custom network that was created and it run smoothly.

![alt text](image-28.png)

The `backend1` container was run with network `blog-network`.

![alt text](image-29.png)

The `backend1` container was exiting immediately after being ran and the logs of the `backend1` container is created.

It showed a authentication error in the database for user "fellowship".

![alt text](image-31.png)

![alt text](image-32.png)

The `init.sql` script was updated and encrypted password was added.

![alt text](image-30.png)

**The issue was resolved when the `my-postgres` backend container in interactive mode and the password of the database was changed from the `fellowship` database.**

Both the backends are ran with network blog-network and both were running smoothly.

![alt text](image-33.png)

![alt text](image-34.png)

The running containers were checked using `docker ps` and all the 4 container for the two backends, database and frontend were running.

![alt text](image-35.png)

The backend servers were tested by using `curl` and the backend servers were running smoothly.

![alt text](image-36.png)

![alt text](image-37.png)

The dockerignore ignores these files while building the docker image.

![alt text](image-47.png)

## Leverage Caching and Clean up unnecessary files

- The Dockerfile was created in a way that was leveraging caching like installing dependencices before copying the code, copying node_modules from base image.

- Cleaned script, Dockerfile in production stage.

![alt text](image-50.png)

- Cleaned default nginx html files in production stage.

![alt text](image-51.png)

---

## Question no 2:

**Pushing docker image to the Dockerhub.**

The images were tagged and pushed to dockerhub.

![alt text](image-42.png)

![alt text](image-43.png)

---

## Question no 3:

The issues while orchestrating multiple containers:

1. **Application not accessible from Host :**

While trying to open the application in the host browser with the IP address of the VM it was not working. It was not being mapped properly.

`sudo iptables -P FORWARD ACCEPT`
`sudo iptables -A FORWARD -i enp0s8 -o docker0 -j ACCEPT`
`sudo iptables -A FORWARD -i docker0 -o enp0s8 -j ACCEPT`

By default Linux blocks forwarding traffic from the docker container to the outside world.

The iptables commands were configured for packet forwarding rules in Linux to allow network traffic between two interfaces between the host machine and Docker's internal bridge network.

2. **The network custom blog-network for all containers needs to be include while running the containers.**

3. **The different containers needs to be manually started.**

4. **Port Conflicts: Used unique port and mapped them correctly to the host.**

---
