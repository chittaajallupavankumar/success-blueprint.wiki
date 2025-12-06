

Prerequisites
----------------
kubectl configured
A working Kubernetes cluster (minikube/kind recommended for learning)

# Pod
### The smallest deployable unit in Kubernetes, representing a single instance of a running process (container).
`kubectl run pod-1 --image=nginx:1.25 --restart=Never`

`kubectl run pod-2 --image=nginx:1.25 --restart=Never`

`kubectl run pod-3 --image=nginx:1.25 --restart=Never`