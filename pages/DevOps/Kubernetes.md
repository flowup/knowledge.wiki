Kubernetes is tool for orchestrating microservice applications. It's used heavily @FlowUp, therefore, it's useful to have general knowledge of Kubernetes.

# Resources

- [Interactive Tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-interactive/)
- [Official Docs](https://kubernetes.io/docs/concepts/)

Kubernetes has a great amount of the resources to learn so here is an outline that can be followed provided:

- Introduction
  - [Kubernetes Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/)
  - [Names](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/)
  - [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
  - [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
  - [Annotations](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)
- [Pod as a basic building block](https://kubernetes.io/docs/concepts/workloads/pods/pod-overview/)
- Services (service discovery)
  - [How services work](https://kubernetes.io/docs/concepts/services-networking/service/)
  - [Type of services](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types)
- Workloads
  - [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
  - [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- Configuration
  - [Configmaps](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
  - [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- Storage
  - [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
  - [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- Workloads (Advanced)
  - [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
  - [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- One-shot workloads
  - [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/)
  - [CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- Advanced techniques

  - [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
  - [Node Affinity/Anti-affinity](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity) - setting Pods' rules for scheduling (selecting node with specific label, make node with label preferred/unpreferred)
  - [Pod Affinity/Anti-affinity](https://docs.openshift.com/container-platform/3.6/admin_guide/scheduling/pod_affinity.html) - setting Pods' rules for scheduling (selecting node where another Pod with specific label runs, ...)

- ~~Ingress~~ (Nice to know, as we don't use Ingress anymore; networking is now managed by [Istio](https://github.com/flowup/knowledge/wiki/Istio))

# Best practices

## Creating Kubernetes configurations

It's common to use [Helm Charts](https://github.com/flowup/knowledge/wiki/Helm) to create and pack Kubernetes configurations. Versatile configurations reusable in every environment can be created by leveraging advantages of the Helm.

## Labels

By default, we use labels provided by Helm. These should be extended in Deployment resources with label `type` which has value `app` for services and `infra` for infrastructure components (such as db).

Then, you can restart whole application by running:

```bash
kubectl delete pods -l type=app
```
