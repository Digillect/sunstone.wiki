## Quick start

```ruby
R.cluster_role_binding :watcher do
  cluster_role :watcher
  add_service_account :default, :default
end
```

Bind ClusterRole `watcher` to ServiceAccount `default` from namespace `default`.

## ClusterRoleBinding

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#clusterrolebinding-v1-rbac-authorization-k8s-io)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| role_ref | roleRef | [RoleRef](#RoleRef) |
| subjects | subjects | Array of [Subject](#Subject) |

### cluster_role

Specifies the name of the cluster role to be used in binding:

```ruby
cluster_role :watcher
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

## RoleRef

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#roleref-v1-rbac)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| api_group | apiGroup | String |
| kind | kind | String |
| name | name | String |

## Subject

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#subject-v1-rbac)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| api_group | apiGroup | String |
| kind | kind | String |
| name | name | String |
| namespace | namespace | String |
