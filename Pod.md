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

**WARNING**: It is recommended that users create Pods only through a Controller, and not directly. See Controllers: [[Deployment]], [[CronJob]], [[Job]], [[DaemonSet]], or [[StatefulSet]].

## Pod

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#pod-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| spec | spec | [[PodSpec]] |
