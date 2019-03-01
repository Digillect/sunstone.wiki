All resources, creatable by resource factories of `R`, such as Deployments, ConfigMaps and other has `metadata` property of type `KubernetesObjectMetadata`, corresponding to `metadata` object in Kubernetes Resource Manifest. The following properties/methods are provided to manipulate metadata:

## name

This property holds the name of the resource for creatable resources and is empty for other resources. Although this property is read-only it is useful in scripts and resource initializers to reference the target resource name.

## namespace

Allows you to set the target namespace for the object.

## labels

Contains Map (Hash) of string keys and values. You can add labels with the Hash object methods or use helpers:

```ruby
R.deployment :frontend do
  # Integer 42 will be converted to string '42'
  metadata.labels['answer'] = 42

  # Add single label with key 'color' and value 'blue'
  add_label color: 'blue'

  # Add two labels in one call
  add_labels feature: :frontend,
             component: :site
end
```

`add_labels` and `add_label` are synonyms and any form can be used.

## annotations

You can manipulate annotations the same way the labels can be manipulated. There are two helpers, `add_annotation` and `add_annotations`, the same like `add_label` and `add_labels`.

## finalizers

A string array that is used to prevent objects from being deleted without previously taking care of them. Since it is array, you can call `push`, `<<` or `concat` methods or use `add_finalizer` helper:

```ruby
R.deployment :frontend do
  metadata.finalizers << 'finalizer-string'

  metadata do
    add_finalizer 'another-finalizer'
  end
end
```