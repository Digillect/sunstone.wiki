## Quick Start

```ruby
R.deployment :backend do
  container do
    liveness_probe do
      use_http '/api/status/liveness'
    end

    readiness_probe do
      use_http '/api/status/readiness'
    end
  end
end
```

## Probe

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#probe-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| exec | exec | [ExecAction](ActionsOwner#ExecAction) |
| failure_threshold | failureThreshold | Integer |
| http_get | httpGet | [HTTPGetAction](ActionsOwner#HTTPGetAction) |
| initial_delay_seconds | initialDelaySeconds | Integer |
| period_seconds | periodSeconds | Integer |
| success_threshold | successThreshold | Integer |
| tcp_socket | tcpSocket | [TCPSocketAction](ActionsOwner#TCPSocketAction) |
| timeout_seconds | timeoutSeconds | Integer |

Probe also provides all helpers defined by an [[ActionsOwner]].
