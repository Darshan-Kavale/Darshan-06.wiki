Welcome to the Darshan-06 wiki!
# Devops certificate course notes:-


# Day-01

-:Command lines:-
$sudo -s
$ls -->Command used to list the files.
#pwd-->it's used to print current working directory.
#mousepad-->is used to text file 
d->directory 
r->read
w->write
X-execute
#Cat-->another type of text file
#chmod add u+rwx,g+rwx,o+rwx-->it's used to increase and decrease access of others
#ls-la
#mkdir-->make directory 
#cd-->change directory 
#cd ..-->go back to directory 


# Day 2
*Docker* --> Docker is an operating system for containers

mkdir myapp --> Make the directory of myapp
cd myapp
touch Dockerfile--->To create Dockerfile

FROM alpine
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"]

cat Dockerfile

docker build -t my-alpine-app. -->Convert to image
docker run my-alpine-app

Afternoon Session
rm-->To remove the file

mkdir myapp && cd myapp
touch dockerfile --> To create a app.py file

FROM python:3
WORKDIR /app
COPY . /app
RUN pip install flask
CMD ["python", "app.py"]

touch app.py
past in file to created app.py
from flask import Flask
app = Flask(_name_)

@app.route("/")
def index():
    return "Hello, Web from Docker!"

if _name_ == "_main_":
    app.run(host="0.0.0.0")

docker build -t flask-app . -->build the application (convert to image)
docker run -p 5000:5000 flask-app --> run in port 5000

# Day-3
1) SSHb-keygen

2) Enter a name for the SSH-KEY1 and skip the password

3) SSH sshkey1 ip172-18-0-16-d1ibsac69qi000ctomcg@direct.labs.play-with-docker.com

4)What is Git?
-->Git is a free and open source distributed version control system used for tracking changes in source code during software development And also called version control system.

5)What is Git-hub?
-->Website that allows develops to store and manage their code using git And also called version control system.

# Day-4

1)Git
Git is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on a project simultaneously, manage code history, and collaborate efficiently.

2)Docker
Docker is a platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that include everything needed to run the application (code, runtime, libraries, etc.).

3)Virtualization
Virtualization is the process of creating virtual instances of computing resources, such as operating systems, servers, or storage, on a single physical hardware system using a hypervisor. 

4)Container
  A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making them faster and more resource efficient.

5)Hypervisor
A hypervisor (also called a virtual machine monitor or VMM) is a software layer that enables the creation and management of virtual machines (VMS ) by allocating physical resources to each VM.

Afternoon Session:-
docker container rundname nginx-1 p 80:80 nginx

docker container 1s

docker swarm init-advertise-addr=192.168.0.13

docker swarm join-token

SWMTKN-1-621hdy7u66x81s8nnvq45ce7hv665sdntyr5mhv6apsw7t

b2tt-626ezmw641rg04hr67cgoqjk0 192.168.0.13:2377
ssh-keygen

# Day-5

Go to docker hub & login 

docker pull hello-world
docker images
docker run hello-world 

Search "busybox" in Docker Hub 

docker pull busybox:1.32.0
docker images 
docker run busybox:latest

docker pull elmsln/haxcms
docker run -p 80:80 elmsln/haxcms

Afterlaunch:-
docker network create --driver overlayer vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 


Loginto Ngrok 

docker run --name supergrok -d jpetazzo/supergrok 

docker logs supergrok

docker run --net host -ti jpetazzo/ngrok https 10.0.3.5:8000


docker service create --name redis --network vote redis 

docker service ls 


docker run --net host -ti jpetazzo/ngrok https 10.0.3.3:8000

Node 2* last ngrok




