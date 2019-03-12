## Quick Start

```ruby
R.deployment :backend do
  container do
    liveness_probe do
      http_get '/api/status/liveness'
    end

    readiness_probe do
      http_get '/api/status/readiness'
    end
  end
end
```

## Probe

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#probe-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| exec | exec | [ExecAction](#ExecAction) |
| failure_threshold | failureThreshold | Integer |
| http_get | httpGet | [HTTPGetAction](#HTTPGetAction) |
| initial_delay_seconds | initialDelaySeconds | Integer |
| period_seconds | periodSeconds | Integer |
| success_threshold | successThreshold | Integer |
| tcp_socket | tcpSocket | [TCPSocketAction](#TCPSocketAction) |
| timeout_seconds | timeoutSeconds | Integer |

Since the Probe is an [[ActionsOwner]] all helpers defined there are available in Probe.

### use_command

Creates, configures and assigns [ExecAction](#ExecAction) with the specified command and arguments:

```ruby
container do
  liveness_probe do
    use_command 'ls', '-ld', '/data/output.data'
  end
end
```

### use_http

Creates, configures and assigns [HTTPGetAction](#HTTPGetAction) with path and optional port, providing ability
to continue configuration in block:

```ruby
container do
  liveness_probe do
    # Check /api/status endpoint
    use_http '/api/status'

    # Check /api/status endpoint at port 8080
    use_http '/api/status', 8080

    # Check /api/status endpoint passing Host header
    use_http '/api/status' do
      header Host: 'www.example.org'
    end
  end
end
```

### use_tcp

Creates and assigns [TCPSocketAction](#TCPSocketAction) with the provided port and optional host:

```ruby
container do
  liveness_probe do
    # Check port 5432
    use_tcp 5432

    # Check port 5432 of host gamma.example.org
    use_tcp 5432, 'gamma.example.org'
  end
end
```

## ExecAction

<a name="ExecAction"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#execaction-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| command | command | Array of String |

## HTTPGetAction

<a name="HTTPGetAction"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#httpgetaction-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| host | host | String |
| http_headers | httpHeaders | Array of [HTTPHeader](#HTTPHeader) |
| path | path | String |
| scheme | scheme | String |

### headers

Add set of headers to the `http_headers` array. An alias `header` is provided for aesthetic purposes:

```ruby
http_get '/api/status' do
  headers Host: 'www.example.org',
          'Content-Type': 'application/json'
end
```

## HTTPHeader

<a name="HTTPHeader"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#httpheader-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| name | name | String |
| value | value | String |

## TCPSocketAction

<a name="TCPSocketAction"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#tcpsocketaction-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| host | host | String |
| port | port | Integer or String |
