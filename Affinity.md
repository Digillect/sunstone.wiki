## Quick Start

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.required.add_term do
    preference.match_expressions.exists 'backend-log-collector'
  end
end
```

Schedule backend deployment pods to nodes that are labeled with `backend-log-collector` label.

## Affinity

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#affinity-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| node_affinity | nodeAffinity | [NodeAffinity](#NodeAffinity) |
| pod_affinity | podAffinity | [PodAffinity](#PodAffinity) |
| pod_anti_affinity | podAntiAffinity | [PodAntiAffinity](#PodAntiAffinity) |

## NodeAffinity

<a name="NodeAffinity"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#nodeaffinity-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| preferred | preferredDuringSchedulingIgnoredDuringExecution | Array of [PreferredSchedulingTerm](#PreferredSchedulingTerm) |
| required | requiredDuringSchedulingIgnoredDuringExecution | [NodeSelector](#NodeSelector) |

### add_preferred_term

Creates an instance of [PreferredSchedulingTerm](#PreferredSchedulingTerm), calls optional block to initialize the term and then adds that term to the `preferred` array:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    # Setup newly created term
  end
end
```

## PreferredSchedulingTerm

<a name="PreferredSchedulingTerm"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#preferredschedulingterm-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| preference | preference | [NodeSelectorTerm](#NodeSelectorTerm) |
| weight | weight | Integer |

## NodeSelectorTerm

<a name="NodeSelectorTerm"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#nodeselectorterm-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| match_expressions | matchExpressions | [NodeSelectorRequirementArray](#NodeSelectorRequirementArray) |
| match_fields | matchFields | [NodeSelectorRequirementArray](#NodeSelectorRequirementArray) |

## NodeSelectorRequirementArray

<a name="NodeSelectorRequirementArray"></a>

An array with helper methods to add [NodeSelectorRequirement](#NodeSelectorRequirement) instances.

### exists

Adds a [NodeSelectorRequirement](#NodeSelectorRequirement) with specified key and operator **Exists**:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    preference.match_expressions.exists 'backend-log-collector'
  end
end
```

### does_not_exists

Adds a [NodeSelectorRequirement](#NodeSelectorRequirement) with specified key and operator **DoesNotExists**:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    preference.match_expressions.does_not_exists 'node-for-frontends'
  end
end
```

### in

Adds a [NodeSelectorRequirement](#NodeSelectorRequirement) with specified key and values and operator **In**:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    preference.match_expressions.in :kind, 'php-backends', 'ruby-backends', 'dotnet-backends'
  end
end
```

### not_in

Adds a [NodeSelectorRequirement](#NodeSelectorRequirement) with specified key and values and operator **NotIn**:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    preference.match_expressions.not_in :kind, 'frontends', 'service-workers'
  end
end
```

### lt

Adds a [NodeSelectorRequirement](#NodeSelectorRequirement) with specified key and integer value and operator **Lt**:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    preference.match_expressions.lt :volume, 42
  end
end
```

Helper `lt` has an alias `less_than` for aesthetic purposes.

### gt

Adds a [NodeSelectorRequirement](#NodeSelectorRequirement) with specified key and integer value and operator **Gt**:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.add_preffered_term do
    preference.match_expressions.gt :volume, 42
  end
end
```

Helper `gt` has an alias `greater_than` for aesthetic purposes.

## NodeSelectorRequirement

<a name="NodeSelectorRequirement"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#nodeselectorrequirement-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| key | key | String |
| operator | operator | String |
| values | values | Array of String |

## NodeSelector

<a name="NodeSelector"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#nodeselector-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| node_selector_terms | nodeSelectorTerms | Array of [NodeSelectorTerm](#NodeSelectorTerm) |

### add_term

Helper to add and initialize term to the `node_selector_terms` array:

```ruby
R.deployment :backend do
  pod_spec.affinity.node_affinity.required.add_term do
    preference.match_expressions.exists 'backend-log-collector'
  end
end
```

## PodAffinity

<a name="PodAffinity"><a/>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#podaffinity-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| preferred | preferredDuringSchedulingIgnoredDuringExecution | Array of [WeightedPodAffinityTerm](#WeightedPodAffinityTerm) |
| required | requiredDuringSchedulingIgnoredDuringExecution | Array of [PodAffinityTerm](#PodAffinityTerm) |

### add_preferred_term

Helper to create, initialize and add an item to the `preferred` array:

```ruby
R.deployment :backend do
  pod_spec.affinity.pod_affinity.add_preferred_term do
    # Initialize newly created item
  end
end
```

### add_required_term

Helper to create, initialize and add an item to the `required` array:

```ruby
R.deployment :backend do
  pod_spec.affinity.pod_affinity.add_required_term do
    # Initialize newly created item
  end
end
```

## WeightedPodAffinityTerm

<a name="WeightedPodAffinityTerm"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#weightedpodaffinityterm-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| pod_affinity_term | podAffinityTerm | [PodAffinityTerm](#PodAffinityTerm) |
| weight | weight | Integer |

## PodAffinityTerm

<a name="PodAffinityTerm"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#podaffinityterm-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| label_selector | labelSelector | [[LabelSelector]] |
| namespaces | namespaces | Array of String |
| topology_key | topologyKey | String |

### namespaces

Without arguments `namespaces` helper returns current list of namespaces. If one or more values is passed to the helper they are added to the list of namespaces:

```ruby
R.deployment :backend do
  pod_spec.affinity.pod_affinity.add_required_term do
    pod_affinity_term do
      namespaces 'master', 'production'
    end
  end
end
```

For aesthetic purposes an alias `namespace` is provided.

## PodAntiAffinity

<a name="PodAntiAffinity"><a/>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#podantiaffinity-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| preferred | preferredDuringSchedulingIgnoredDuringExecution | Array of [WeightedPodAffinityTerm](#WeightedPodAffinityTerm) |
| required | requiredDuringSchedulingIgnoredDuringExecution | Array of [PodAffinityTerm](#PodAffinityTerm) |

### add_preferred_term

Helper to create, initialize and add an item to the `preferred` array:

```ruby
R.deployment :backend do
  pod_spec.affinity.pod_affinity.add_preferred_term do
    # Initialize newly created item
  end
end
```

### add_required_term

Helper to create, initialize and add an item to the `required` array:

```ruby
R.deployment :backend do
  pod_spec.affinity.pod_affinity.add_required_term do
    # Initialize newly created item
  end
end
```
