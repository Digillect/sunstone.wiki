Original PodSpec object reference can be found in the [Kubernetes API Reference](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#podspec-v1-core). Sunstone implementation is as close as possible with the exception of the following fields, that is not implemented yet: `affinity`, `dnsConfig`, `hostAliases`, `nodeSelector`, `readinessGates`, `securityContext` and `tolerations`.

## active_deadline_seconds

Corresponds to the `activeDeadlineSeconds` field. Integer (command/variable), not serialized by default.

```ruby
R.deployment :backend do
  pod_template_spec do
    active_deadline_seconds 15
  end
end
```

## automount_service_account_token

Corresponds to the `automountServiceAccountToken` field. Boolean (command/variable), not serialized by default.

## automount_service_account_token!

Shortcut for the `automount_service_account_token = true`.

## automount_service_account_token?

Returns true if `automount_service_account_token` is set to something other than `nil` or `false`

## container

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

## dns_policy

Corresponds to the `dnsPolicy` field. String (command/variable), not serialized by default.

## enable_service_links

Corresponds to the `enableServiceLinks` field. Boolean (command/variable), not serialized by default.

## enable_service_links!

Shortcut for the `enable_service_links = true`.

## enable_service_links?

Returns `true` if `enable_service_links` set to something other than `nil` or `false`.

## host_ipc

Corresponds to the `hostIPC` field. Boolean (command/variable), not serialized by default.

## host_ipc!

Shortcut for the `host_ipc = true`.

## host_ipc?

Returns true if `host_ipc` is set to something other than `nil` or `false`.

## image_pull_secrets

Is an Array of Strings, to add new Image Pull Secret reference add an item to that array:

```ruby
R.deployment :backend do
  pod_template_spec.image_pull_secrets << 'custom-registry'
end
```

## init_container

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