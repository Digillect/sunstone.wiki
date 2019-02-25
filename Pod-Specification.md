## PodSpec fields

Fields are accessible under the same names like in Kubernetes API, but in underscored notation, so instead of `activeDeadlineSeconds` field is named `active_deadline_seconds` to honor the Ruby naming styleguide.

## image_pull_secrets

Is an Array of Strings, to add new Image Pull Secret reference add an item to that array:

```ruby
R.deployment :backend do
  pod_template_spec.image_pull_secrets << 'custom-registry'
end
```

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