Deployment is one of the [[Pod Template Owners]], so all methods, like `pod_template` and `container` are available.

## Instantiation

```ruby
R.deployment :backend do
  # Define deployment
end
```

## Specifying the number of replicas

```ruby
R.deployment :backend do
  replicas 2
end
```

## Specifying labels for PodTemplate and Selector

To tell Deployment how to find it's Pods labels are set to Pod and the same labels (or match expressions) are specified in Deployment selector (`.spec.selector`). To set them in one step `match_labels` method is defined:

```ruby
R.deployment :backend do
  match_labels feature: :main, component: :backend
end
```

That will generate the following YAML:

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
