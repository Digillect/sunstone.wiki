Original PodSpec object reference can be found in the [Kubernetes API Reference](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#podspec-v1-core). Sunstone implementation is as close as possible with the exception of the following fields, that is not implemented yet: `affinity`, `dnsConfig`, `hostAliases`, `nodeSelector`, `readinessGates`, `securityContext` and `tolerations`.

## Regular properties

| Property | Kubernetes property | Type |
|------------|-----------------------|--------|
| active_deadline_seconds | activeDeadlineSeconds | Integer |
| automount_service_account_token | automountServiceAccountToken | Boolean |
| dns_policy | dnsPolicy | String |
| enable_service_links | enableServiceLinks | Boolean |
| host_ipc | hostIPC | Boolean |
| host_network | hostNetwork | Boolean |
| host_pid | hostPID | Boolean |
| hostname | hostname | String |
| node_name | nodeName | String |
| priority | priority | Integer |
| priority_class_name | priorityClassName | String |
| restart_policy | restartPolicy | String |
| runtime_class_name | runtimeClassName | String |
| scheduler_name | schedulerName | String |
| service_account_name | serviceAccountName | String |
| share_process_namespace | shareProcessNamespace | Boolean |
| subdomain | subdomain | String |
| termination_grace_period_seconds | terminationGracePeriodSeconds | Integer |
| image_pull_secrets | imagePullSecrets | Array of LocalObjectReference |
| containers | containers | Array of Containers |
| init_containers | initContainers | Array of Containers |
| volumes | volumes | Array of Volumes |

## Notes

### image_pull_secrets

This property receives a list of resource names in its command form. For example, to add a reference to the secret named `image-pull-secret` use the following code:

```ruby
R.deployment :frontend do
  pod_template_spec.image_pull_secrets 'image-pull-secret'
end
```

There is also an `image_pull_secret` alias of `image_pull_secrets`, solely for aesthetic purposes when you add a single secret.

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