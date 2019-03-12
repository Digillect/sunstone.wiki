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

| Property | Kubernetes property | Type |
|---|---|---|
| cpu | cpu | Numeric or String |
| memory | memory | Numeric or String |
| storage | storage | Numeric or String |
| ephemeral_storage | ephemeral-storage | Numeric or String |

### extended_resource

Gets or sets a value for the extended resource with the given name:

```ruby
container do
  # Set the value of extended resource example.org/foo to 0.5
  resources.requests.extended_resource 'example.org/foo', 0.5
end
```
