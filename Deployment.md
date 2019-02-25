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

## PodSpec fields

Fields are accessible under the same names like in Kubernetes API, but in underscored notation, so instead of `activeDeadlineSeconds` field is named `active_deadline_seconds` to honor the Ruby naming styleguide.

## image_pull_secrets

Is an Array of Strings, to add new Image Pull Secret reference add an item to that array:

```ruby
R.deployment :backend do
  pod_template_spec.image_pull_secrets << 'custom-registry'
end
```

## volumes

`volumes` is an array of volumes attached to the Pod. To add individual volume use the following helpers:

### config_map

Adds a ConfigMap volume to the Pod. You can specify the name of the ConfigMap (if not then current Scope will be used as a name) and the Hash of ConfigMap keys and file names:

```ruby
R.scope :backend do
  config_map do
    file appsettings: 'files/appsettings.json'
  end

  deployment do
    container do
      mount_volume 'config-volume', '/etc/config'
    end

    volumes.config_map 'config-volume', appsettings: 'appsettings.json'
  end
end
```
