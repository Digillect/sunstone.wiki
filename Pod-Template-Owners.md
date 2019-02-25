Pod Template Owners is the collective name of the resources that have a __Pod Template__ somewhere inside. Since that Pod Template definition is usually on the different level of nesting for different resource kinds, it's hard to create, for example, Helm template helpers to unify the work with them. Fortunately, it's not the case for the Sunstone, so any Pod Template Owner defines `pod_template` method that enables the whole bunch of methods to help define the pods and containers.

## pod_template

Used to either access the PodTemplate object or to execute a block in the context of PodTemplate object. The former syntax can be used when only single action has to be performed on PodTemplate:

```ruby
R.deployment :backend do
  pod_template.metadata.add_label application: metadata.name
end
```

However, usually, you'll need to access `.spec` field of PodTemplate and perform a number of actions related to that field, so Pod Template Owners provide `pod_template_spec` helper.

## pod_template_spec

Used to access [[Pod Template Specification]], value of the `pod_template.spec` field or execute a block in the context of PodTemplate `.spec` object:

```ruby
R.cron_job :hourly do
  schedule '0 * * * *'

  pod_template_spec do
    image_pull_secret 'registry-secret'

    restart_policy :OnFailure
  end
end
```

## container

A shortcut to access named container in PodTemplate. If the name is not specified, the default name `main` is implied. Can be used as an accessor or a block context:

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

## volumes

Shortcut for the `pod_template.spec.volumes`, used to add volumes to the PodTemplate.
