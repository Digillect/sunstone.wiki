## Quick start

```ruby
R.role_binding :watcher do
  role :watcher
  add_service_account :default, :default
end
```

Bind Role `watcher` from current namespace to ServiceAccount `default` from namespace `default`.

## RoleBinding

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#rolebinding-v1-rbac-authorization-k8s-io)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| role_ref | roleRef | [RoleRef](ClusterRoleBinding#RoleRef) |
| subjects | subjects | Array of [Subject](ClusterRoleBinding#Subject) |

### cluster_role

Specifies the name of the cluster role to be used in binding:

```ruby
cluster_role :watcher
```

### role

Specifies the name of the role to be used in binding:

```ruby
role :watcher
```

### add_user

Adds the user with the specified name to the array of binding's subjects:

```ruby
add_user :john
```

### add_group

Adds the group with the specified name to the array of binding's subjects:

```ruby
add_group :runners
```

### add_service_account

Adds the service account with the specified name from the specified namespace to the array of binding's subjects:

```ruby
add_service_account :default, :default
```

### namespace

Shortcut to the `metadata.namespace` property:

```ruby
namespace :default
```
