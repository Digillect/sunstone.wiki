## Quick Start

```ruby
R.config_map :frontend do
  # Define keys and values
  set DB_HOST: 'db', DB_PORT: 1234

  # Load file content
  file appsettings: 'files/appsettings.json'
end
```

## ConfigMap

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#configmap-v1-core)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |

### set

Sets an individual value or group of values:

```ruby
R.config_map :database do
  set DB_NAME: 'backend'
end
```

### file

Imports the content of one or more files into the ConfigMap. `file` method receives a Hash, where keys are the respective keys of the ConfigMap, and values are the paths to the files to be imported. Paths can be constants or results of method calls to automate import:

```ruby
R.config_map :backend do
  file appsettings: File.join(V.env.kind, 'appsettings.json')
end
```
