## KubernetesObjectMetadata

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#objectmeta-v1-meta)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| annotations | annotations | String key to String value map |
| finalizers | finalizers | Array of String |
| labels | labels | String key to String value map |
| name | name | String |
| namespace | namespace | String |

### labels

Manipulates the `labels` map:

```ruby
R.deployment :frontend do
  metadata do
    # Add single label with key 'color' and value 'blue'
    label color: 'blue'

    # Add two labels in one call
    labels feature: :frontend,
          component: :site
  end
end
```

### annotations

Manipulates the `annotations` map:

```ruby
R.deployment :frontend do
  # Add single annotation with key 'color' and value 'blue'
  metadata.annotation 'prometheus.io/scrape': 'true'

  # Add two labels in one call
  metadata.annotations 'services.example.org/red-blue': :red,
                       'services.example.org/weight': 100
end
```

### finalizers

Manipulates the `finalizers` array:

```ruby
R.deployment :frontend do
  metadata.finalizers 'finalizer-one', 'finalizer-two'

  metadata do
    finalizer 'another-finalizer'
  end
end
```
