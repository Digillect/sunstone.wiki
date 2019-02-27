Original PodSpec object reference can be found in the [Kubernetes API Reference](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#podspec-v1-core). Sunstone implementation is as close as possible with the exception of the following fields, that is not implemented yet: `affinity`, `dnsConfig`, `hostAliases`, `nodeSelector`, `readinessGates`, `securityContext` and `tolerations`.

## Regular properties

| Property | Kubernetes property | Type | Readonly |
|------------|-----------------------|--------|---------|
| active_deadline_seconds | activeDeadlineSeconds | Integer | No |
| automount_service_account_token | automountServiceAccountToken | Boolean | No |
| dns_policy | dnsPolicy | String | No |
| enable_service_links | enableServiceLinks | Boolean | No |
| host_ipc | hostIPC | Boolean | No |
| host_network | hostNetwork | Boolean | No |
| host_pid | hostPID | Boolean | No |
| hostname | hostname | String | No |
| node_name | nodeName | String | No |
| priority | priority | Integer | No |
| priority_class_name | priorityClassName | String | No |
| restart_policy | restartPolicy | String | No |
| runtime_class_name | runtimeClassName | String | No |
| scheduler_name | schedulerName | String | No |
| service_account_name | serviceAccountName | String | No |
| share_process_namespace | shareProcessNamespace | Boolean | No |
| subdomain | subdomain | String | No |
| termination_grace_period_seconds | terminationGracePeriodSeconds | Integer | No |
| image_pull_secrets | imagePullSecrets | Array of LocalObjectReference | Yes |
| containers | containers | Array of Containers | Yes |
| init_containers | initContainers | Array of Containers | Yes |
| volumes | volumes | Array of Volumes | Yes |

## Notes

### image_pull_secrets

To add a reference to the secret named `image-pull-secret` use `add` method of `image_pull_secrets` propery:

```ruby
R.deployment :frontend do
  pod_template_spec.image_pull_secrets.add 'image-pull-secret'
end
```

## Helpers

### container

Used to access named container in PodTemplate. If the name is not specified, the default name `main` is implied. Can be used as an accessor or a block context:

```ruby
R.deployment :frontend do
  # Deployment will have a side-container named log-forwared with the specified image
  container('log-forwarded').image 'myregistry/tools/log-forwarder:1.0'
end

R.deployment :backend do
  # Main container for the deployment will have the specified image
  container do
    image 'myregistry/app/backend:8a49cf71'

    environment do
      add SECRET_KEY: 'supersecret'
    end
  end
end
```

Refer to the [[Container]] section for the details of the Container implementation.

### init_container

The same as `container`, but for the initialization containers. Name is mandatory.

```ruby
R.deployment :backend do
  pod_template_spec do
    init_container 'wait-for-database' do
      # Define how to wait for database
    end
  end
end
```

### volumes

`volumes` is an array of volumes attached to the Pod. To add individual volume use helpers, described below.

#### config_map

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