## Quick start

```ruby
R.role :watcher do
  add_rule do
    api_groups '*'
    resources :configmaps, :secrets, :pods, :replicationcontrollers
    verbs :get, :list
  end
end
```

Create Role and add rule that gives permissions to list, inspect and watch specified resources.

## Role

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#role-v1-rbac-authorization-k8s-io)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| rules | rules | Array of [PolicyRule](ClusterRole#PolicyRule) |

### add_rule

Helper that creates the rule, optionally initializes it with the provided block and then returns it for future use:

```ruby
add_rule do
  api_groups '*'
  resources :configmaps, :secrets
  verbs :get, :list
end
```
