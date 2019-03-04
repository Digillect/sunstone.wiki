```ruby
R.stateful_set :database do
  container do
    image 'postgres:alpine'

    expose_port 5432

    environment do
      add POSTGRES_USER: 'postgres', POSTGRES_PASSWORD: 'secretpassword'
    end

    mount_volume :data, '/var/lib/postgresql/data', sub_path: 'data'
  end

  volume_claim :data do
    access_mode :ReadWriteOnce
    storage_request '8Gi'
    storage_class_name 'ssd'
  end
end
```

## StatefulSet

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| spec | spec | [StatefulSetSpec](#StatefulSetSpec)

### volume_claim

Declares a volume claim with the specified name and uses supplied block to configure newly declared volume claim:

```ruby
R.stateful_set :database do
  volume_claim :data do
    # Configure claim here
  end
end
```

## StatefulSetSpec

<a id="StatefulSetSpec"></a>
