## Quick Start

```ruby
R.deployment :backend do
  container do
    image 'tutum/hello-world'
  end
end
```

Sets up main container of deployment with `tutum/hello-world` image.

## Container

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#container-v1-core)

| Property | Kubernetes property | Type |
|---|---|---|
| args | args | Array of String |
| command | command | Array of String |
| env | env | Array of [EnvVar](#EnvVar) |
| env_from | envFrom | Array of [EnvFromSource](#EnvFromSource) |
| image | image | String |
| image_pull_policy | imagePullPolicy | String |
| TODO: lifecycle | lifecycle | [Lifecycle](#Lifecycle) |
| liveness_probe | livenessProbe | [Probe](#Probe) |
| name | name | String |
| ports | ports | Array of [ContainerPort](#ContainerPort) |
| readiness_probe | readinessProbe | [Probe](#Probe) |
| TODO: resources | resources | [ResourceRequirements](#ResourceRequirements) |
| TODO: security_context | securityContext | [SecurityContext](#SecurityContext) |
| stdin | stdin | Boolean |
| stdin_once | stdinOnce | Boolean |
| termination_message_path | terminationMessagePath | String |
| termination_message_policy | terminationMessagePolicy | String |
| tty | tty | Boolean |
| TODO: volume_devices | volumeDevices | Array of [VolumeDevice](#VolumeDevice) |
| volume_mounts | volumeMounts | Array of [VolumeMounts](#VolumeMounts) |
| working_dir | workingDir | String |
