## Quick Start

```ruby
R.ingress :frontend do
  add_tls :frontend, 'www.example.org'

  add_rule 'www.example.org'
end
```

This adds an Ingress with the host name `www.example.org` pointing to the Service `frontend` and secures it with TLS information from Secret `frontend`.

## Ingress

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#ingress-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| spec | spec | [IngressSpec](#IngressSpec)

### add_rule

Adds a rule to the Ingress specification binding host name to the Service, optionally specifying path and port:

```ruby
R.ingress :frontend do
  # Add rule binding 'www.example.org' with the Service 'frontend', pointing at '/' on port 80
  add_rule 'www.example.org'

  # The same, but bind to the Service 'frontend-new'
  add_rule 'www.example.org', 'frontend-new'

  # Specify port and path
  add_rule 'www.example.org', 'frontend-new', path: '/new', service_port: 8080

  # Add more than one backend/path
  add_rule 'www.example.org' do
    # Also route everything under /api to service 'api', port 80
    add_path :api, 80, '/api'
  end
end
```

### add_tls

Configures Ingress to use TLS when accessing specified hosts:

```ruby
R.ingress :frontend do
  add_tls :frontend, 'www.example.org', 'example.org'
end
```
 
## IngressSpec

<a name="IngressSpec"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#ingressspec-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| backend | backend | [IngressBackend](#IngressBackend) |
| rules | rules | Array of [IngressRule](#IngressRule) |
| tls | tls | Array of [IngressTLS](#IngressTLS) |

## IngressBackend

<a name="IngressBackend"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#ingressbackend-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| service_name | serviceName | String |
| service_port | servicePort | Integer or String |

## IngressRule

<a name="IngressRule"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#ingressrule-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| host | host | String |
| http | http | [HTTPIngressRuleValue](#HTTPIngressRuleValue) |

## HTTPIngressRuleValue

<a name="HTTPIngressRuleValue"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#httpingressrulevalue-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| paths | paths | Array of [HTTPIngressPath](#HTTPIngressPath) |

## HTTPIngressPath

<a name="HTTPIngressPath"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#httpingresspath-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| backend | backend | [IngressBackend](#IngressBackend) |
| path | path | String |

## IngressTLS

<a name="IngressTLS"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#ingresstls-v1beta1-extensions)

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| hosts | hosts | Array of String |
| secret_name | secretName | String |
