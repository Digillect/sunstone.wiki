ConfigMaps and Secrets are very similar in Sunstone, the only difference is the final representation, so we describe them together.

## Instantiation

To create a ConfigMap use `config_map` factory of `R`. To create a Secret use `secret` factory of `R`:

```ruby
R.config_map :frontend do
  # Define values
end

R.secret :frontend do
  # Define values
end
```

## Setting values with `set`

To set an individual value or group of values, the `set` method should be used. `set` method receives a Hash of keys and values to be set:

```ruby
R.config_map :database do
  set DB_HOST: 'db',
      DB_PORT: 1234,
      DB_NAME: 'test'
end
```

## Importing file content with `file`

To import the content of the file into the ConfigMap or Secret the `file` method should be used. `file` method receives a Hash, where keys are the respective keys of the ConfigMap or Secret, and values are the paths to the files to be imported. Paths can be constants or results of method calls to automate import:

```ruby
R.config_map :backend do
  set DB_HOST: 'db'
  file appsettings: File.join(V.env.kind, 'appsettings.json')
end
```
