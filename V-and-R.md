__V__ and __R__ are two main variables used in the Sunstone components, helpers and other methods. __V__ is the holder of the combined Values files and __R__ is the main entry point for resource creation, setup and helpers declaration.

## V for Values

`V` is the shortcut for `Values` and used to access combined values, declared in `values.yaml`, values files specified by `-f <values file>` command line options and individual overwrites, specified by the `-s PATH=VALUE` command line options. `V` hierarchy is read-only and can be accessed using dot path notation: `V.a.b.c`.

Take for example the following content of `values.yaml`:

```yaml
frontend:
  image: tutum/hello-world
  host: hello.example.org
```

You can access individual values using `V.frontend.image` and `V.frontend.host` respectively.

## R for Release

`R` is the shortcut for `Release` and used to define resources, resource initializers, resource helpers and scopes.

### Resource (Component) definition

Resources are defined using factories in form `R.resource_kind [<resource name>] do ... end`. Resource name can be a String or Ruby Symbol (identifier, started with the colon). Let's take a look at the following code:

```ruby
R.config_map 'frontend' do
  set 'BACKEND_ADDRESS': 'http://backend'
end
```

After processing the following YAML resource manifest will be generated:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend
data:
  BACKEND_ADDRESS: "http://backend"
```

For the aesthetic purposes (or to save 1 or 2 characters per identifier) component definition can be defined using Symbols instead of strings:

```ruby
R.config_map :frontend do
  set BACKEND_ADDRESS: 'http://backend'
end
```

### Resource initializer definition

Resource initializers are applied to the newly created resource before it is accessible in the components file.
The order of initializers application is not determined, so each individual initializer should not rely on other initializers. To define initializer `setup_resource` method is called on `R` in the form `R.setup_resource [resource(s)] do |r| ... end`. `resource(s)` is the list of resource kinds to initialize specified by Strings or Symbols, for example, to add label `application` with the value `hello` to all ConfigMaps and Secrets you can declare the following initializer in Helpers file:

```ruby
R.setup_resource :config_map, :secret do |c|
  c.metadata.add_label application: :hello
end
```

Now, all the resources created by `R.config_map` or `R.secret` factories will have the label `application` automatically assigned.

If the list of resources is not specified, then initializer will be called for __any__ kind of resources. So, the following declaration will add `application` label to __all__ resources, no matter what kind they are:

```ruby
R.setup_resource do |r|
  r.metadata.add_label application: :hello
end
```

### Resource helpers

Resource helpers are methods that can be defined for the specific resource kinds to extend the functionality of those kinds. The syntax is `R.define_helper NAME [, RESOURCE, RESOURCE, ...] do |r| ... end`, where `NAME` is the name of the helper and `RESOURCE` is the resource kind that will receive the helper.

Let's imagine that we would like to label __some__ of the ConfigMaps or Secrets with the `application` label. We know that not all of the ConfigMaps or Secrets should be marked, so we can not use Resource initializer, but we don't want to repeat the same code either, so we define a helper:

```ruby
R.define_helper :add_application_label, :config_map, :secret do |r|
  r.metadata.add_label application: :hello
end
```

Now we can use that helper in actual resource definition:

```ruby
R.config_map :frontend do
  add_application_label

  set BACKEND_URL: 'http://backend'
end
```

### Using scopes

Sometimes (very often, actually) you have to declare several resources with the same name and repetition of the same resource name over and over again makes code look messy and not DRY. Scope is the answer to the problem - in the defined scope you can omit resource name in declarations and the scope name will be used instead:

```ruby
R.scope :frontend do
  config_map do
    add_application_label

    set BACKEND_URL: 'http://backend'
  end

  deployment do
    container do
      image V.frontend.image
    end

    environment do
      use_config_map
    end
  end
end
```

The code above will define ConfigMap with the name `frontend`, label `application` and value `BACKEND_URL`. It will also define a Deployment with the same name, that uses an image, defined in the values file and use environment variables, defined as values of the ConfigMap with the same name as a Deployment. Clear and DRY!