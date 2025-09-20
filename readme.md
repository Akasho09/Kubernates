#

### A container
 in Docker is a lightweight, standalone, executable package that includes everything needed to run a piece of software — code, runtime, libraries, environment variables, and configuration files — all bundled together.

- It’s like a virtual machine but more efficient because it shares the host operating system's kernel rather than duplicating an entire OS.

### Orchestration 
refers to the automated management, coordination, and scaling of multiple containers across one or more servers.

## container Orchestration:


## Kubernetes 
- (popularly known as k8s) is a container orchestration engine, which as the name  suggests lets you create, delete, and update containers

### This is useful when
- You have your docker images in the docker registry and want to deploy it in a cloud native fashion
- You want to not worry about patching, crashes. You want the system to` auto heal`
- You want to autoscale with some simple constructs
- You want to observe your complete system in a simple dashboard

### Working
- Your frontend, backend are all pods in your kubernetes cluster
![alt text](image.png)

### Nodes
In kubernetes, you can create and connect various machines together, all of which are running kubernetes. Every machine here is known as a node.
- There are two types of nodes
    - Master Node (Control pane) - The node that takes care of deploying the containers/healing them/listening to the developer to understand what to deploy
    ![alt text](image-1.png)
    - Worker Nodes - The nodes that actually run your Backend/fronten

### Cluster
A bunch of worker nodes + master nodes make up your kubernetes cluster . You can always add more / remove nodes from a cluster.

- Format : d2557e4cb709   kindest/node:v1.34.0   "/usr/local/bin/entr…"   2 minutes ago    Up 2 minutes    127.0.0.1:55973->6443/tcp   c1-control-plane
    - 55973 port of mac is exposed and transfers data to 6443 of cluster.
    - accessible aat https://localhost:56009
    - ~/.kube/config stores the credentials (certs, tokens) to connect securely to that API.

### Pods
A pod is the smallest and simplest unit in the Kubernetes object model that you can create or deploy
![alt text](image-2.png)

### Creating a k8s cluster
- using kind
    - brew install kind 

- create a 1 node cluster
    - kind create cluster --name local

- Multi node setup
    - Create a clusters.yml file
     '''yml
        kind: Cluster
        apiVersion: kind.x-k8s.io/v1alpha4
        nodes:
        - role: control-plane
        - role: worker
        - role: worker
    '''
    - Create the node setup
        kind create cluster --config clusters.yml --name local

### Kubernetes API
Kubernetes API server does authentication checks and prevents you from getting in.
All of your authorization credentials are stored by kind in ~/.kube/config 

### kubectl
kubectl is a command-line tool for interacting with Kubernetes clusters. It provides a way to communicate with the Kubernetes API server and manage Kubernetes resources.

### Creating a Pod
- Start a pod
    - kubectl run nginx --image=nginx --port=80

- Check the logs
    - kubectl logs nginx

-  kubectl delete pod nginx

- What our system looks like right now
![alt text](image-3.png)

## Kubernetes manifest
A manifest defines the desired state for Kubernetes resources, such as Pods, Deployments, Services, etc., in a declarative manner.

- Original command
kubectl run nginx --image=nginx --port=80

- Manifest
₹₹₹
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
₹₹₹
![alt text](image-4.png)

- kubectl apply -f manifest.yml
=>  for changes also used .







