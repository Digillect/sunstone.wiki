## Quick Start

```ruby
R.deployment :backend do
  # Specify number of replicas
  replicas 2

  # Specify labels
  match_labels feature: :main, component: :backend

  container do
    # Define main container
  end
end
```

Deployment is one of the [[Pod Template Owners]], so all methods, like `pod_template` and `container` are available.

## Deployment

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#deployment-v1-apps)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| spec | spec | [DeploymentSpec](#DeploymentSpec) |

## replicas

Shortcut to `spec.replicas`, used to specify desired number of Pod replicas:

```ruby
R.deployment :backend do
  replicas 2
end
```

## match_labels

Used to tell Deployment how to find its Pods. Labels are specified in the Pod template and the same labels (or match expressions) are specified in the Deployment selector (`.spec.selector`):

```ruby
R.deployment :backend do
  match_labels feature: :main, component: :backend
end
```

The code above will generate the following YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  selector:
    matchLabels:
      feature: main
      component: backend
  template:
    metadata:
      feature: main
      component: backend
...
```

## DeploymentSpec

<a name="DeploymentSpec"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#deploymentspec-v1-apps)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| min_ready_seconds | minReadySeconds | Integer |
| paused | paused | Boolean |
| progress_deadline_seconds | progressDeadlineSeconds | Integer |
| replicas | replicas | Integer |
| revision_history_limit | revisionHistoryLimit | Integer |
| selector | selector | [[LabelSelector]] |
| strategy | strategy | [DeploymentStrategy](#DeploymentStrategy) |
| template | template | [[PodTemplateSpec]] |
