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

# Day-6

GITHUB COMMANDS:-
1. Initializes a new Git repository in your local folder. Run this inside the folder that
contains your webpage.

git init

2. Sets your Git identity. Required once per machine.

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

3. Adds all modified/created files to the staging area (prepares them to be committed).
git add .

4. Commits the changes with a message (a snapshot of your current work)
git commit -m "Your commit message"

5. Links your local repo to GitHub remote repo. Replace with your actual repo URL.

git remote add origin https://github.com/yourusername/your-repo.git

6. Verifies the connected remote repository.

git remote -v

7. Pushes your local code to GitHub’s main branch for the first time (the -u links your
local and remote branch).
git push -u origin main

8. Pushes changes after the initial -u is set.
git push

9. Pulls the latest code from GitHub into your local project. Resolves if others have
updated the repo.

git pull

10. Downloads a GitHub repo to your local system.
git clone https://github.com/username/repo.git

11. Shows the status of your files (tracked, modified, untracked).
git status

12. Shows commit history.
git log

13. Shows the changes between commits or your working directory and the last commit.
git diff

14. Lists all branches and highlights the current one.
git branch

15. Creates a new branch.
git branch branch_name

16. Switches to another branch.
git checkout branch_name

17. Merges another branch into your current branch.
git merge branch_name

18. Discards changes in the working directory (uncommitted).
git restore filename

19. Unstages a file (removes it from staging area)
git reset HEAD filename

20. Resets the entire project to the last commit ( DANGEROUS!) .
git reset --hard

21. Temporarily saves your work and resets working directory.
git stash

22. Restores the saved stash.
git stash pop

23. Tags a version release (useful in production).
git tag v1.0

Example Flow to Upload Your Webpage to GitHub
cd your-project-folder
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/repo-name.git
git branch - M main
git push -u origin main
GitHub Container Registry (GHCR) using GitHub
Actions
Docker file:
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
app.py
from flask import Flask, jsonify
import datetime
import random
app = Flask(name)
@app.route("/")
def home():
return "

🚀DevOps Dashboard API
Try /status to see CI/CD pipeline info.
@app.route("/status")
def status():
stages = ["Build", "Test", "Deploy"]
results = ["Success", "Failed", "Running", "Queued"]
if name == "main":
app.run(host="0.0.0.0", port=5000)
requirements.txt
Flask==2.3.2
.github/workflows/docker-buid.yml
pipeline_data = {
 "pipeline_id": random.randint(1000, 9999),
 "project": "DevOps-Demo",
 "status": random.choice(results),
 "last_run": datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
 "stages": {
 stage: random.choice(results) for stage in stages
 }
}
return jsonify(pipeline_data)
name: Docker CI/CD
on:
push:
branches: [main] # Triggers when pushing to the main branch
jobs:
build-and-push:
runs-on: ubuntu-latest
Save Docker name and password in Secrets
Secret Name Value
DOCKER_USERNAME uname
DOCKER_PASSWORD (your Docker password or token)
steps:
- name: Checkout source code
 uses: actions/checkout@v3
- name: Set up Docker Buildx
 uses: docker/setup-buildx-action@v3
- name: Log in to Docker Hub
 uses: docker/login-action@v3
 with:
 username: ${{ secrets.DOCKER_USERNAME }} # -> tenet00
 password: ${{ secrets.DOCKER_PASSWORD }} # -> DOCKER?/TENET^NOTREALLY (as
secret)
- name: Build and push Docker image
 uses: docker/build-push-action@v5
 with:
 context: .
 push: true
 tags: tenet00/testforactions:latest

Hosting :
https://railway.app
https://render.com

# Day-7
🔁CI (Continuous Integration)
A development practice where developers frequently merge code changes into a shared
repository. Each merge triggers automated builds and tests to detect issues early.

🚀CD (Continuous Deployment/ Continuous Delivery)
Continuous Delivery: Automatically prepares code for release to production but
requires manual approval.

Continuous Deployment: Automatically releases every successful change to
production without human intervention.

🔄Pipeline
A set of automated steps to build, test, and deploy code. It defines the flow from code
commit to production deployment, often consisting of multiple stages (build → test →
deploy).

🐳Docker Hub
A cloud-based registry service by Docker where users can find, share, store, and manage
Docker container images.

🔒Private Registries
Docker image repositories that are not public. Organizations use them to securely store
and distribute proprietary images (e.g., Amazon ECR, GitHub Container Registry, Harbor).

📤📥Pushing and Pulling Images
Push: Upload a local Docker image to a remote registry.
Pull: Download a Docker image from a registry to your local machine.

🏗Multi-Stage Builds
A Dockerfile technique where multiple FROM instructions are used to create cleaner,
smaller images by separating build and runtime environments. Great for optimizing image
size and security.

GitHub Actions Basics
Workflows: YAML files that define automated processes ( CI/CD) .
Jobs: A group of steps that run in the same environment.
Steps: Individual tasks like checking out code, installing dependencies, or running
tests.
Triggers: Events that initiate workflows, like push , pull_request , or schedule.

Docker Deployment Methods
Local Deployment: Running Docker containers on your development machine or on￾prem servers.
Cloud Deployment: Deploying containers on cloud platforms ( AWS, Azure, GCP)
using services like ECS, AKS, GKE, or AppRunner.

🟢🔵Blue-Green Deployment
Maintains two environments ( Blue and Green). One is live while the other is idle. You
deploy to the idle one and switch traffic to it once verified, ensuring zero downtime.

🐤Canary Deployment
Releases new updates to a small subset of users before rolling it out to everyone. It’s a
way to test in production without impacting all users.

🔁Rolling Deployment
Updates instances in batches without downtime. Gradually replaces old versions with
new ones, reducing risk while keeping the system available.

☁️Cloud Provisioning Basics
EC2 ( Elastic Compute Cloud): A virtual server in AWS used to run applications.
Firewall Rules: Security rules that control inbound/outbound traffic to instances.
Ports: Communication endpoints (e.g., port 80 for HTTP, 443 for HTTPS, 22 for SSH)
that must be open for specific services to work.

