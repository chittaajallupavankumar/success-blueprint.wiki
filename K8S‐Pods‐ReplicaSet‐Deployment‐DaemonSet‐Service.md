#### Pod
1. A Pod is the smallest deployable unit in Kubernetes
1. It is representing one or more containers (e.g., app + sidecar for logging) sharing storage, network, and lifecycle.

#### ReplicaSet
1. A ReplicaSet ensures a specified number of Pod replicas are running at all times. 
1. It replaces failed Pods but doesn't handle updates/rollouts—use Deployments for that. 
1. Ideal for stateless apps needing high availability without versioning.

#### Deployment 
1. A Deployment manages ReplicaSets for declarative updates, rollouts, and rollbacks. 
1. It handles versioning, scaling, and self-healing for stateless apps. 
1. Preferred over raw ReplicaSets for prod.

#### DaemonSet
1. Ensures a Pod runs on every (or selected) node in the cluster. 
1. Great for infrastructure tools like monitoring agents (e.g., node-exporter) or log collectors (e.g., Fluentd).

#### Service 
1. An abstraction to expose Pods as a network service.
1. A Service provides a stable IP/DNS for accessing Pods, enabling load balancing and discovery. 
1. Types: ClusterIP (internal), NodePort (external), LoadBalancer (cloud), ExternalName.


