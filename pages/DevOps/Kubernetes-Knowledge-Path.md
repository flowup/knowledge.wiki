# Kubernetes Introduction

* Prerequisites: none
* Description: The individual learns what is Kubernetes, what are the advantages and disadvantages of running application in Kubernetes. This skill includes knowledge of basic Kubernetes resources – Pod, Service, Deployment, Configmap, Secret.
* Reference:     [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
* Principal: -
* Curriculum:
  * Learn about [Kubernetes](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)
  * Learn about [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
  * Learn about [Kubernetes objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/) and how to manage them. 
  * Learn about Kubernetes [Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-overview/), [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), how to publish service using [Services](https://kubernetes.io/docs/concepts/services-networking/service/), how to manage configurations with [Configmaps](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/) and manage sensitive configuration with [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)

* Test: -

# Kubernetes – Networking

* Prerequisites: none
* Description: The individual learns advanced knowledge about networking and load balancing.
* Reference:     See below
* Principal: -
* Curriculum:
  * Learn about [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/) in depth
  * Learn about [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) and [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
* Test: 

# Kubernetes – Stateful Applications

* Prerequisites: none
* Description: The individual learns how to deploy Stateful application to Kubernetes, how to provision volume for this application and also how to connect to this service using headless service.
* Reference:     See below
* Principal: -
* Curriculum:
  * Learn about [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
  * Learn about [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/), Persistent Volumes and other objects in the section “Storage”
  * Learn about [Headless services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) (StatefulSets support only this type of service)
* Test: -

# Kubernetes – Other Workload Types

* Prerequisites: none
* Description: The individual learns about other Workload objects that are not used that much such as DaemonSets, Jobs, CronJobs. 
* Reference:     See below
* Principal: -
* Curriculum:
  * Learn about [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
  * Learn about [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/)
  * Learn about [CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
* Test: -

# Kubernetes – Best practices

* Prerequisites: none
* Description: The individual learns best practices of running applications in Kubernetes. Knowledge about the importance of health checks (liveness and readiness probe), the importance of setting resource requests and limits, ...
* Reference: 🔧 [Kubernetes – Best Practices](https://github.com/flowup/knowledge/wiki/Kubernetes-%E2%80%93-Best-Practices)
* Principal: -
* Curriculum: -
* Test: -

# Kubernetes – Advanced Scheduling

* Prerequisites: none
* Description: This skills includes knowledge about advanced scheduling methods, for example assigning Pod to node of specific type or running service Pod in the same zone as a database Pod. Individual also learns restrictions of Kubernetes in the scope of scheduler tuning. 
* Reference:     See below
* Principal: -
* Curriculum:
  * [Assigning Pod](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/) to specific node
  * [Pod Priorities](https://kubernetes.io/docs/concepts/configuration/pod-priority-preemption/)
* Test: -

# Kubernetes – Handling Operational Complexity

* Prerequisites: none
* Description: Master this skill needs knowledge about handling increased complexity of application using different tools and techniques. 
* Reference:     See below
* Principal: -
* Curriculum:
  * [Helm](https://helm.sh/docs/)
  * [Kustomize](https://github.com/kubernetes-sigs/kustomize)
  * [Skaffold](https://skaffold.dev/docs/getting-started/)
* Test: -

# Kubernetes – Developing Custom Controller/Operator

* Prerequisites: none
* Description: The individual learns what is Kubernetes Controller and Operator, and knows whether it is profitable to create one. The skill should also include knowledge needed to develop a controller or an operator (using for example operator-sdk)
* Reference:     See below 
* Principal: -
* Curriculum:
  * [What is operator?](https://medium.com/@cloudark/kubernetes-operator-faq-e018132c6ea2)
  * [Operator SDK](https://github.com/operator-framework/operator-sdk/blob/master/doc/user-guide.md)
* Test: -
