## Kubernetes vs ASGs :
- Kubernetes → If you’re running containerized apps and want portability, orchestration, self-healing, and smart scaling at the pod level.

- ASGs → If you’re running directly on EC2 without containers, or if Kubernetes’ Cluster Autoscaler needs to scale nodes (ASGs are used under the hood in AWS EKS).

- 👉 In fact, if you run Kubernetes on AWS (EKS), the Cluster Autoscaler uses ASGs to add/remove EC2 nodes when pods need capacity.


## Deployment
A Deployment in Kubernetes is a higher-level abstraction that manages a set of Pods and provides declarative updates to them. It offers features like scaling, rolling updates, and rollback capabilities, making it easier to manage the lifecycle of applications.
or 
- A Deployment in Kubernetes is a higher-level abstraction that manages a set of ReplicaSets, which in turn manage Pods.
    - Declarative updates (you tell Kubernetes the desired state).
    - Rollouts (gradually apply new changes).
    - Rollbacks (revert to a previous version if something goes wrong).
    - Self-healing (restarts crashed pods automatically).
![alt text](image-5.png)

## Replicaset
A ReplicaSet in Kubernetes is a controller that ensures a specified number of pod replicas are running at any given time. It is used to maintain a stable set of replica Pods running in the cluster, even if some Pods fail or are deleted.
![alt text](image-6.png)
- User creates a deployment which creates a replicaset which creates pods
If pods go down, replicaset controller ensures to bring them back up
 ![alt text](image-7.png)


## Services
In Kubernetes, a "Service" is an abstraction that defines a logical set of Pods and a policy by which to access them. Kubernetes Services provide a way to expose applications running on a set of Pods as network services. Here are the key points about Services in Kubernetes:
'''yml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30007  # This port can be any valid port within the NodePort range
  type: NodePort
'''
'''kind.yml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 30007
    hostPort: 30007
- role: worker
- role: worker
'''

 - create cluster --config kind.yml

- Types of services
1. ClusterIP
2. NodePort
3. Loadbalancer


### LoadBalancer 
service type is a way to expose a service to external clients. When you create a Service of type LoadBalancer, Kubernetes will automatically provision an external load balancer from your cloud provider (e.g., AWS, Google Cloud, Azure) to route traffic to your Kubernetes service

