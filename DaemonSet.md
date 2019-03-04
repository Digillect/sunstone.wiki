## Quick Start

```ruby
R.daemon_set :monitor do
  container do
    # Setup container
  end
end
```

DaemonSet is one of the [[Pod Template Owners]], so all methods, like `pod_template` and `container` are available.

## DaemonSet

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#daemonset-v1-apps)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| spec | spec | [DaemonSetSpec](#DaemonSetSpec) |

## DaemonSetSpec

<a name="DaemonSetSpec"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#daemonsetspec-v1-apps)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| min_ready_seconds | minReadySeconds | Integer |
| revision_history_limit | revisionHistoryLimit | Integer |
| selector | selector | LabelSelector |
| service_name | serviceName | String |
| template | template | [[PodTemplateSpec]] |
| update_strategy | updateStrategy | [DaemonSetUpdateStrategy](#DaemonSetUpdateStrategy) |

## DaemonSetUpdateStrategy

<a name="DaemonSetUpdateStrategy"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#daemonsetupdatestrategy-v1-apps)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| type | type | String |
| rolling_update | rollingUpdate | [RollingUpdateDaemonSet](#RollingUpdateDaemonSet) |

## RollingUpdateDaemonSet

<a name="RollingUpdateDaemonSet"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#rollingupdatedaemonset-v1-apps)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| max_unavailable | maxUnavailable | String or Integer |
