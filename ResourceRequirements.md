## Quick Start

```ruby
R.deployment :backend do
  container do
    resources.limits.memory = '2Gi'
  end
end
```

## ResourceRequirements

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#resourcerequirements-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| limits | limits | [ResourceRequirementsSet](#ResourceRequirementsSet) |
| requests | requests | [ResourceRequirementsSet](#ResourceRequirementsSet) |

## ResourceRequirementsSet
